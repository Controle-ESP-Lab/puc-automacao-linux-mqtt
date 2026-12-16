# Sistema de agendamento

[← Voltar para o início](README.md)

Como os professores cadastram aulas e como o sistema prepara e encerra a sala **sozinho**. É a evolução da aba **Agenda** do projeto original, que hoje fica dentro do ESP32 e só o segurança usa.

---

## 1. O que muda em relação ao original

| Original (no ESP32) | Proposta (no servidor) |
|---|---|
| Só o segurança cadastra | **Professores** cadastram as próprias aulas; administrador cadastra qualquer uma |
| Aula = dias da semana + horário, sem data | Aula com **data**, ou **série recorrente** com data de início e de fim (o semestre) |
| Máximo de 30 aulas, uma sala | Sem limite prático, **todas as salas** |
| Uma temperatura para todas as aulas | **Temperatura por aula** |
| Não verifica conflito | **Recusa** duas aulas na mesma sala no mesmo horário |
| Se o ESP32 perder o minuto exato, a automação não acontece (RN47) | Se atrasar, executa **assim que possível**, enquanto a aula não acabou |
| Feriado: tem que apagar a aula | **Calendário de dias sem aula** suspende as automações |
| Depende do relógio do ESP32 (perde a hora ao reiniciar) | Usa o relógio do servidor (NTP) |

---

## 2. Dados de um agendamento

| Campo | Obrigatório | Regra |
|---|:---:|---|
| Área | ✅ | Só áreas do escopo do professor |
| Bloco | ✅ | Do mesmo campus e área |
| Sala | ✅ | Só salas autorizadas para o professor |
| Disciplina | ✅ | Escolhida da lista de disciplinas (código + nome) |
| Data | ✅ | Para aula única. Para série: data de início e data de fim |
| Horário de início | ✅ | HH:MM |
| Horário de término | ✅ | Depois do início; duração máxima de 6 h (configurável) |
| Temperatura desejada | ✅ | Dentro dos limites do aparelho da sala (17–30 °C no Elgin). Valor sugerido: o padrão da sala |
| Recorrência | — | Nenhuma, ou semanal em dias escolhidos (seg a sáb) até a data de fim |
| Observação | — | Texto livre, aparece no painel da segurança |

O **professor** do agendamento é quem está logado. O administrador pode cadastrar em nome de outro professor (fica registrado na auditoria).

---

## 3. Recorrência: série e ocorrências

Uma aula semanal do semestre inteiro é cadastrada **uma vez** (a **série**), e o sistema gera **uma ocorrência por dia de aula**:

```mermaid
flowchart LR
    S["Série<br/>Cálculo I · Sala 101<br/>Seg e Qua · 19:00–22:30 · 22 °C<br/>de 01/03 a 30/06"] --> O1["Ocorrência<br/>seg 01/03 19:00"]
    S --> O2["Ocorrência<br/>qua 03/03 19:00"]
    S --> O3["Ocorrência<br/>seg 08/03 19:00"]
    S --> O4["..."]
    S --> O5["Ocorrência<br/>qua 30/06 19:00"]
```

- Os **dias da semana** usam a mesma convenção do original: um número em que cada bit é um dia (domingo = 1, segunda = 2, terça = 4... sábado = 64). Segunda e quarta = 2 + 8 = **10**.
- **Editar ou cancelar** pode valer para **uma ocorrência** ("hoje não vai ter aula") ou para **a série a partir de uma data** ("mudou de sala a partir de abril").
- **Dias sem aula** (feriados, recesso) ficam num calendário cadastrado pelo administrador. As ocorrências nesses dias são criadas como **suspensas** e não disparam automação.

> **Por que gerar as ocorrências em vez de calcular na hora?** Porque assim o banco consegue **impedir conflitos sozinho** (cada ocorrência é um intervalo de tempo numa sala) e cada ocorrência guarda o seu próprio resultado: "preparada às 18:45:02", "encerrada às 22:30:01", "falhou: sala offline".

---

## 4. Validações e conflitos

```mermaid
flowchart TD
    A(["Professor envia o agendamento"]) --> B{"Sala no escopo<br/>do professor?"}
    B -- Não --> X1["Recusa: sala não autorizada"]
    B -- Sim --> C{"Fim depois do início?<br/>Duração até 6 h?<br/>Não está no passado?"}
    C -- Não --> X2["Recusa: horário inválido"]
    C -- Sim --> D{"Temperatura dentro<br/>dos limites do aparelho?"}
    D -- Não --> X3["Recusa: temperatura fora do limite"]
    D -- Sim --> E["Gera as ocorrências"]
    E --> F{"Alguma ocorrência choca<br/>com outra aula na mesma sala?"}
    F -- Sim --> X4["Recusa e mostra as datas em conflito<br/>e quem está usando a sala"]
    F -- Não --> G["Grava série + ocorrências<br/>+ auditoria"]
    G --> H(["Aparece no painel e na agenda da sala"])
```

**Regra de conflito:** duas aulas na **mesma sala** não podem ter **intervalos que se sobrepõem**. Encostar é permitido: uma aula que termina às 19:00 e outra que começa às 19:00 **não** conflitam.

Essa regra é garantida em **dois lugares**:

1. no **backend**, que mostra uma mensagem clara ("conflito com Física II, Prof. Beltrano, nas quartas de março");
2. no **banco**, com uma *restrição de exclusão* do PostgreSQL. Mesmo que dois professores cliquem em "salvar" no mesmo segundo, **só um** consegue (ver [Banco de dados](BANCO_DE_DADOS.md#4-sql-de-referência)).

A antecedência de 15 minutos **não** entra no conflito: se uma aula termina às 19:00 e a próxima começa às 19:00, a preparação da segunda (18:45) acontece com a sala ainda em uso, o que é normal (o ar já está ligado).

---

## 5. Automação de início (15 minutos antes)

Para cada ocorrência, quando chega `início − antecedência da sala` (padrão: 15 min):

```mermaid
flowchart TD
    A(["Agendador: ocorrência com preparo pendente<br/>e horário de preparo já chegou"]) --> B{"A aula ainda<br/>não acabou?"}
    B -- Não --> P["Marca como perdida<br/>e alerta a segurança"]
    B -- Sim --> C{"Dia suspenso<br/>ou aula cancelada?"}
    C -- Sim --> Z(["Nada a fazer"])
    C -- Não --> D{"Dispositivos da sala<br/>online?"}
    D -- Não --> E["Alerta: sala offline,<br/>aula não preparada.<br/>Tenta de novo quando voltar"]
    D -- Sim --> F["1. Comando ar.definir:<br/>ligado, frio, temperatura da aula"]
    F --> G["2. Abre a janela de acesso<br/>até o fim da aula"]
    G --> H["3. Comando acesso.pulso<br/>(destrava a porta uma vez)"]
    H --> I["4. Painel atualizado<br/>(WebSocket)"]
    I --> J["5. Histórico: AUTOMÁTICO,<br/>preparo da aula X"]
    J --> K{"Confirmações<br/>em 10 s?"}
    K -- Sim --> L(["Ocorrência = preparada"])
    K -- Não --> M["Alerta: comando sem resposta"]
```

Os cinco passos pedidos na orientação, e como cada um é feito:

| # | Passo | Como |
|---|---|---|
| 1 | Acionar o ar-condicionado | `ar.definir` com `ligado: true`, modo frio, ventilação automática (como no original, RN20) |
| 2 | Configurar a temperatura desejada | No **mesmo** comando: o ar recebe o estado completo, com a temperatura da aula. O limite é o do aparelho (17–30 °C no Elgin) |
| 3 | Liberar o acesso | Abre a **janela de acesso** da sala e dá **um pulso** na fechadura (ver seção 6) |
| 4 | Atualizar o painel | O backend avisa o painel pelo WebSocket assim que chegam as confirmações |
| 5 | Registrar no histórico | Cada comando fica na tabela de comandos com `origem = agenda` e a ocorrência ligada a ele |

---

## 6. O que liberar o acesso significa na prática

A fechadura atual (AGL AL-100, eletromecânica) funciona por **pulso**: o relé fica ligado por 1 s e ela destrava. Manter o relé ligado por muito tempo **esquenta a bobina** (por isso o original limita a 1 s). Então **"liberar o acesso por 3 horas" não pode significar "manter o relé ligado por 3 horas"**.

A proposta separa duas coisas:

| Conceito | O que é | Onde vive |
|---|---|---|
| **Janela de acesso** | Período em que a sala está **liberada** (de 15 min antes até o fim da aula, ou o que a segurança definir) | Servidor |
| **Pulso** | O ato físico de destravar a fechadura por 1 s | ESP32 |

Durante a janela, o que acontece depende da decisão da equipe:

| Opção | Como funciona | Prós | Contras |
|---|---|---|---|
| **A. Pulso único** (igual ao original) | No início da janela, um pulso. Depois, a porta fica como estiver | Nenhuma mudança de hardware; já testado | Se a porta fechar, quem chega depois precisa de alguém para abrir |
| **B. Pulso sob demanda** (proposta) | No início, um pulso. Durante a janela, o **professor da aula** (decisão D1) e a segurança podem pedir novos pulsos pelo celular | Nenhuma mudança de hardware; a porta não fica destravada sem ninguém | Professor precisa usar o celular |
| C. Fechadura de outro tipo | Uma fechadura que pode ficar liberada o tempo todo (ex.: eletroímã ou fechadura para acionamento contínuo) | "Liberado" passa a ser físico | **Peça nova** e reestudo da segurança de saída; só com aprovação |

**A proposta recomenda a opção B**, que não muda o hardware e respeita o limite físico da fechadura.

> **Se for uma catraca (decisão D3):** catracas normalmente aceitam um sinal de "libera um giro" (parecido com o pulso) e algumas têm modo "giro livre". O modelo de janela + pulso funciona igual, mas a catraca precisa obrigatoriamente **liberar o giro sem energia** e ter rota de fuga ao lado (ver [Segurança](SEGURANCA_E_DISPONIBILIDADE.md#8-saída-de-emergência)).

---

## 7. Fim da aula

No horário de término de cada ocorrência:

```mermaid
flowchart TD
    A(["Chegou o fim da aula"]) --> B{"Outra aula começa nesta sala<br/>em até 15 min?"}
    B -- Sim --> C["Mantém tudo<br/>(a próxima aula assume)"]
    B -- Não --> D{"A segurança pediu<br/>para manter a sala ligada?"}
    D -- "Sim, até HH:MM" --> E["Mantém até o horário pedido"]
    D -- Não --> F["Comando ar.definir: desligado"]
    F --> G["Fecha a janela de acesso<br/>(acesso = bloqueado)"]
    G --> H{"Porta aberta<br/>agora?"}
    H -- Sim --> I["Alerta: sala encerrada<br/>com a porta aberta"]
    H -- Não --> J["Histórico: AUTOMÁTICO,<br/>fim da aula X"]
    I --> J
    J --> K(["Ocorrência = encerrada"])
```

- A regra dos 15 minutos é a **mesma do original** (RN41), agora ligada à **sala**, e configurável por sala.
- "Bloquear o acesso" fecha a janela: a partir daí só a segurança libera a porta, e abrir a porta sem liberação gera alerta.
- O ar pode ficar ligado depois do fim se a sala tiver `desligar_ar_no_fim = falso` (como a chave `DESLIGAR_AR_NO_FIM` do original).

---

## 8. Aulas seguidas na mesma sala

| Situação | O que acontece |
|---|---|
| Aula 1 termina 19:00, aula 2 começa 19:00 | Às 18:45 a aula 2 é preparada (ar já ligado: o comando só ajusta a temperatura). Às 19:00 a aula 1 termina, mas como a aula 2 está em andamento, nada é desligado |
| Aula 1 termina 19:00, aula 2 começa 19:10 | Às 19:00, a próxima começa em 10 min (≤ 15): mantém tudo |
| Aula 1 termina 19:00, aula 2 começa 19:40 | Às 19:00 desliga e bloqueia. Às 19:25 prepara de novo |
| Temperaturas diferentes | No preparo da aula 2, o ar recebe a temperatura **da aula 2** |

---

## 9. Quando algo falha

| Problema | Comportamento |
|---|---|
| **Servidor fora do ar** no horário do preparo | Quando ele volta, o agendador encontra a ocorrência com preparo pendente e executa **se a aula ainda não acabou**. Registra "executado com atraso de N min" |
| **ESP32 offline** no horário do preparo | Alerta para a segurança: "Sala 101 offline, Cálculo I às 19:00 não preparada". Quando o ESP32 voltar, se a aula ainda não acabou, o agendador manda **comandos novos** (nunca os antigos) |
| **Comando sem resposta** | Alerta "comando sem resposta". O ar pode ser reenviado como comando novo; o pulso da porta **não** é repetido automaticamente |
| **Ar não obedeceu** (comando confirmado, mas o aparelho não ligou) | Sem sensor de temperatura, o sistema **não tem como saber** (limitação herdada do original, RN24). Com o sensor (D2), o servidor pode alertar "ar ligado há 30 min e a sala não esfriou" |
| **Fim da aula com o servidor fora** | Quando ele volta, executa o encerramento atrasado (desligar o ar), se não houver outra aula em andamento |

---

## 10. Intervenções manuais da segurança

| Ação | Efeito | Registro |
|---|---|---|
| **Manter a sala ligada até HH:MM** | Adia o encerramento automático | Auditoria com usuário, sala, horário e motivo |
| **Encerrar agora** | Desliga o ar e fecha a janela imediatamente | Auditoria |
| **Liberar acesso** fora de aula | Abre uma janela manual (padrão 5 min) + um pulso. Exige **motivo** | Auditoria |
| **Bloquear acesso** | Fecha a janela | Auditoria |
| **Suspender automação da sala** | A sala não recebe automações até ser reativada (manutenção, reforma) | Auditoria |

---

## 11. Como o agendador funciona por dentro

O agendador roda dentro do serviço `puc-worker` e **não depende de ninguém abrir a página**.

- A cada **30 segundos**, ele procura no banco ocorrências com **preparo pendente** cujo horário de preparo já chegou e cuja aula ainda não acabou, e ocorrências com **encerramento pendente** cujo fim já chegou.
- Ele **marca** cada ocorrência que processou (`preparo_executado_em`, `encerramento_executado_em`). Assim, se o serviço reiniciar, **não executa duas vezes**.
- Ele trava as linhas que está processando (`SELECT ... FOR UPDATE SKIP LOCKED`), para que, se um dia houver dois agendadores por engano, eles não peguem a mesma aula.

```sql
-- Ilustrativo: ocorrências que precisam de preparo agora
SELECT a.id
FROM aula a
JOIN sala s ON s.id = a.sala_id
WHERE a.status = 'agendada'
  AND a.preparo_executado_em IS NULL
  AND now() >= lower(a.periodo) - make_interval(mins => s.antecedencia_min)
  AND now() <  upper(a.periodo)
FOR UPDATE OF a SKIP LOCKED;
```

> **Por que procurar no banco a cada 30 s em vez de "agendar um alarme" para cada aula?** Porque alarmes guardados na memória se perdem quando o serviço reinicia. Consultando o banco, o agendador **sempre sabe o que falta fazer**, mesmo depois de uma queda. 30 s atende a meta de executar em até 60 s (RNF-DES-04).

---

## 12. Ciclo de vida de uma ocorrência

```mermaid
stateDiagram-v2
    [*] --> agendada
    agendada --> suspensa: dia sem aula
    agendada --> cancelada: professor ou admin cancela
    agendada --> preparada: preparo executado (T-15)
    agendada --> falha: aula acabou sem preparo
    preparada --> em_andamento: horário de início
    em_andamento --> encerrada: fim da aula executado
    preparada --> cancelada: cancelada em cima da hora
    suspensa --> [*]
    cancelada --> [*]
    encerrada --> [*]
    falha --> [*]
```

Se uma aula é cancelada **depois** do preparo (ar já ligado), o sistema executa o encerramento na hora: desliga o ar e fecha a janela, a não ser que haja outra aula logo em seguida.

---

## 13. Tela do professor

```mermaid
sequenceDiagram
    actor P as Professor
    participant W as Painel
    participant A as Backend
    participant D as PostgreSQL
    P->>W: Agendar aula
    W->>A: Lista de áreas, blocos e salas autorizadas
    A-->>W: Só o que está no escopo dele
    P->>W: Escolhe a sala e a semana
    W->>A: Disponibilidade da sala
    A-->>W: Horários ocupados (sem nome de quem, se não for dele)
    P->>W: Preenche disciplina, horário, temperatura, recorrência
    W->>A: POST /api/agendamentos
    A->>A: Valida permissão, horário, temperatura
    A->>D: Grava série + ocorrências (restrição de conflito)
    alt sem conflito
        D-->>A: OK
        A-->>W: "Agendado: 32 aulas de 01/03 a 30/06"
    else conflito
        D-->>A: Erro de exclusão
        A-->>W: "Conflito em 08/03 e 15/03 às 19:00"
    end
```

---

[← Anterior: Gerenciamento de áreas](GERENCIAMENTO_DE_AREAS.md) · [Próximo: Autenticação e permissões →](AUTENTICACAO_E_PERMISSOES.md)
