# Arquitetura do sistema

[← Voltar para o início](README.md)

Este documento mostra **as peças do sistema novo**, **quem faz o quê** e **por que cada tecnologia foi escolhida**.

---

## 1. Visão geral

```mermaid
flowchart TB
    subgraph USUARIOS["Pessoas"]
        PROF["Professor<br/>(celular ou PC)"]
        SEG["Segurança<br/>(PC da portaria ou celular)"]
        ADM["Administrador"]
    end

    subgraph SERVIDOR["Servidor Linux (Ubuntu Server LTS)"]
        NGX["Nginx<br/>HTTPS + arquivos do painel"]
        API["Backend (Python / FastAPI)<br/>API REST + WebSocket<br/>regras de negócio, RBAC"]
        AGD["Agendador<br/>automação das aulas"]
        PON["Ponte MQTT<br/>recebe estados e eventos,<br/>envia comandos"]
        MON["Monitor<br/>online/offline, alertas"]
        DB[("PostgreSQL<br/>usuários, salas, agenda,<br/>histórico, auditoria")]
        MQ["Eclipse Mosquitto<br/>broker MQTT"]
        NTP["chrony<br/>servidor de hora (NTP)"]
    end

    subgraph SALAS["Salas (uma linha por sala)"]
        E1["ESP32 Área 3 / Sala 101"]
        E2["ESP32 Área 1 / Sala 205"]
        E3["ESP32 ..."]
    end

    PROF -- "HTTPS" --> NGX
    SEG -- "HTTPS" --> NGX
    ADM -- "HTTPS" --> NGX
    NGX --> API
    API <--> DB
    AGD <--> DB
    MON <--> DB
    API --> PON
    AGD --> PON
    PON <--> DB
    PON <-- "MQTT local<br/>(127.0.0.1:1883)" --> MQ
    MQ <-- "MQTT + TLS<br/>(porta 8883)" --> E1
    MQ <-- "MQTT + TLS" --> E2
    MQ <-- "MQTT + TLS" --> E3
    E1 -. "hora" .-> NTP
    E2 -. "hora" .-> NTP
```

**Leitura do desenho, em palavras simples:**

1. As pessoas usam o **painel web** pelo navegador (HTTPS). O painel conversa com o **backend**.
2. O **backend** confere quem é a pessoa e se ela pode fazer aquilo. Se pode, ele grava o pedido no **banco** e manda o comando para o **broker MQTT**.
3. O **Mosquitto** entrega o comando para o **ESP32 da sala certa**, e só para ele.
4. O **ESP32** executa (pulso no relé, sinal infravermelho), responde "feito" e informa o novo estado.
5. O backend grava a resposta no banco e **empurra a novidade para o painel** na hora (WebSocket).
6. O **agendador** faz o mesmo caminho sozinho, 15 minutos antes de cada aula.

---

## 2. Quem faz o quê

A regra é: **o ESP32 executa, o servidor decide.**

| Responsabilidade | ESP32 (firmware novo) | Servidor Linux |
|---|:---:|:---:|
| Enviar o sinal infravermelho para o ar | ✅ | |
| Pulso de 1 s no relé da fechadura | ✅ | |
| Garantir que o relé desliga sozinho depois do pulso | ✅ | |
| Ler o microswitch e filtrar a "tremida" (debounce) | ✅ | |
| Ler o sensor de temperatura (se aprovado) | ✅ | |
| Informar estado, eventos e confirmar comandos | ✅ | |
| Recusar comando repetido ou vencido | ✅ | |
| Reconectar sozinho (Wi-Fi e MQTT) | ✅ | |
| Login, senhas, perfis e permissões | | ✅ |
| Cadastro de áreas, blocos, salas e dispositivos | | ✅ |
| Agenda, recorrência, conflitos, feriados | | ✅ |
| Decidir **quando** ligar o ar e liberar o acesso | | ✅ |
| Regras de alerta (porta aberta demais, sem liberação, offline) | | ✅ |
| Histórico, auditoria e relatórios | | ✅ |
| Painel web | | ✅ |
| Hora oficial (NTP) | | ✅ |

> **Por que o debounce fica no ESP32?** Porque ele trata um sinal elétrico que muda em milissegundos. Mandar cada "tremida" pela rede seria lento e encheria o servidor de mensagens inúteis. O ESP32 manda só a mudança **confirmada**. A **interpretação** (foi entrada autorizada? é alerta?) fica no servidor.

---

## 3. Componentes do servidor

| Componente | O que faz | Por que separado |
|---|---|---|
| **Nginx** | Recebe o HTTPS, entrega os arquivos do painel e repassa `/api` e `/ws` para o backend | Cuida de certificado, compressão e limites de requisição; o backend fica escondido atrás dele |
| **Backend (API)** | Login, permissões, cadastros, agenda, comandos manuais; avisa o painel em tempo real | É onde moram as **regras de negócio** |
| **Ponte MQTT** | Assina `puc/#`, grava estados e eventos, publica comandos, acompanha as confirmações | Isola o protocolo MQTT do resto do código |
| **Agendador** | A cada 30 s procura aulas que precisam de preparo ou encerramento | Precisa rodar sozinho, sem ninguém abrir a página |
| **Monitor** | Marca dispositivos offline, abre e fecha alertas, verifica comandos sem resposta | Regras de tempo ("há mais de 60 s") |
| **PostgreSQL** | Guarda tudo de forma permanente | Fonte única da verdade |
| **Mosquitto** | Broker MQTT: entrega as mensagens entre servidor e ESP32 | Padrão de mercado, leve, com TLS e ACL |
| **chrony** | Servidor de hora para os ESP32 da rede | Resolve o problema do relógio perdido sem internet |

**Um programa ou vários?** No piloto, **API, ponte, agendador e monitor podem ser módulos de um mesmo programa Python** (um "monólito modular"). É mais simples de instalar, depurar e explicar. O código já fica separado em módulos, para que no futuro cada um vire um serviço próprio, se a escala pedir.

> Atenção a um detalhe: se o backend rodar com **vários processos** (para atender mais gente), só **um** deles pode rodar o agendador e a ponte MQTT. Por isso a sugestão é: processo `puc-api` (pode ter vários) e processo `puc-worker` (só um), cada um como serviço `systemd`.

---

## 4. Tecnologias escolhidas e por quê

| Camada | Escolha | Por que | Alternativas consideradas |
|---|---|---|---|
| Sistema operacional | **Ubuntu Server 24.04 LTS** | Suporte de 5 anos, muita documentação em português, pacotes de Mosquitto, PostgreSQL e Nginx no repositório oficial | Debian 12 (igualmente bom, um pouco mais conservador) |
| Broker MQTT | **Eclipse Mosquitto 2.x** | Pedido da orientação; leve (roda até em Raspberry Pi); suporta TLS, usuário e senha, ACL, LWT e mensagens retidas | EMQX, HiveMQ (mais recursos, mas mais pesados e complexos para o piloto) |
| Backend | **Python 3.12 + FastAPI** | Fácil de ler para iniciantes; valida os dados de entrada sozinho (Pydantic); gera a documentação da API automaticamente (útil na apresentação); suporta WebSocket | **Node.js + Fastify** (a vantagem seria usar JavaScript no painel e no backend; também é uma boa escolha) |
| Cliente MQTT do backend | **aiomqtt** (sobre paho-mqtt) | Biblioteca oficial do Eclipse, a mesma família do Mosquitto | gmqtt |
| Banco de dados | **PostgreSQL 16** | Relacional (a hierarquia área → sala é relacional), tem **restrição de exclusão** que impede duas aulas na mesma sala no mesmo horário direto no banco, tipos de data com fuso, JSON quando precisar | SQLite (bom para protótipo, fraco para vários acessos simultâneos), MySQL, MongoDB (ver [Banco de dados](BANCO_DE_DADOS.md#1-por-que-postgresql)) |
| Acesso ao banco | **SQLAlchemy 2 + Alembic** | Evita SQL montado com texto (protege contra injeção) e versiona as mudanças de tabela | SQL puro com psycopg |
| Painel web | **HTML + CSS + JavaScript** (sem framework no início) | Mesmo estilo do projeto original, que a equipe já conhece; nada para compilar | Vue.js ou React se o painel crescer muito |
| Tempo real no painel | **WebSocket** (do próprio FastAPI) | O painel recebe a novidade na hora, sem perguntar a cada 2 s como hoje | Server-Sent Events |
| Servidor web | **Nginx** | HTTPS, arquivos estáticos e proxy reverso com pouca memória | Caddy (HTTPS automático, mas menos conhecido) |
| Hora | **chrony** como servidor NTP | Já vem no Ubuntu; mantém os ESP32 na hora certa mesmo sem internet | ntpd |
| Firmware | **Arduino (core esp32 3.x/4.x)**, o mesmo do original | Reaproveita o código de IR e relé que já funciona; a equipe já domina | ESP-IDF puro (mais controle, curva maior) |
| MQTT no ESP32 | **espMqttClient** | Publica com **QoS 1** e suporta TLS. A popular *PubSubClient* só **publica com QoS 0**, o que não serve para confirmar comandos | Cliente `esp-mqtt` do ESP-IDF (também suporta tudo, mas a interface é mais difícil para iniciantes) |
| JSON no ESP32 | **ArduinoJson 7** | Padrão no mundo Arduino, documentação excelente | Montar texto na mão (propenso a erro) |
| Infravermelho | **IRremoteESP8266**, a mesma do original | Já provada com o Elgin (COOLIX) | — |

> **Por que não deixar o navegador falar MQTT direto com o broker?** Seria possível (MQTT sobre WebSocket), mas aí cada navegador precisaria de usuário no broker, e as regras de permissão teriam que ser repetidas na ACL. Passando tudo pelo backend, **a permissão é conferida num lugar só** e tudo fica registrado na auditoria.

---

## 5. Estado desejado × estado reportado

O servidor guarda, para cada sala, **dois retratos**:

| Retrato | Quem escreve | Exemplo |
|---|---|---|
| **Estado desejado** | O servidor (pessoa ou agenda) | "O ar da sala 101 deve estar **ligado a 22 °C**" |
| **Estado reportado** | O ESP32 | "Último comando enviado ao ar: **ligado a 22 °C**, confirmado às 18:45:03" |

Quando os dois são diferentes por muito tempo, o monitor gera um alerta. Quando o ESP32 **reconecta** (por exemplo, depois de faltar energia na sala), o servidor compara os dois e, se o ar deveria estar ligado, manda **um comando novo** para ligar.

Mas atenção à diferença entre os dois tipos de comando:

| Tipo | Exemplo | Pode repetir? | Na reconexão |
|---|---|---|---|
| **Comando de estado** | "Ar: ligado, 22 °C, frio, ventilação automática" | Sim. Mandar duas vezes dá o mesmo resultado (o ar recebe o estado completo, como já faz o `IRac` hoje) | O servidor reenvia o estado desejado, com um **comando novo** |
| **Comando de ação** | "Dê um pulso na fechadura" | **Não**. Duas vezes = a porta destrava duas vezes | **Nunca** é reenviado. Se ninguém pedir de novo, não acontece |

Essa separação é o que impede que uma porta destrave sozinha às 3 da manhã porque um comando das 18:45 ficou preso na rede.

---

## 6. Um comando do começo ao fim

Exemplo: a segurança libera a porta da sala 101 pelo painel.

```mermaid
sequenceDiagram
    actor S as Segurança
    participant P as Painel (navegador)
    participant A as Backend
    participant D as PostgreSQL
    participant M as Mosquitto
    participant E as ESP32 da sala 101
    S->>P: Toca em "Liberar acesso" e confirma
    P->>A: POST /api/salas/101/acesso/liberar
    A->>A: Confere sessão e permissão (escopo: Área 3)
    A->>D: Grava comando (id, quem, quando, expira em 10 s) e auditoria
    A->>M: Publica em .../acesso/comando (QoS 1)
    M->>E: Entrega o comando
    E->>E: Id novo? Ainda não venceu? Pulso já ativo?
    E->>E: Pulso de 1 s no relé (D33)
    E->>M: .../dispositivo/ack {id, resultado: executado}
    E->>M: .../acesso/status {pulso: true}
    M->>A: Entrega ack e status
    A->>D: Comando = executado, estado atualizado
    A-->>P: WebSocket: "Acesso liberado por Fulano"
    Note over E: 1 s depois, o relé desliga sozinho
    E->>M: .../acesso/status {pulso: false}
    Note over A: Sem ack em 10 s: comando = sem resposta + alerta
```

---

## 7. Firmware proposto para o ESP32

O firmware novo é um **projeto separado** (pasta `firmware/` deste repositório, numa fase futura). O `.ino` original **não é modificado**: ele continua no repositório original para quem quiser demonstrar a versão antiga.

### 7.1 O que sai e o que fica

| Parte do `.ino` original | No firmware novo |
|---|---|
| `WebServer`, constante `PAGINA`, rotas HTTP | **Sai** |
| Login, usuários, `hashSenha()` | **Sai** |
| Agenda, `verificarAgenda()`, `cadastrarAula()` | **Sai** (o servidor decide). Volta só como **cópia de contingência**, se a decisão D7 for aprovada |
| Histórico em RAM | **Sai** (vai para o banco) |
| Rede própria `Controle-Sala` | **Sai** no uso normal. Pode voltar como **modo de manutenção** |
| `enviarAr()`, `mudarTemperatura()`, lista `MARCAS[]` | **Fica** |
| `escreverRele()`, `abrirPorta()`, fim do pulso no `loop()` | **Fica** |
| Leitura do sensor com debounce | **Fica** (microswitch no GPIO 27) |
| Comandos seriais (`abrir`, `ligar`, `info`...) | **Fica**, para testes na bancada |
| — | **Entra**: cliente MQTT com TLS, LWT, confirmação de comandos, fila de eventos, NTP |

Tirar a página e o servidor web libera boa parte da memória de programa, que hoje está em cerca de 90 %. Mesmo assim, TLS ocupa espaço: se faltar, usar o esquema de partição `min_spiffs` (mantém espaço para atualização sem cabo) em vez de `huge_app` (que não tem espaço para OTA).

### 7.2 Módulos do firmware novo

```mermaid
flowchart LR
    subgraph FW["Firmware novo do ESP32"]
        CFG["Config na NVS<br/>id, Wi-Fi, MQTT, CA"]
        NET["Wi-Fi + NTP<br/>reconexão automática"]
        MQC["Cliente MQTT + TLS<br/>LWT, assinaturas"]
        CMD["Tratador de comandos<br/>id repetido? vencido?"]
        IR["Ar (IRac)<br/>GPIO 4"]
        RL["Fechadura<br/>pulso GPIO 33"]
        SW["Microswitch<br/>GPIO 27 + debounce"]
        TS["Sensor de temperatura<br/>(opcional, D2)"]
        FILA["Fila de eventos<br/>guarda se offline"]
        SER["Comandos seriais"]
    end
    CFG --> NET --> MQC
    MQC --> CMD
    CMD --> IR
    CMD --> RL
    SW --> FILA --> MQC
    TS --> MQC
    IR --> MQC
    RL --> MQC
    SER --> IR
    SER --> RL
```

### 7.3 Configuração fora do código

No original, a senha do Wi-Fi e as senhas de acesso ficam **escritas no código**, que é público. Isso é aceitável para uma apresentação, mas não para uso real. No firmware novo:

- o **identificador**, a **senha do Wi-Fi**, a **senha MQTT** e o **certificado da CA** ficam na **NVS** do ESP32;
- são gravados uma vez, pelo cabo USB, com um comando serial de provisionamento (ex.: `config mqtt_senha ...`) ou por uma ferramenta de provisionamento;
- o repositório só tem **valores de exemplo**.

### 7.4 Sensor de temperatura (opcional, decisão D2)

A orientação pede "temperatura atual" no painel. **Hoje não existe essa medição**: o sistema só sabe a temperatura que **mandou** para o ar. Para mostrar a temperatura real seria preciso uma **peça nova** (por exemplo, um sensor digital DS18B20 ou AHT20, ambos baratos). Como o projeto prefere não adicionar peças sem aprovação, a proposta deixa isso **opcional**:

- **sem sensor**: o painel mostra a temperatura **configurada** e, no campo "temperatura atual", o texto "sem sensor";
- **com sensor**: o ESP32 publica a leitura a cada 60 s, o banco guarda o histórico e o painel pode alertar "ar ligado há 30 min e a sala não esfriou" (o que também ajudaria a confirmar que o ar obedeceu, item ainda não testado no original).

---

## 8. Implantação (onde cada coisa roda)

```mermaid
flowchart TB
    subgraph REDE_ADM["Rede administrativa / internet da universidade"]
        NAV["Navegadores<br/>professores, segurança, admin"]
    end
    subgraph VM["Servidor Linux"]
        direction TB
        N["nginx :443"]
        U["puc-api :8000 (local)"]
        W["puc-worker<br/>(agendador, ponte, monitor)"]
        P[("postgresql :5432 (local)")]
        Q["mosquitto<br/>:1883 local / :8883 TLS"]
        C["chrony :123/udp"]
        B["backup diário<br/>(systemd timer)"]
    end
    subgraph REDE_IOT["Rede Wi-Fi de dispositivos (VLAN separada)"]
        ESPS["ESP32 das salas"]
    end
    NAV -- "443/tcp" --> N
    N --> U
    U --> P
    W --> P
    W --> Q
    U --> W
    ESPS -- "8883/tcp" --> Q
    ESPS -- "123/udp" --> C
    B --> P
```

| Porta | Serviço | Quem acessa |
|---|---|---|
| 443/tcp | Nginx (HTTPS) | Navegadores |
| 8883/tcp | Mosquitto com TLS | Só a rede dos ESP32 |
| 123/udp | chrony (NTP) | Só a rede dos ESP32 |
| 22/tcp | SSH | Só a rede administrativa, com chave |
| 1883/tcp | Mosquitto sem TLS | **Só o próprio servidor** (127.0.0.1) |
| 5432/tcp | PostgreSQL | **Só o próprio servidor** |
| 8000/tcp | Backend | **Só o próprio servidor** (o Nginx repassa) |

> **Como o `puc-api` avisa o `puc-worker`?** Os dois são processos separados. O caminho mais simples é o próprio MQTT: o `puc-api` grava o comando no banco e publica num tópico interno (`puc/sistema/interno/comandos`, permitido só para o usuário `backend`), ou publica direto no tópico do dispositivo. O `puc-worker` acompanha as confirmações. Os detalhes ficam para a fase de implementação.

Passo a passo da instalação em [Servidor Linux](SERVIDOR_LINUX.md).

---

## 9. Por que não...

| Ideia | Por que não foi a escolha |
|---|---|
| ...manter tudo no ESP32 e só adicionar MQTT? | Não atende a exigência do professor: as regras continuariam no ESP32, e cada sala teria seus próprios usuários e agenda, sem visão central |
| ...usar HTTP em vez de MQTT entre servidor e ESP32? | O servidor teria que "chamar" cada ESP32 (que muda de IP e fica atrás de firewall), e não teria LWT para saber quem caiu. MQTT foi feito exatamente para isso |
| ...usar uma plataforma pronta (Home Assistant, ThingsBoard, Node-RED)? | Resolveria parte do problema rápido, mas esconde a lógica que o projeto acadêmico precisa mostrar (RBAC, agenda, auditoria) e é difícil de adaptar à hierarquia da universidade. Node-RED pode ser útil como **ferramenta de teste** na bancada |
| ...usar a nuvem (AWS IoT, Azure IoT)? | A orientação pede **servidor Linux** próprio; e a nuvem cria custo e dependência de internet para abrir uma porta |
| ...microserviços com Docker e Kubernetes? | Complexidade demais para a equipe e para o tamanho do piloto. O desenho em módulos permite separar depois, se precisar |

---

[← Anterior: Requisitos não funcionais](REQUISITOS_NAO_FUNCIONAIS.md) · [Próximo: Servidor Linux →](SERVIDOR_LINUX.md)
