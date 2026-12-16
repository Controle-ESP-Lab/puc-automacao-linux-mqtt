# Diagramas

[← Voltar para o início](README.md)

Os diagramas principais da proposta, reunidos num lugar só para facilitar a apresentação. Cada um tem o link para o documento onde é explicado em detalhe.

| # | Diagrama | Tipo |
|---|---|---|
| 1 | [Antes e depois](#1-antes-e-depois) | Arquitetura |
| 2 | [Arquitetura geral](#2-arquitetura-geral) | Arquitetura |
| 3 | [Implantação e rede](#3-implantação-e-rede) | Infraestrutura |
| 4 | [Hierarquia da universidade](#4-hierarquia-da-universidade) | Estrutura |
| 5 | [Comunicação MQTT: quem publica o quê](#5-comunicação-mqtt-quem-publica-o-quê) | Comunicação |
| 6 | [Comando com confirmação](#6-comando-com-confirmação) | Sequência |
| 7 | [Conexão, LWT e reconciliação](#7-conexão-lwt-e-reconciliação) | Sequência |
| 8 | [Automação da aula (início e fim)](#8-automação-da-aula-início-e-fim) | Fluxo |
| 9 | [Ciclo de vida de uma aula](#9-ciclo-de-vida-de-uma-aula) | Estados |
| 10 | [Controle de acesso (RBAC)](#10-controle-de-acesso-rbac) | Fluxo |
| 11 | [Porta: estado físico e acesso](#11-porta-estado-físico-e-acesso) | Estados |
| 12 | [Classificação de um evento de porta](#12-classificação-de-um-evento-de-porta) | Fluxo |
| 13 | [Modelo de dados (resumo)](#13-modelo-de-dados-resumo) | Entidade-relacionamento |

---

## 1. Antes e depois

```mermaid
flowchart LR
    subgraph ANTES["Hoje"]
        direction TB
        C1["Celular"] -- "HTTP, Wi-Fi próprio" --> E1["ESP32<br/>página, login, usuários,<br/>agenda, histórico,<br/>IR, relé, sensor"]
    end
    subgraph DEPOIS["Proposta"]
        direction TB
        C2["Navegador"] -- "HTTPS" --> S["Servidor Linux<br/>página, login, RBAC,<br/>agenda, histórico, alertas"]
        S -- "MQTT + TLS" --> E2["ESP32<br/>IR, relé, sensor"]
        S -- "MQTT + TLS" --> E3["ESP32<br/>IR, relé, sensor"]
    end
    ANTES ==> DEPOIS
```

Detalhes: [Contexto](CONTEXTO_DO_PROJETO.md#7-o-que-é-reaproveitado-e-para-onde-vai).

---

## 2. Arquitetura geral

```mermaid
flowchart TB
    subgraph P["Pessoas"]
        PR["Professor"]
        SG["Segurança"]
        AD["Administrador"]
    end
    subgraph S["Servidor Linux"]
        NG["Nginx (HTTPS)"]
        API["Backend: API + WebSocket<br/>regras de negócio e RBAC"]
        WK["Worker: agendador,<br/>ponte MQTT, monitor"]
        DB[("PostgreSQL")]
        MQ["Mosquitto"]
        NTP["chrony (NTP)"]
    end
    subgraph D["Salas"]
        E1["ESP32 sala A"]
        E2["ESP32 sala B"]
        EN["ESP32 ..."]
    end
    PR --> NG
    SG --> NG
    AD --> NG
    NG --> API
    API <--> DB
    WK <--> DB
    API --> MQ
    WK <--> MQ
    MQ <-- "TLS 8883" --> E1
    MQ <-- "TLS 8883" --> E2
    MQ <-- "TLS 8883" --> EN
    E1 -.-> NTP
    E2 -.-> NTP
```

Detalhes: [Arquitetura](ARQUITETURA_DO_SISTEMA.md#1-visão-geral).

---

## 3. Implantação e rede

```mermaid
flowchart LR
    subgraph ADM["Rede administrativa"]
        PC["PCs da segurança e TI"]
    end
    subgraph USR["Rede da universidade"]
        CEL["Celulares e notebooks"]
    end
    subgraph SRV["Servidor Linux"]
        P443["443 Nginx"]
        P22["22 SSH"]
        P8883["8883 Mosquitto TLS"]
        P123["123 NTP"]
        LOC["Só local:<br/>1883 Mosquitto,<br/>5432 PostgreSQL,<br/>8000 backend"]
    end
    subgraph IOT["VLAN de dispositivos"]
        ESP["ESP32"]
    end
    PC --> P443
    PC --> P22
    CEL --> P443
    ESP --> P8883
    ESP --> P123
    P443 --> LOC
    P8883 --> LOC
```

Detalhes: [Servidor Linux](SERVIDOR_LINUX.md) e [Segurança](SEGURANCA_E_DISPONIBILIDADE.md#4-rede).

---

## 4. Hierarquia da universidade

```mermaid
flowchart TD
    U["Universidade<br/>PUC Goiás"] --> C["Campus / Unidade"]
    C --> A1["Área 1"]
    C --> A2["Área 2"]
    C --> A3["Área 3 (piloto)"]
    C --> A5["Área 5"]
    A3 --> B["Bloco"]
    B --> S1["Sala"]
    B --> S2["Sala"]
    S1 --> D1["Dispositivo ESP32"]
    S2 --> D2["Dispositivo ESP32"]
    S2 --> D3["Dispositivo ESP32<br/>(2º ar)"]
```

Detalhes: [Gerenciamento de áreas](GERENCIAMENTO_DE_AREAS.md).

---

## 5. Comunicação MQTT: quem publica o quê

```mermaid
flowchart LR
    B["Backend"]
    M(("Mosquitto"))
    E["ESP32<br/>puc/campus/area/bloco/sala/dispositivo"]
    B -- "ar/comando<br/>acesso/comando<br/>dispositivo/config" --> M
    M -- "entrega" --> E
    E -- "ar/status, acesso/status<br/>porta/status, porta/evento<br/>temperatura, alerta<br/>dispositivo/status, info, ack" --> M
    M -- "entrega" --> B
    M -. "LWT: dispositivo/status = offline" .-> B
```

Detalhes: [Comunicação MQTT](COMUNICACAO_MQTT.md#3-tabela-de-tópicos).

---

## 6. Comando com confirmação

```mermaid
sequenceDiagram
    actor U as Segurança
    participant A as Backend
    participant D as PostgreSQL
    participant M as Mosquitto
    participant E as ESP32
    U->>A: Liberar acesso da sala 101
    A->>A: Sessão, permissão e escopo
    A->>D: comando (id, autor, expira em 10 s) + auditoria
    A->>M: acesso/comando (QoS 1, não retido)
    M->>E: comando
    E->>E: id novo? não venceu? pulso livre?
    E->>E: pulso de 1 s
    E->>M: dispositivo/ack (executado)
    M->>A: ack
    A->>D: comando = executado
    A-->>U: "Acesso liberado" (WebSocket)
```

Detalhes: [Arquitetura](ARQUITETURA_DO_SISTEMA.md#6-um-comando-do-começo-ao-fim).

---

## 7. Conexão, LWT e reconciliação

```mermaid
sequenceDiagram
    participant E as ESP32
    participant M as Mosquitto
    participant B as Backend
    E->>M: CONNECT (TLS, senha, LWT offline, clean session)
    E->>M: SUBSCRIBE comandos e config
    E->>M: dispositivo/status online (retido)
    E->>M: estado completo + eventos guardados
    M->>B: estados
    B->>B: desejado x reportado
    B->>M: comando NOVO para o ar, se precisar
    Note over B: Pulsos de fechadura nunca são reenviados
    Note over E: queda de energia
    M->>B: LWT: offline (até 45 s)
    B->>B: porta = desconhecida, alerta
```

Detalhes: [Comunicação MQTT](COMUNICACAO_MQTT.md#6-conexão-lwt-e-onlineoffline).

---

## 8. Automação da aula (início e fim)

```mermaid
flowchart TD
    T(["Agendador, a cada 30 s"]) --> Q1{"Alguma aula com preparo<br/>pendente e horário chegado?"}
    Q1 -- Sim --> V1{"Aula ainda<br/>não acabou?"}
    V1 -- Não --> F1["Marca falha + alerta"]
    V1 -- Sim --> O1{"Sala online?"}
    O1 -- Não --> F2["Alerta: sala offline<br/>tenta quando voltar"]
    O1 -- Sim --> P1["Ar: ligado, frio, temperatura da aula"]
    P1 --> P2["Abre janela de acesso + 1 pulso"]
    P2 --> P3["Painel + histórico"]
    Q1 -- Não --> Q2{"Alguma aula<br/>terminando?"}
    P3 --> Q2
    F1 --> Q2
    F2 --> Q2
    Q2 -- Não --> T
    Q2 -- Sim --> V2{"Outra aula na sala<br/>em até 15 min?<br/>Ou manter ligada?"}
    V2 -- Sim --> T
    V2 -- Não --> E1["Desliga o ar + fecha a janela"]
    E1 --> E2{"Porta aberta?"}
    E2 -- Sim --> E3["Alerta: sala encerrada<br/>com a porta aberta"]
    E2 -- Não --> T
    E3 --> T
```

Detalhes: [Sistema de agendamento](SISTEMA_DE_AGENDAMENTO.md#5-automação-de-início-15-minutos-antes).

---

## 9. Ciclo de vida de uma aula

```mermaid
stateDiagram-v2
    [*] --> agendada
    agendada --> suspensa: dia sem aula
    agendada --> cancelada: cancelada
    agendada --> preparada: preparo (T-15)
    agendada --> falha: acabou sem preparo
    preparada --> em_andamento: início
    preparada --> cancelada: cancelada em cima da hora
    em_andamento --> encerrada: fim executado
    suspensa --> [*]
    cancelada --> [*]
    encerrada --> [*]
    falha --> [*]
```

Detalhes: [Sistema de agendamento](SISTEMA_DE_AGENDAMENTO.md#12-ciclo-de-vida-de-uma-ocorrência).

---

## 10. Controle de acesso (RBAC)

```mermaid
flowchart LR
    subgraph PESSOAS["Usuário"]
        U["Fulano"]
    end
    subgraph ATRIB["Atribuições (perfil + escopo)"]
        A1["Professor<br/>em Área 3 / Bloco A"]
        A2["Segurança<br/>em Área 3"]
    end
    subgraph PERM["Permissões"]
        P1["agenda.criar_propria"]
        P2["painel.ver"]
        P3["acesso.liberar"]
        P4["alerta.reconhecer"]
    end
    U --> A1
    U --> A2
    A1 --> P1
    A1 --> P2
    A2 --> P2
    A2 --> P3
    A2 --> P4
    PERM --> CHK{"Pedido: permissão certa<br/>E sala dentro do escopo?"}
    CHK -- Sim --> OK["Executa + auditoria"]
    CHK -- Não --> NO["403 + registro"]
```

Detalhes: [Autenticação e permissões](AUTENTICACAO_E_PERMISSOES.md#9-como-a-permissão-é-conferida).

---

## 11. Porta: estado físico e acesso

```mermaid
stateDiagram-v2
    direction LR
    state "Físico (microswitch)" as F {
        [*] --> Fechada
        Fechada --> Aberta: solto
        Aberta --> Fechada: pressionado
        Fechada --> Desconhecida: offline
        Aberta --> Desconhecida: offline
        Desconhecida --> Fechada: online
        Desconhecida --> Aberta: online
    }
    state "Acesso (servidor)" as AC {
        [*] --> Bloqueado
        Bloqueado --> Liberado: janela abre
        Liberado --> Bloqueado: janela fecha
        Liberado --> Destravando: pulso
        Destravando --> Liberado: 1 s
        Bloqueado --> Destravando: pulso manual
        Destravando --> Bloqueado: 1 s, fora da janela
    }
```

Detalhes: [Sensor de porta](SENSOR_DE_PORTA.md#5-estado-físico-da-porta--estado-do-acesso).

---

## 12. Classificação de um evento de porta

```mermaid
flowchart TD
    A(["Evento: porta ABRIU"]) --> B{"Pulso há<br/>até 15 s?"}
    B -- Sim --> C["Entrada autorizada<br/>(com o nome de quem liberou)"]
    B -- Não --> D{"Janela de aula<br/>aberta?"}
    D -- Sim --> E["Durante a aula<br/>(sem alerta)"]
    D -- Não --> F["ALERTA: porta aberta<br/>sem liberação"]
    C --> G{"Aberta além do<br/>tempo da sala?"}
    E --> G
    F --> G
    G -- "Sim, fora de aula" --> H["ALERTA: porta aberta<br/>há muito tempo"]
    G -- Não --> I(["Aguarda fechar"])
    H --> I
    I --> J(["Evento: porta FECHOU<br/>alertas de porta se encerram"])
```

Detalhes: [Sensor de porta](SENSOR_DE_PORTA.md#6-regras-no-servidor).

---

## 13. Modelo de dados (resumo)

```mermaid
erDiagram
    CAMPUS ||--o{ AREA : tem
    AREA ||--o{ BLOCO : tem
    BLOCO ||--o{ SALA : tem
    SALA ||--o{ DISPOSITIVO : tem
    SALA ||--o{ AULA : recebe
    AGENDAMENTO ||--o{ AULA : gera
    USUARIO ||--o{ AGENDAMENTO : agenda
    USUARIO ||--o{ USUARIO_PAPEL : tem
    PAPEL ||--o{ USUARIO_PAPEL : define
    DISPOSITIVO ||--o{ COMANDO : recebe
    DISPOSITIVO ||--o{ EVENTO_PORTA : registra
    SALA ||--o{ ALERTA : gera
    USUARIO ||--o{ AUDITORIA : registra
```

Detalhes: [Banco de dados](BANCO_DE_DADOS.md#2-diagrama-entidade-relacionamento).

---

[← Anterior: Segurança e disponibilidade](SEGURANCA_E_DISPONIBILIDADE.md) · [Próximo: Roadmap de implementação →](ROADMAP_DE_IMPLEMENTACAO.md)
