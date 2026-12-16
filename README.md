# PUC Automação: Linux + MQTT

Proposta de evolução do projeto **[Controle da Sala com ESP32](https://github.com/Controle-ESP-Lab/Controle-ESP)** para uma **plataforma centralizada, distribuída e escalável** de automação de salas da PUC Goiás.

> **Situação deste repositório: só planejamento e documentação.**
> Nada aqui está instalado nem em uso. O projeto original continua **exatamente como está**, funcionando, no repositório dele. Este repositório só **consulta** o original; ele não altera nenhum arquivo de lá.

---

## Em uma frase

Hoje **um ESP32 faz tudo sozinho** (página, login, agenda, porta e ar). A proposta é passar o "cérebro" para um **servidor Linux** e deixar cada ESP32 só com o trabalho físico: ler sensores, acionar o relé e mandar o sinal infravermelho para o ar-condicionado. Os dois conversam por **MQTT**.

```mermaid
flowchart LR
    subgraph HOJE["Hoje: tudo no ESP32"]
        C1["Celular"] -- "Wi-Fi próprio<br/>HTTP" --> E1["ESP32<br/>página + login + agenda<br/>+ porta + ar"]
    end
    subgraph PROPOSTA["Proposta: servidor central"]
        C2["Celular ou PC"] -- "HTTPS" --> S["Servidor Linux<br/>regras, agenda, usuários,<br/>banco de dados, painel"]
        S <-- "MQTT com TLS" --> E2["ESP32 Sala A"]
        S <-- "MQTT com TLS" --> E3["ESP32 Sala B"]
        S <-- "MQTT com TLS" --> E4["ESP32 Sala ..."]
    end
    HOJE ~~~ PROPOSTA
```

---

## O que a proposta cobre

- **Servidor Linux** com **Eclipse Mosquitto** (broker MQTT), **backend** com as regras de negócio, **PostgreSQL** e **painel web**.
- **Muitas salas ao mesmo tempo**, organizadas em **Universidade → Campus → Área → Bloco → Sala → Dispositivo**.
- **Painéis separados para as Áreas 1, 2, 3 e 5** (a Área 3 é o piloto, onde está a sala do projeto original).
- **Login e permissões (RBAC)** para **professores**, **segurança** e **administração**.
- **Agendamento de aulas**: 15 minutos antes, o sistema liga o ar na temperatura escolhida e libera o acesso; no fim, desliga e bloqueia.
- **Sensor de porta com microswitch** (porta fechada = botão pressionado), com histórico e alertas.
- **Segurança, auditoria, backup** e comportamento seguro quando algo cai (energia, rede, servidor).

---

## Documentos (leia nesta ordem)

| # | Documento | Do que trata |
|---|---|---|
| 1 | [Contexto do projeto](CONTEXTO_DO_PROJETO.md) | O que já existe e funciona, o que foi testado, e o que muda |
| 2 | [Requisitos funcionais](REQUISITOS_FUNCIONAIS.md) | O que o sistema novo deve fazer |
| 3 | [Requisitos não funcionais](REQUISITOS_NAO_FUNCIONAIS.md) | Como ele deve ser: seguro, rápido, disponível, escalável |
| 4 | [Arquitetura do sistema](ARQUITETURA_DO_SISTEMA.md) | As peças, quem faz o quê e as tecnologias escolhidas (com justificativa) |
| 5 | [Servidor Linux](SERVIDOR_LINUX.md) | Instalação passo a passo: Linux, Mosquitto, TLS, PostgreSQL, Nginx |
| 6 | [Comunicação MQTT](COMUNICACAO_MQTT.md) | Tópicos, mensagens, QoS, LWT, ACL, confirmação de comandos |
| 7 | [Sensor de porta](SENSOR_DE_PORTA.md) | Microswitch: ligação, debounce, estados e alertas |
| 8 | [Gerenciamento de áreas](GERENCIAMENTO_DE_AREAS.md) | Hierarquia, painéis por área e como incluir salas novas |
| 9 | [Sistema de agendamento](SISTEMA_DE_AGENDAMENTO.md) | Cadastro de aulas, recorrência, conflitos e automação |
| 10 | [Autenticação e permissões](AUTENTICACAO_E_PERMISSOES.md) | Perfis, permissões, senhas, sessões e auditoria |
| 11 | [Banco de dados](BANCO_DE_DADOS.md) | Modelo de dados, tabelas e SQL de referência |
| 12 | [Segurança e disponibilidade](SEGURANCA_E_DISPONIBILIDADE.md) | Ameaças, falhas, backup, saída de emergência |
| 13 | [Diagramas](DIAGRAMAS.md) | Todos os diagramas principais num lugar só |
| 14 | [Roadmap de implementação](ROADMAP_DE_IMPLEMENTACAO.md) | Fases, entregas, critérios de aceite e riscos |

Os diagramas estão em **Mermaid**: o GitHub desenha eles sozinho ao abrir o arquivo.

---

## Princípios da proposta

1. **O original não é tocado.** Ele continua sendo a versão que funciona e que foi apresentada. Tudo o que é novo nasce aqui.
2. **O ESP32 executa, o servidor decide.** Regras de negócio, agenda, usuários e histórico ficam no servidor. O ESP32 obedece, confirma e informa.
3. **Segurança física vem antes de tudo.** A porta nunca pode impedir alguém de **sair**. A fechadura nunca fica energizada sem necessidade.
4. **Falhar de forma segura.** Se o servidor, a rede ou a energia caírem, nada perigoso acontece e nenhum comando velho é executado depois.
5. **Reaproveitar o que já foi provado na bancada:** COOLIX para o ar Elgin, pulso de 1 s no relé ativo em LOW, `INPUT_PULLUP` no GPIO 27, regra dos 15 minutos.
6. **Crescer sem reescrever.** Área, bloco, sala ou dispositivo novo é **cadastro**, não mudança de código.

---

## Decisões que precisam de aprovação

Estas perguntas não têm resposta nos documentos do projeto original. A proposta sugere um caminho para cada uma, mas **nada deve ser implementado antes de a equipe e o professor decidirem**.

| # | Pergunta | Sugestão da proposta | Onde está detalhado |
|---|---|---|---|
| D1 | O professor também pode liberar a porta da sala dele? | Sim, mas **só durante a janela da própria aula** | [Autenticação](AUTENTICACAO_E_PERMISSOES.md#4-matriz-de-permissões) |
| D2 | Vamos medir a **temperatura atual** da sala? Exige uma **peça nova** (sensor de temperatura) | Opcional. Sem o sensor, o painel mostra "sem sensor" | [Arquitetura](ARQUITETURA_DO_SISTEMA.md#7-firmware-proposto-para-o-esp32) |
| D3 | O equipamento é **fechadura** (como no projeto real) ou **catraca**? | Planejar para a fechadura atual (pulso). Catraca exige outro estudo | [Agendamento](SISTEMA_DE_AGENDAMENTO.md#6-o-que-liberar-o-acesso-significa-na-prática) |
| D4 | Onde roda o servidor Linux? | VM fornecida pela TI da universidade; para a apresentação, um notebook ou PC do laboratório | [Servidor Linux](SERVIDOR_LINUX.md#1-onde-o-servidor-pode-rodar) |
| D5 | Em qual rede os ESP32 ficam? | Rede Wi-Fi exclusiva para dispositivos (VLAN), combinada com a TI | [Segurança](SEGURANCA_E_DISPONIBILIDADE.md#4-rede) |
| D6 | Quais são os nomes oficiais de campus, blocos e salas? | Usar nomes provisórios (`campus1`, `blocoa`, `sala101`) até a confirmação | [Áreas](GERENCIAMENTO_DE_AREAS.md#3-identificadores) |
| D7 | O ESP32 deve guardar uma cópia da agenda para funcionar sem o servidor? | Sim, como **modo de contingência** (fase opcional) | [Disponibilidade](SEGURANCA_E_DISPONIBILIDADE.md#7-modo-de-contingência-no-esp32) |
| D8 | Linguagem do backend | **Python + FastAPI** (alternativa: Node.js) | [Arquitetura](ARQUITETURA_DO_SISTEMA.md#4-tecnologias-escolhidas-e-por-quê) |

---

## Glossário rápido

| Termo | Explicação simples |
|---|---|
| **MQTT** | Um jeito leve de dispositivos trocarem mensagens. Funciona como um **correio com caixas postais** (tópicos): quem quer receber "assina" uma caixa e quem quer mandar "publica" nela |
| **Broker** | O **carteiro** do MQTT: recebe as mensagens e entrega para quem assinou. Aqui é o **Eclipse Mosquitto** |
| **Tópico** | O "endereço" da caixa postal. Ex.: `puc/campus1/area3/blocoa/sala101/esp-3c71bf/ar/status` |
| **QoS** | O nível de garantia de entrega: 0 = "manda e esquece", 1 = "entrega pelo menos uma vez", 2 = "exatamente uma vez" |
| **LWT** | *Last Will*: um "testamento" que o broker publica sozinho se o ESP32 sumir sem avisar. É assim que o painel sabe que ele ficou **offline** |
| **ACL** | Lista de quem pode ler ou escrever em cada tópico. Um ESP32 só mexe nos tópicos **da própria sala** |
| **TLS** | A criptografia (o "S" do HTTPS). Impede que alguém na rede leia ou falsifique as mensagens |
| **Backend** | O programa no servidor que guarda as regras: quem pode o quê, quando ligar o ar, quando gerar alerta |
| **RBAC** | Controle de acesso por **perfil**: o que você pode fazer depende do seu papel (professor, segurança, administrador) |
| **Debounce** | Filtro que ignora a "tremida" de um botão ou chave quando ele muda de posição |

---

## Estrutura deste repositório

Nesta etapa só existem documentos. Quando a implementação for aprovada, a sugestão é criar as pastas `firmware/`, `servidor/` e `infra/` (ver o [roadmap](ROADMAP_DE_IMPLEMENTACAO.md#3-estrutura-futura-do-repositório)).

```
puc-automacao-linux-mqtt/
├── README.md                        este arquivo
├── CONTEXTO_DO_PROJETO.md
├── REQUISITOS_FUNCIONAIS.md
├── REQUISITOS_NAO_FUNCIONAIS.md
├── ARQUITETURA_DO_SISTEMA.md
├── SERVIDOR_LINUX.md
├── COMUNICACAO_MQTT.md
├── SENSOR_DE_PORTA.md
├── GERENCIAMENTO_DE_AREAS.md
├── SISTEMA_DE_AGENDAMENTO.md
├── AUTENTICACAO_E_PERMISSOES.md
├── BANCO_DE_DADOS.md
├── SEGURANCA_E_DISPONIBILIDADE.md
├── DIAGRAMAS.md
└── ROADMAP_DE_IMPLEMENTACAO.md
```
