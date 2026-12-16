# Gerenciamento de áreas

[← Voltar para o início](README.md)

Como organizar **várias áreas, blocos, salas e dispositivos** da PUC Goiás num servidor só, cada área com o **seu painel**, sem conflito entre comandos.

---

## 1. Hierarquia

```
Universidade → Campus/Unidade → Área → Bloco → Sala → Dispositivo
```

```mermaid
flowchart TD
    U["PUC Goiás"] --> C1["Campus 1"]
    U --> C2["Campus ... (futuro)"]
    C1 --> A1["Área 1"]
    C1 --> A2["Área 2"]
    C1 --> A3["Área 3<br/>(piloto)"]
    C1 --> A5["Área 5"]
    A3 --> B1["Bloco A"]
    A3 --> B2["Bloco B"]
    B1 --> S1["Sala 101<br/>(sala do projeto original)"]
    B1 --> S2["Sala 102"]
    S1 --> D1["ESP32 esp-3c71bf<br/>ar + porta"]
    S2 --> D2["ESP32 esp-a04e11<br/>ar + porta"]
    S2 --> D3["ESP32 esp-a04f52<br/>2º aparelho de ar"]
```

> Os nomes de campus e blocos acima são **provisórios** (decisão D6). A orientação cita as Áreas 1, 2, 3 e 5; o restante deve ser preenchido com os nomes oficiais.

| Nível | O que representa | Exemplo |
|---|---|---|
| Universidade | Raiz única | PUC Goiás |
| Campus / Unidade | Local físico separado | Campus 1 |
| Área | Agrupamento de blocos com gestão própria | Área 3 |
| Bloco | Prédio | Bloco A |
| Sala | Ambiente controlado | Sala 101 |
| Dispositivo | Um ESP32 instalado na sala | `esp-3c71bf` |

Cada nível fica numa **tabela própria** no banco (ver [Banco de dados](BANCO_DE_DADOS.md)). Criar um nível novo é **inserir uma linha**, não mudar código.

---

## 2. Áreas iniciais

| Área | Situação proposta | Primeiro passo |
|---|---|---|
| **Área 3** | **Piloto**: recebe a sala do projeto original | Cadastrar o bloco e a sala, instalar o firmware novo no ESP32 de teste |
| Área 1 | Expansão, depois do piloto aprovado | Levantar as salas e os modelos de ar-condicionado |
| Área 2 | Expansão | Mesmo que a Área 1 |
| Área 5 | Expansão | Mesmo que a Área 1 |

> **Levantamento antes de expandir:** cada modelo de ar-condicionado pode usar um protocolo infravermelho diferente. O Elgin da sala piloto usa COOLIX, mas outros aparelhos precisam ser testados (a lista do original tem 20 protocolos). O protocolo fica no **cadastro do dispositivo**.

---

## 3. Identificadores

Cada item tem **dois nomes**:

| Nome | Para quê | Regras | Exemplo |
|---|---|---|---|
| **Nome de exibição** | Aparecer no painel | Livre, com acento | "Sala 101 – Laboratório de Redes" |
| **Identificador (slug)** | Tópicos MQTT e endereços do painel | `[a-z0-9-]`, até 30 caracteres, **não muda** depois que um dispositivo é instalado | `sala101` |

**Por que o identificador não pode mudar?** Porque ele faz parte do tópico MQTT gravado no ESP32. Se mudasse, o ESP32 continuaria publicando no endereço antigo. Para "renomear" uma sala, muda-se o **nome de exibição**.

O identificador de cada nível só precisa ser único **dentro do nível de cima**: pode existir `sala101` no Bloco A e no Bloco B. O caminho completo (`campus1/area3/blocoa/sala101`) é que é único.

O **identificador do dispositivo** é único **em toda a universidade**, porque também é o usuário dele no broker.

---

## 4. Painéis por área

Um **mesmo sistema** serve todos os painéis. O que muda é o **filtro** e a **permissão**:

| Endereço do painel | Quem vê |
|---|---|
| `/areas` | Visão geral: um cartão por área, com contadores (salas em aula, alertas, offline). Só para quem tem acesso a mais de uma área |
| `/areas/area1` | Painel da Área 1 |
| `/areas/area2` | Painel da Área 2 |
| `/areas/area3` | Painel da Área 3 |
| `/areas/area5` | Painel da Área 5 |
| `/salas/{id}` | Detalhe de uma sala: estados, próxima aula, histórico, comandos |

**Quem vê qual painel** depende do **escopo** do perfil (ver [Autenticação](AUTENTICACAO_E_PERMISSOES.md)):

| Usuário | Escopo | Painéis que aparecem |
|---|---|---|
| Segurança da Área 3 | Área 3 | Só `/areas/area3` |
| Central de segurança | Campus 1 | Todas as áreas do Campus 1 |
| Professor | Salas onde tem aula | Só as salas das próprias aulas, no horário |
| Administrador | Universidade | Tudo |

A permissão é conferida **no servidor**: mesmo que alguém digite `/areas/area1` no navegador, sem escopo para a Área 1 a resposta é "sem permissão".

### 4.1 O que cada cartão de sala mostra

Esboço de um cartão do painel (cada sala é um cartão, como no painel do original):

```
┌───────────────────────────────────────────────┐
│ Sala 101 · Bloco A                  ● Online  │
│───────────────────────────────────────────────│
│ Ar-condicionado   LIGADO  · configurado 22 °C │
│ Temperatura atual  sem sensor                 │
│ Porta (física)     FECHADA                    │
│ Acesso             LIBERADO até 22:30         │
│───────────────────────────────────────────────│
│ Agora: Cálculo I (19:00–22:30) · Prof. Fulano │
│ Próxima: Física II amanhã 08:00               │
│───────────────────────────────────────────────│
│ ⚠ nenhum alerta                               │
│ [Liberar] [Bloquear] [Ar −] [Ar +] [Histórico]│
└───────────────────────────────────────────────┘
```

| Campo | De onde vem | Observação |
|---|---|---|
| Identificação | Cadastro da sala | Nome de exibição + bloco |
| Conexão do ESP32 | LWT + batimento (`dispositivo/status`, `dispositivo/info`) | Online, offline (há quanto tempo) |
| Temperatura atual | `temperatura` | Só com sensor (decisão D2). Sem sensor: "sem sensor" |
| Temperatura configurada | `ar/status` (último comando **confirmado**) | Se houver comando pendente, mostra "enviando..." |
| Estado do ar | `ar/status` | É o último comando confirmado, não uma medição (como no original, RN24) |
| Porta (física) | `porta/status` | Aberta, fechada, desconhecida (offline) ou sem sensor |
| Acesso | Servidor (janela) + `acesso/status` | Bloqueado, liberado (até quando), destravando |
| Aula atual / próxima aula | Agendamento | — |
| Alertas | Tabela de alertas abertos | Em vermelho, com botão "reconhecer" para a segurança |
| Histórico | Banco | Últimos eventos; link para a consulta completa |

**Cores do cartão** (sempre com texto junto, para quem não distingue cores):

| Cor | Quando |
|---|---|
| Verde | Online e sem alertas |
| Azul | Em aula (janela ativa) |
| Amarelo | Comando sem resposta, sensor instável |
| Vermelho | Alerta de porta ou automação não executada |
| Cinza | Offline |

### 4.2 Atualização em tempo real

O painel abre um **WebSocket** com o backend e recebe só as mudanças das salas que ele pode ver. Não precisa recarregar a página nem perguntar a cada 2 s, como no original.

---

## 5. Como incluir uma área, sala ou dispositivo

**Nenhum passo abaixo exige mudar código.**

```mermaid
flowchart TD
    A(["Administrador"]) --> B{"O que incluir?"}
    B -- "Área ou bloco" --> C["Cadastra no painel:<br/>nome + identificador"]
    B -- "Sala" --> D["Cadastra a sala no bloco:<br/>nome, identificador,<br/>antecedência, tempo máx. de porta aberta"]
    B -- "Dispositivo" --> E["Registra o ESP32 na sala:<br/>identificador, função,<br/>protocolo do ar, sensores"]
    E --> F["Sistema gera a senha MQTT<br/>e mostra uma única vez"]
    F --> G["Técnico grava o firmware e,<br/>pelo cabo USB, a configuração:<br/>Wi-Fi, identificador, senha, caminho"]
    G --> H["ESP32 conecta e publica online"]
    H --> I{"Caminho do tópico<br/>bate com o cadastro?"}
    I -- Sim --> J(["Sala aparece online no painel da área"])
    I -- Não --> K["Backend descarta e<br/>alerta o administrador"]
    C --> L(["Painel da área já existe<br/>(vazio até ter salas)"])
    D --> M(["Sala aparece no painel<br/>como 'sem dispositivo'"])
```

### Checklist de instalação de uma sala nova

| # | Item |
|---|---|
| 1 | Sala cadastrada no bloco certo, com identificador definitivo |
| 2 | Protocolo infravermelho do ar testado na bancada com o comando serial (`marca N`, `ligar`, `desligar`) |
| 3 | ESP32 posicionado com o LED IR a **10–20 cm do visor** do ar (limite descoberto no original) |
| 4 | Microswitch instalado e testado (ver [Sensor de porta](SENSOR_DE_PORTA.md#9-plano-de-teste-quando-for-implementado)) |
| 5 | Fechadura no contato NO do relé, diodo 1N4007 no lugar |
| 6 | Saída de emergência testada **sem energia** |
| 7 | Sinal Wi-Fi no ponto de instalação melhor que −75 dBm (o ESP32 informa em `dispositivo/info`) |
| 8 | Teste no painel: ligar/desligar o ar, liberar a porta, abrir e fechar a porta |
| 9 | Aula de teste cadastrada para dali a 20 minutos: conferir a automação |

---

## 6. Sem conflito entre salas

Três coisas garantem que um comando para a Sala 101 nunca afete a Sala 102:

1. **Tópicos diferentes**: cada dispositivo tem o seu ramo (`.../sala101/esp-3c71bf/...`).
2. **ACL no broker**: o ESP32 da Sala 102 não consegue nem **ler** os comandos da Sala 101.
3. **Banco**: todo comando é gravado com o `dispositivo_id`, e a confirmação só é aceita se vier do mesmo dispositivo.

E um cuidado de **instalação**: como o sinal infravermelho se espalha, dois ESP32 em **salas vizinhas com vidro** ou divisória baixa poderiam, em tese, atingir o ar errado. Com o alcance curto atual (10–20 cm), o risco é muito pequeno, mas deve ser conferido em cada instalação.

---

## 7. Vários dispositivos na mesma sala

| Caso | Como fica |
|---|---|
| Sala com **dois aparelhos de ar** | Dois dispositivos, função `ar`. A agenda manda o comando para **todos** os dispositivos de ar da sala |
| Um ESP32 para o **ar** e outro para a **porta** (porta longe do ar) | Funções `ar` e `porta`. Os comandos de acesso vão só para o de função `porta` |
| Um ESP32 faz tudo (caso do piloto) | Função `ar+porta` |

A função fica no cadastro do dispositivo e o backend usa isso para saber **para quem** mandar cada comando.

---

[← Anterior: Sensor de porta](SENSOR_DE_PORTA.md) · [Próximo: Sistema de agendamento →](SISTEMA_DE_AGENDAMENTO.md)
