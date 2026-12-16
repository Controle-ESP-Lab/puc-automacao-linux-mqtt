# Roadmap de implementação

[← Voltar para o início](README.md)

Ordem sugerida para transformar esta proposta em sistema, **uma fase de cada vez**, cada uma com entrega e critério de aceite. Nenhuma fase começa sem a aprovação da anterior.

> **Regra de todas as fases:** o repositório original **não é alterado**. Para testar o firmware novo, use **um segundo ESP32** ou, se usar o mesmo, grave o `.ino` original de volta antes de qualquer apresentação da versão antiga.

---

## 1. Visão geral

```mermaid
flowchart LR
    F0["Fase 0<br/>Decisões"] --> F1["Fase 1<br/>Servidor +<br/>Mosquitto"]
    F1 --> F2["Fase 2<br/>Firmware<br/>MQTT"]
    F1 --> F3["Fase 3<br/>Backend +<br/>banco"]
    F2 --> F4["Fase 4<br/>Painel +<br/>RBAC"]
    F3 --> F4
    F4 --> F5["Fase 5<br/>Agendamento"]
    F5 --> F6["Fase 6<br/>Sensor de<br/>porta"]
    F6 --> F7["Fase 7<br/>Piloto<br/>Área 3"]
    F7 --> F8["Fase 8<br/>Áreas 1, 2, 5"]
    F7 -.-> F9["Opcional<br/>contingência,<br/>sensor de temp.,<br/>OTA, SSO"]
```

```mermaid
gantt
    title Estimativa (semanas de trabalho, ajustar ao calendário da equipe)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section Base
    Fase 0 - Decisões              :f0, 2027-02-01, 7d
    Fase 1 - Servidor e Mosquitto  :f1, after f0, 14d
    section Construção
    Fase 2 - Firmware MQTT         :f2, after f1, 21d
    Fase 3 - Backend e banco       :f3, after f1, 21d
    Fase 4 - Painel e RBAC         :f4, after f3, 21d
    Fase 5 - Agendamento           :f5, after f4, 14d
    Fase 6 - Sensor de porta       :f6, after f5, 7d
    section Implantação
    Fase 7 - Piloto Área 3         :f7, after f6, 21d
    Fase 8 - Áreas 1, 2 e 5        :f8, after f7, 28d
```

As datas do gráfico são **só um exemplo** para mostrar a duração relativa de cada fase. As fases 2 e 3 podem andar **ao mesmo tempo**, com pessoas diferentes.

---

## 2. Fases

### Fase 0: Decisões e aprovação

| Item | Detalhe |
|---|---|
| Objetivo | Responder às decisões D1 a D8 do [README](README.md#decisões-que-precisam-de-aprovação) e aprovar a proposta |
| Entregas | Ata com as decisões; nomes oficiais de campus, áreas, blocos e salas do piloto; contato da TI |
| Critério de aceite | Professor orientador aprovou a arquitetura e as decisões estão registradas neste repositório |

### Fase 1: Servidor Linux e Mosquitto

| Item | Detalhe |
|---|---|
| Objetivo | Servidor de desenvolvimento funcionando com broker seguro |
| Entregas | Ubuntu instalado conforme o [guia](SERVIDOR_LINUX.md) até o passo 8; CA e certificados; `puc.conf` e `acl` no repositório (sem senhas) |
| Critério de aceite | Todos os testes do [passo 8](SERVIDOR_LINUX.md#8-testar-o-broker) passam; reiniciar o servidor e tudo volta sozinho |
| Depende de | Fase 0 (onde o servidor vai rodar) |

### Fase 2: Firmware MQTT

| Item | Detalhe |
|---|---|
| Objetivo | ESP32 obedecendo ao servidor, sem página web |
| Entregas | Pasta `firmware/` com o firmware novo: Wi-Fi + NTP, MQTT com TLS, LWT, comandos `ar.definir` e `acesso.pulso` com `ack`, memória de `id`, `expira_em`, estado retido, comandos seriais e de provisionamento |
| Reaproveita do original | `enviarAr()`, `escreverRele()`, `abrirPorta()`, lista `MARCAS[]`, comandos seriais |
| Critério de aceite | Todos os testes de [MQTT](COMUNICACAO_MQTT.md#12-como-testar-a-comunicação-na-fase-de-implementação) usando `mosquitto_pub`/`mosquitto_sub` no lugar do backend; o ar Elgin liga, desliga **e muda a temperatura confirmada no visor** (item que ficou pendente no original) |
| Depende de | Fase 1 |

### Fase 3: Backend e banco de dados

| Item | Detalhe |
|---|---|
| Objetivo | Regras de negócio no servidor |
| Entregas | Pasta `servidor/`: modelo do banco com migrações (Alembic), API de estrutura, dispositivos e usuários; ponte MQTT gravando estados e eventos; envio de comandos com acompanhamento do `ack`; monitor de online/offline; auditoria |
| Critério de aceite | Comando pela API chega ao ESP32 e o resultado volta ao banco; ESP32 desligado vira offline em até 90 s; testes automáticos das regras de permissão e de conflito |
| Depende de | Fase 1 |

### Fase 4: Painel web e RBAC

| Item | Detalhe |
|---|---|
| Objetivo | As pessoas usando o sistema pelo navegador |
| Entregas | Login com sessão; cadastro e aprovação de usuários; perfis e escopos; painel por área com os cartões de sala; tempo real por WebSocket; histórico e alertas; Nginx com HTTPS |
| Critério de aceite | Professor, segurança e administrador veem só o que podem (testado também chamando a API direto); liberar a porta pelo painel em até 2 s |
| Depende de | Fases 2 e 3 |

### Fase 5: Agendamento

| Item | Detalhe |
|---|---|
| Objetivo | Automação das aulas no servidor |
| Entregas | Cadastro de disciplinas, séries e ocorrências; conflito barrado pelo banco; dias sem aula; agendador no `puc-worker`; intervenções manuais (manter ligada, encerrar agora) |
| Critério de aceite | Aula de teste: ar liga e porta destrava 15 min antes, desliga e bloqueia no fim; aula em conflito é recusada; servidor desligado no horário do preparo e religado antes do fim da aula → automação executada com atraso registrado |
| Depende de | Fase 4 |

### Fase 6: Sensor de porta (microswitch)

| Item | Detalhe |
|---|---|
| Objetivo | Estado físico da porta, histórico e alertas |
| Entregas | Microswitch no D27 (C + NO); debounce no firmware; regras RP-01 a RP-10 no servidor; estado físico separado do acesso no painel |
| Critério de aceite | Todos os testes do [plano do sensor](SENSOR_DE_PORTA.md#9-plano-de-teste-quando-for-implementado) |
| Depende de | Fase 5 (as regras de alerta usam a janela de aula) |

### Fase 7: Piloto na Área 3

| Item | Detalhe |
|---|---|
| Objetivo | Uma sala real (ou a maquete) funcionando com o sistema completo por algumas semanas |
| Entregas | Servidor definitivo (VM da TI, se aprovado); rede de dispositivos; backup testado; treinamento da segurança; guia de uso |
| Critério de aceite | [Checklist de uso real](SEGURANCA_E_DISPONIBILIDADE.md#12-checklist-antes-de-qualquer-uso-real) completo; duas semanas sem falha grave |
| Depende de | Fase 6 e aprovação da universidade |

### Fase 8: Expansão para as Áreas 1, 2 e 5

| Item | Detalhe |
|---|---|
| Objetivo | Mostrar que o sistema cresce **só com cadastro** |
| Entregas | Levantamento dos aparelhos de ar e protocolos de cada sala; cadastro das áreas, blocos e salas; instalação seguindo o [checklist de sala nova](GERENCIAMENTO_DE_AREAS.md#5-como-incluir-uma-área-sala-ou-dispositivo) |
| Critério de aceite | Cada área com o próprio painel funcionando; **nenhuma mudança de código** para incluir as áreas |
| Depende de | Fase 7 |

### Opcionais (depois do piloto)

| Item | Benefício | Observação |
|---|---|---|
| Modo de contingência no ESP32 (D7) | Aulas continuam com o servidor fora | Ver [Disponibilidade](SEGURANCA_E_DISPONIBILIDADE.md#7-modo-de-contingência-no-esp32) |
| Sensor de temperatura (D2) | "Temperatura atual" no painel e confirmação de que o ar gelou | **Peça nova** |
| Atualização do firmware sem cabo (OTA) | Atualizar dezenas de ESP32 sem ir a cada sala | Exige partição com espaço para OTA |
| Login institucional (SSO) | Uma senha a menos para os professores | Depende da TI |
| Notificações por e-mail ou mensagem | Alertas críticos chegam mesmo com o painel fechado | — |
| Certificado por dispositivo (mTLS) | Autenticação mais forte dos ESP32 | — |

---

## 3. Estrutura futura do repositório

```
puc-automacao-linux-mqtt/
├── README.md
├── *.md                         documentação desta proposta
├── firmware/                    (Fase 2) firmware novo do ESP32
│   ├── controle_sala_mqtt/
│   │   └── controle_sala_mqtt.ino
│   └── README.md                como compilar e provisionar
├── servidor/                    (Fases 3 a 5) backend + painel
│   ├── app/                     código Python (API, worker, regras)
│   ├── migrations/              migrações do banco (Alembic)
│   ├── web/                     painel (HTML, CSS, JS)
│   ├── tests/                   testes automáticos
│   ├── requirements.txt
│   └── backend.env.exemplo      exemplo, SEM segredos
├── infra/                       (Fase 1) configurações do servidor
│   ├── mosquitto/puc.conf
│   ├── mosquitto/acl
│   ├── nginx/puc-automacao
│   └── systemd/*.service, *.timer
└── .gitignore                   impede subir .env, chaves e certificados
```

---

## 4. Riscos do projeto

| Risco | Chance | Impacto | O que fazer |
|---|:---:|:---:|---|
| TI da universidade não libera VM ou rede separada a tempo | Média | Alto | Fazer o piloto na **maquete** com um PC do laboratório e uma rede própria (como o original) |
| Firmware com TLS não cabe na memória | Baixa | Médio | Tirar a página web (já previsto) e usar a partição `min_spiffs` |
| Outros aparelhos de ar não respondem a nenhum protocolo | Média | Médio | Modo de código cru do original (`USAR_CODIGO_CRU`), que exige um receptor IR para copiar o sinal |
| Alcance curto do LED IR (10–20 cm) dificulta a instalação | Alta | Médio | Posicionar o ESP32 perto do visor; melhoria de hardware só com aprovação |
| Equipe pequena para backend + firmware + painel | Alta | Alto | Seguir as fases; cortar opcionais; reaproveitar o estilo da página original |
| Regras de segurança contra incêndio não atendidas | Baixa | **Muito alto** | Não instalar em sala real sem a validação da engenharia (checklist) |
| Dados pessoais sem política definida | Média | Médio | Guardar o mínimo; definir prazos com a universidade antes do piloto |

---

## 5. Definição de "pronto" para cada fase

Uma fase só está pronta quando:

1. o critério de aceite foi **demonstrado** (de preferência gravado em vídeo ou com prints);
2. o **guia passo a passo** da fase foi escrito para leigos, como os do projeto original;
3. nenhum **segredo** foi para o repositório;
4. a equipe e o professor **aprovaram** a fase;
5. o **repositório original continua intocado**.

---

[← Anterior: Diagramas](DIAGRAMAS.md) · [Voltar para o início](README.md)
