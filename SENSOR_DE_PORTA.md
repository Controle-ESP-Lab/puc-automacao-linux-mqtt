# Sensor de porta (microswitch)

[← Voltar para o início](README.md)

Planejamento do **sensor físico de abertura e fechamento da porta** com **microswitch**. Esta funcionalidade é **futura**: o firmware atual não é alterado.

---

## 1. O que é o microswitch

Também chamado de **chave fim de curso** ou **sensor de intrusão de gabinete** (*tamper switch*). É um botão pequeno, com uma alavanca (às vezes com rodinha), que muda de posição quando alguma coisa encosta nele.

Ele tem **três terminais**:

| Terminal | Nome | Quando o botão está **solto** | Quando o botão está **pressionado** |
|---|---|---|---|
| **C** (ou COM) | Comum | — | — |
| **NO** | Normalmente aberto | C e NO **separados** | C e NO **ligados** |
| **NC** | Normalmente fechado | C e NC **ligados** | C e NC **separados** |

**Lógica pedida na orientação:**

| Porta | Botão |
|---|---|
| **Fechada** | **Pressionado** (a folha da porta empurra a alavanca) |
| **Aberta** | **Solto** |

> **Relação com o MC-38:** o projeto original previa um sensor magnético MC-38 no **mesmo GPIO 27**. O microswitch **substitui** o MC-38, com a **mesma lógica elétrica** (porta fechada = pino em LOW). Assim, o código de leitura do original serve de base sem mudança de lógica.

---

## 2. Ligação recomendada

Usar os terminais **C** e **NO**:

| Microswitch | ESP32 |
|---|---|
| **C** (comum) | **GND** |
| **NO** | **D27** (GPIO 27), com `INPUT_PULLUP` |
| **NC** | **Vazio** |

```mermaid
flowchart LR
    subgraph ESP["ESP32"]
        G27["D27 (GPIO 27)<br/>INPUT_PULLUP"]
        GND["GND"]
    end
    subgraph SW["Microswitch no batente"]
        NO["NO"]
        C["C"]
        NC["NC (vazio)"]
    end
    G27 --- NO
    C --- GND
```

**O que o ESP32 lê:**

| Situação | Botão | Contato C–NO | Pino D27 | Estado |
|---|---|---|---|---|
| Porta fechada | Pressionado | Ligado | **LOW** (0 V) | `fechada` |
| Porta aberta | Solto | Separado | **HIGH** (3,3 V pelo pull-up interno) | `aberta` |
| **Fio cortado ou solto** | — | Separado | **HIGH** | `aberta` → **gera alerta** |

### Por que C + NO, e não C + NC?

| Ligação | Porta fechada | Porta aberta | Fio cortado | Resultado |
|---|---|---|---|---|
| **C + NO** (recomendada) | LOW | HIGH | HIGH = "aberta" | Um fio cortado **aparece** como porta aberta e gera alerta. **Falha segura** |
| C + NC | HIGH | LOW | HIGH = "fechada" | Um fio cortado **esconde** a abertura: a porta pode ser aberta sem ninguém saber |

Com C + NO, **cortar o fio não engana o sistema**: ele vê "porta aberta" e avisa a segurança.

### Por que o GPIO 27

| Critério | GPIO 27 |
|---|---|
| Já reservado no projeto original para o sensor de porta | ✅ |
| Tem resistor de pull-up interno | ✅ |
| Não é pino de *strapping* (que muda o modo de boot do ESP32) | ✅ |
| Não é usado pela memória flash | ✅ |
| Não conflita com o IR (D4) nem com o relé (D33) | ✅ |

**Pinos a evitar** para este sensor:

| Pinos | Motivo |
|---|---|
| GPIO 0, 2, 5, 12, 15 | *Strapping*: o nível deles no boot muda o comportamento do ESP32 |
| GPIO 6 a 11 | Ligados à memória flash interna |
| GPIO 34 a 39 | Só entrada e **sem pull-up interno** (precisariam de resistor externo) |
| GPIO 1 e 3 | Comunicação serial (cabo USB) |

### Cabo longo (porta longe do ESP32)

O pull-up interno do ESP32 é fraco (cerca de 45 kΩ). Com um cabo de vários metros, ruído elétrico pode causar leituras falsas. Se acontecer:

1. usar **cabo de par trançado** (um par de um cabo de rede serve);
2. acrescentar um **resistor de 10 kΩ** entre o D27 e o 3V3 (pull-up mais forte);
3. acrescentar um **capacitor de 100 nF** entre o D27 e o GND (filtro).

Os itens 2 e 3 são **peças novas**: só se o teste mostrar que precisa, e com aprovação da equipe.

---

## 3. Instalação mecânica

- O microswitch fica no **batente** (parte fixa); a **porta** empurra a alavanca ao fechar.
- Ajustar a posição para que ele seja pressionado **só com a porta totalmente fechada**. Porta "encostada" deve contar como **aberta**.
- Preferir o modelo com **alavanca e rodinha**: sofre menos desgaste com o atrito da porta.
- Proteger o microswitch e o fio para que não seja fácil pressioná-lo com a mão ou com fita (tentativa de enganar o sensor). Uma caixinha com só a alavanca para fora já ajuda.
- Testar 50 aberturas e fechamentos seguidos antes de considerar instalado.

---

## 4. Debounce (a "tremida")

Quando uma chave mecânica muda de posição, o contato **treme** por alguns milissegundos: o pino oscila entre LOW e HIGH antes de ficar estável. Sem filtro, uma única abertura viraria vários "abriu, fechou, abriu".

**Regra (a mesma do original, RN38):** só aceitar a mudança se o novo valor ficar **estável por 100 ms**. O valor fica em `dispositivo/config` (`debounce_ms`), ajustável entre 20 e 500 ms.

```mermaid
flowchart TD
    A(["Lê o D27 a cada volta do loop"]) --> B{"Leitura diferente<br/>da anterior?"}
    B -- Sim --> C["Anota o momento da mudança"]
    C --> A
    B -- Não --> D{"Diferente do estado confirmado<br/>e estável há 100 ms?"}
    D -- Não --> A
    D -- Sim --> E["Confirma o novo estado"]
    E --> F["Publica porta/status (retido)<br/>e porta/evento"]
    F --> A
```

O debounce fica **no ESP32** porque trata milissegundos. A **interpretação** (foi entrada autorizada? é alerta?) fica **no servidor**.

---

## 5. Estado físico da porta × estado do acesso

São **duas informações diferentes**, e o painel mostra as duas separadas:

| Informação | Vem de | Valores | Pergunta que responde |
|---|---|---|---|
| **Estado físico da porta** | Microswitch | `aberta`, `fechada`, `desconhecida`, `sem_sensor` | "A porta **está** aberta?" |
| **Estado do acesso** | Servidor (janela de liberação) + relé | `bloqueado`, `liberado`, `destravando` (durante o pulso de 1 s) | "Alguém **pode** entrar agora?" |

**As combinações possíveis:**

| Físico \ Acesso | **Bloqueado** | **Liberado** (janela de aula ou liberação manual) |
|---|---|---|
| **Fechada** | ✅ Normal fora de aula | ✅ Normal: sala pronta, aguardando a turma |
| **Aberta** | ⚠️ **Alerta**, a não ser que seja até 15 s depois de um pulso (entrada autorizada) | ✅ Normal durante a aula. Alerta só se passar do tempo configurado para a sala |
| **Desconhecida** (ESP32 offline) | ⚠️ Alerta de dispositivo offline | ⚠️ Alerta de dispositivo offline, com prioridade maior (aula acontecendo) |

```mermaid
stateDiagram-v2
    direction LR
    state "Estado físico (sensor)" as FIS {
        [*] --> Fechada
        Fechada --> Aberta: botão solto
        Aberta --> Fechada: botão pressionado
        Fechada --> Desconhecida: ESP32 offline
        Aberta --> Desconhecida: ESP32 offline
        Desconhecida --> Fechada: volta online
        Desconhecida --> Aberta: volta online
    }
    state "Estado do acesso (servidor)" as ACE {
        [*] --> Bloqueado
        Bloqueado --> Liberado: janela da aula ou liberação manual
        Liberado --> Bloqueado: fim da aula ou bloqueio manual
        Liberado --> Destravando: pulso na fechadura
        Destravando --> Liberado: 1 s depois
        Bloqueado --> Destravando: pulso manual da segurança
        Destravando --> Bloqueado: 1 s depois, fora da janela
    }
```

> **Importante:** "porta fechada" **não** quer dizer "porta trancada". A fechadura volta a travar sozinha depois do pulso (RN16 do original), mas o sistema **não tem sensor da lingueta** para confirmar que ela realmente travou. O painel deve escrever "Porta: fechada" e "Acesso: bloqueado", nunca "Porta trancada".

---

## 6. Regras no servidor

| Código | Regra | Origem |
|---|---|---|
| RP-01 | Porta abriu até **15 s** depois de um pulso → "entrada autorizada", com o nome de quem liberou | RN33 |
| RP-02 | Porta abriu **sem pulso recente** e **fora da janela de aula** → alerta **"porta aberta sem liberação"** | RN34 |
| RP-03 | Porta aberta por mais que o **tempo máximo da sala** (padrão 60 s fora de aula) → alerta **"porta aberta há muito tempo"** | RN35 |
| RP-04 | Durante a janela de aula (15 min antes até o fim), RP-02 e RP-03 não geram alerta | RN42 |
| RP-05 | No **fim da aula**, se a porta estiver aberta → alerta **"sala encerrada com a porta aberta"** | Nova |
| RP-06 | Porta fechou → alerta de porta aberta se encerra sozinho, e o histórico registra | RN36 |
| RP-07 | ESP32 offline → estado físico vira **desconhecida** e alerta de dispositivo offline | Nova |
| RP-08 | Mais de **20 mudanças em 1 minuto** → alerta **"sensor instável"** (mau contato ou alguém mexendo) | Nova |
| RP-09 | **Pulsos na fechadura sem nenhuma abertura** detectada por vários dias seguidos → alerta **"verificar sensor"** (pode estar travado) | Nova |
| RP-10 | Evento recebido com `atrasado: true` → vai para o histórico com o horário original, mas **não** gera alerta novo se a situação já se resolveu | Nova |

Os tempos (15 s, 60 s, 20 mudanças) ficam no **cadastro da sala**, não no código.

---

## 7. Histórico

Cada mudança vira uma linha na tabela `evento_porta` (ver [Banco de dados](BANCO_DE_DADOS.md)):

| Campo | Exemplo |
|---|---|
| Sala | Área 3 / Bloco A / Sala 101 |
| Estado | aberta |
| Ocorrido em (horário do ESP32) | 24/02/2027 18:45:09 |
| Recebido em (horário do servidor) | 24/02/2027 18:45:09 |
| Classificação | entrada autorizada |
| Relacionado a | Pulso das 18:45:06 (agenda: Cálculo I) |
| Atrasado | não |

Os dois horários (do ESP32 e do servidor) existem para mostrar quando um evento ficou guardado durante uma queda de conexão.

---

## 8. Falhas e como identificar

| Falha | Como o sistema percebe | O que mostra |
|---|---|---|
| ESP32 sem energia ou travado | LWT do broker ou falta de batimento | Porta **desconhecida** + alerta offline |
| Wi-Fi fora | Mesmo que acima | Mesmo que acima. Os eventos ficam na fila do ESP32 e chegam depois |
| Fio do sensor cortado | Leitura vira HIGH ("aberta") | Alerta de porta aberta (RP-02/RP-03) |
| Mau contato | Muitas mudanças em pouco tempo | Alerta "sensor instável" (RP-08) |
| Sensor desalinhado (nunca é pressionado) | Porta sempre "aberta" | Alerta de porta aberta há muito tempo |
| Sensor travado pressionado | Porta sempre "fechada", mesmo com entradas | Alerta "verificar sensor" (RP-09) |
| Sensor não instalado | Configuração do dispositivo | Painel mostra "sem sensor", sem alertas de porta |

> **Evolução futura (não faz parte desta proposta):** com dois resistores no fim do cabo e uma entrada analógica, dá para diferenciar "fio cortado" de "porta aberta" e de "fio em curto". É a técnica usada em centrais de alarme profissionais. Exigiria peças novas.

---

## 9. Plano de teste (quando for implementado)

| # | Teste | Esperado |
|---|---|---|
| 1 | Pressionar e soltar o microswitch com a mão, olhando o comando serial `info` | `fechada` pressionado, `aberta` solto |
| 2 | Abrir e fechar a porta 50 vezes | 50 aberturas e 50 fechamentos no histórico, sem mudanças "fantasmas" |
| 3 | Liberar pelo painel e abrir a porta em até 15 s | Histórico: "entrada autorizada" |
| 4 | Abrir a porta sem liberar, fora de aula | Alerta "porta aberta sem liberação" |
| 5 | Deixar a porta aberta 2 min fora de aula | Alerta "porta aberta há muito tempo" |
| 6 | Mesma coisa durante a janela de uma aula | **Sem** alerta |
| 7 | Soltar o fio do D27 | Porta aparece como aberta + alerta |
| 8 | Tirar o ESP32 da tomada | Porta "desconhecida" em até 45 s |
| 9 | Abrir a porta com o Wi-Fi desligado e religar | Evento chega com `atrasado: true` e o horário certo |

---

[← Anterior: Comunicação MQTT](COMUNICACAO_MQTT.md) · [Próximo: Gerenciamento de áreas →](GERENCIAMENTO_DE_AREAS.md)
