# Contexto do projeto

[← Voltar para o início](README.md)

Este documento resume **o que já existe** no projeto original, para que toda a proposta parta de fatos e não de suposições. A fonte é o repositório **[Controle-ESP-Lab/Controle-ESP](https://github.com/Controle-ESP-Lab/Controle-ESP)** (branch `main`), usado **somente para leitura**.

---

## 1. O projeto original em 30 segundos

- **O que é:** projeto acadêmico (apresentação em maquete, **não** é uma instalação real) que automatiza **uma** sala de aula com **um ESP32**.
- **O que faz:**
  - abre uma **fechadura 12 V** por um **módulo relé** (pulso de 1 s);
  - liga e desliga um **ar-condicionado Elgin** por **LED infravermelho**, com subir e descer a temperatura;
  - serve uma **página web com login** (um administrador, chamado "segurança", e até 20 usuários cadastrados);
  - tem uma **agenda de aulas** que liga o ar e libera a porta **15 minutos antes** de cada aula e desliga o ar no fim;
  - já tem o código para um **sensor magnético de porta** (ainda não montado).
- **Onde roda:** tudo dentro do ESP32, num único arquivo (`controle_sala/controle_sala.ino`, cerca de 1.200 linhas), com a página HTML embutida no código.
- **Rede:** o ESP32 cria a própria rede Wi-Fi (`Controle-Sala`) e a página fica em `http://192.168.4.1`. Funciona sem internet.

---

## 2. Hardware que foi montado e funciona

| Peça | Detalhe |
|---|---|
| ESP32 | DevKit V1, 30 pinos |
| Módulo relé | 1 canal, Songle SRD-05VDC, **ativo em LOW**, alimentado no **3V3** |
| Fechadura | AGL AL-100, **12 V**, eletromecânica (acionada por pulso) |
| Fonte | 12 V |
| LED infravermelho | Emissor transparente 940 nm, com resistor de 100 Ω |
| Diodo | 1N4007 em paralelo com a fechadura |
| Ar-condicionado | Elgin Eco Inverter piso-teto 36.000 BTU (PVFI36C2DA). Protocolo IR que funciona: **COOLIX** |
| Sensor de porta | MC-38 (reed switch). **Previsto, não montado** |

### Ligações

| ESP32 | Para |
|---|---|
| **D4** (GPIO 4) | Resistor 100 Ω → LED IR (+). LED (−) → GND |
| **D33** (GPIO 33) | IN do módulo relé |
| **3V3** | VCC do módulo relé |
| **GND** | GND do relé e do LED |
| **D27** (GPIO 27) | Sensor de porta (reservado, com `INPUT_PULLUP`) |

### Lições da bancada que a proposta mantém

Estas decisões custaram tempo para descobrir. A arquitetura nova **não deve desfazer nenhuma delas**:

| Lição | Consequência para a proposta |
|---|---|
| Relé ativo em LOW alimentado em 5 V nunca desligava. Solução: VCC no 3V3, ligar = `OUTPUT` + `LOW`, desligar = `pinMode(INPUT)` | O firmware novo reaproveita a mesma função de acionamento |
| Fechadura no contato **NO** do relé (no NC ela dispara direto) | Mantido |
| A fechadura é acionada por **pulso de 1 s**; mais tempo esquenta a bobina | "Liberar o acesso" nunca pode significar "manter o relé ligado" (ver [Agendamento](SISTEMA_DE_AGENDAMENTO.md#6-o-que-liberar-o-acesso-significa-na-prática)) |
| O LED IR direto no GPIO só alcança **10 a 20 cm** do visor do ar | Cada sala precisa do ESP32 (ou do LED) perto do visor do ar. Isso pesa na instalação de cada sala nova |
| COOLIX (índice 0 da lista de protocolos) liga e desliga o Elgin | O protocolo vira um **campo do cadastro do dispositivo** no banco |
| Flash do ESP32 em cerca de 90 % | O firmware novo **tira a página web** do ESP32, o que libera bastante espaço para MQTT e TLS |
| Sem internet, o ESP32 perde a hora ao reiniciar | No servidor novo, a hora vem de um **servidor NTP local** (o próprio Linux), sem depender de internet |

---

## 3. Arquitetura atual

```mermaid
flowchart LR
    subgraph Celular["Celular (navegador)"]
        PG["Página HTML + JS<br/>atualiza a cada 2 s"]
    end
    subgraph ESP["ESP32: faz TUDO"]
        WS["Servidor web<br/>porta 80"]
        AUT["Login<br/>HTTP Basic + SHA-256"]
        AG["Agenda + relógio"]
        IRM["Ar-condicionado<br/>IRremoteESP8266"]
        REL["Fechadura<br/>pulso no relé"]
        SEN["Sensor de porta"]
        NVS[("Memória NVS")]
    end
    PG <-->|"Wi-Fi próprio, HTTP"| WS
    WS --> AUT
    WS --> IRM
    WS --> REL
    WS --> AG
    AG --> IRM
    AG --> REL
    SEN --> WS
    AUT <--> NVS
    AG <--> NVS
    IRM -->|"GPIO 4"| LED["LED IR"] -.-> AR["Ar Elgin"]
    REL -->|"GPIO 33"| MR["Módulo relé"] --> FE["Fechadura 12 V"]
```

**Ponto central:** não existe servidor externo, banco de dados nem aplicativo. Isso foi ótimo para a apresentação (barato, sem depender da rede da universidade), mas é exatamente o que o professor pediu para mudar: **o processamento não pode ficar todo concentrado no ESP32**.

---

## 4. O que foi testado e o que não foi

| Funcionalidade | Situação no original |
|---|---|
| Pulso do relé abre a fechadura (página e cabo USB) | ✅ Testado na bancada |
| Página no celular com o login do segurança | ✅ Testado |
| COOLIX liga e desliga o Elgin (LED a 10–20 cm) | ✅ Testado |
| Botões de temperatura enviam o comando | ✅ Comando saiu (registrado no histórico) |
| Mudança de temperatura **confirmada no visor do ar** | ⚠️ **Não confirmado** |
| Cadastro de usuários e validações (pelo cabo USB) | ✅ Testado |
| Automação de início da aula (ligou o ar e abriu a porta sozinho) | ✅ Testado |
| Automação de fim da aula (desligou o ar) | ✅ Testado |
| Relógio acertado pelo celular | ✅ Testado |
| Login de um usuário comum pelo celular | ⚠️ Não testado no navegador |
| Sensor magnético de porta | ❌ Não montado |
| Modo Wi-Fi da escola + NTP | ❌ Nunca configurado |

Essa tabela importa porque **a proposta nova depende de alguns itens ainda não testados**: a confirmação da temperatura no visor e o sensor de porta. Os dois aparecem como tarefas de validação no [roadmap](ROADMAP_DE_IMPLEMENTACAO.md).

---

## 5. Regras de negócio que continuam valendo

O original tem 48 regras (RN01 a RN48). Estas são **levadas para a arquitetura nova**, agora executadas no servidor:

| Regra original | Como fica na proposta |
|---|---|
| RN16: pulso de 1 s, a porta trava sozinha | Mantida, executada no ESP32 (é física, não regra de negócio) |
| RN18: porta começa travada quando o ESP32 liga | Mantida, no ESP32 |
| RN20/RN21: modo frio, ventilação automática, 17–30 °C, passo de 1 °C | Mantida. Os limites passam a ser **por dispositivo** no banco |
| RN24: o status do ar é o último comando enviado | Mantida, com uma melhoria: o painel mostra o último comando **confirmado** pelo ESP32 |
| RN33 a RN38: entrada autorizada até 15 s depois do pulso, alerta de porta aberta sem liberação ou por mais de 1 min, debounce de 0,1 s | Mantidas, com o microswitch no lugar do MC-38 |
| RN40: 15 min antes da aula, liga o ar e libera a porta | Mantida e ampliada (temperatura por aula, registro no histórico) |
| RN41: no fim, desliga o ar, a não ser que outra aula comece em até 15 min | Mantida, e agora também **encerra a liberação do acesso** |
| RN42: durante a aula o sensor não gera alerta | Mantida |
| RN47: se o ESP32 perder o minuto exato, a automação não acontece | **Melhorada**: o servidor executa a automação atrasada, desde que a aula ainda não tenha acabado |

---

## 6. Diferenças entre a orientação e o projeto real

Ao comparar a orientação recebida com o repositório original, apareceram algumas diferenças. Elas **não impedem** a proposta, mas precisam ficar registradas para ninguém implementar algo com base numa premissa errada.

| Orientação diz | Projeto real tem | Como a proposta trata |
|---|---|---|
| "Controle de acesso por meio de uma **catraca**" | Uma **fechadura eletromecânica 12 V** (AGL AL-100) | A proposta é escrita para a fechadura. Onde a diferença importa (emergência, "acesso liberado"), há uma nota sobre catraca. Ver a decisão **D3** no [README](README.md#decisões-que-precisam-de-aprovação) |
| "Controle e gerenciamento da **temperatura do ambiente**" | O ESP32 **envia** a temperatura desejada para o ar. **Não existe sensor** que meça a temperatura da sala | O painel mostra a **temperatura configurada** sempre. A **temperatura atual** só aparece se for aprovado um sensor (decisão **D2**) |
| Sensor de porta com **microswitch** | O código previa um **reed switch MC-38** no GPIO 27 | O microswitch **substitui** o MC-38, no mesmo GPIO 27 e com a mesma lógica elétrica (fechada = LOW) |
| Projeto da **Área 3** | O repositório original não cita área, bloco nem sala | A sala do projeto original vira a **sala piloto da Área 3** |

---

## 7. O que é reaproveitado e para onde vai

```mermaid
flowchart LR
    subgraph ORIGINAL["Projeto original (ESP32)"]
        O1["Página web + login"]
        O2["Usuários + hash"]
        O3["Agenda + relógio"]
        O4["Histórico (10 eventos, RAM)"]
        O5["Envio IR (IRac, COOLIX)"]
        O6["Pulso do relé"]
        O7["Leitura do sensor + debounce"]
        O8["Regras de alerta da porta"]
    end
    subgraph SERVIDOR["Servidor Linux"]
        S1["Painel web + RBAC"]
        S2["Usuários no PostgreSQL"]
        S3["Agendador + NTP local"]
        S4["Histórico completo no banco"]
        S5["Regras de alerta"]
    end
    subgraph FIRMWARE["Firmware novo (ESP32)"]
        F1["Envio IR (mesmo código)"]
        F2["Pulso do relé (mesmo código)"]
        F3["Leitura do microswitch + debounce"]
        F4["Cliente MQTT + TLS"]
    end
    O1 --> S1
    O2 --> S2
    O3 --> S3
    O4 --> S4
    O8 --> S5
    O5 --> F1
    O6 --> F2
    O7 --> F3
```

| Hoje no ESP32 | Na proposta |
|---|---|
| Página HTML (`PAGINA`) | Sai do ESP32. Vira o **painel web** no servidor, com o mesmo estilo de cartões |
| Login HTTP Basic, admin fixo no código | Sai do ESP32. Vira **login no servidor**, com perfis e senhas em Argon2id |
| Usuários na NVS (máx. 20) | Sai do ESP32. Vão para o **PostgreSQL**, sem limite prático |
| Agenda na NVS (máx. 30 aulas, por dia da semana) | Sai do ESP32. Vira o **sistema de agendamento**, com datas, recorrência e conflitos |
| Histórico de 10 eventos na RAM | Sai do ESP32. Vira **histórico permanente** no banco |
| `enviarAr()` com `IRac` | **Fica no ESP32**, quase igual |
| `escreverRele()` e `abrirPorta()` | **Ficam no ESP32**, iguais |
| `verificarSensorPorta()` (debounce) | O **debounce fica** no ESP32; as **regras de alerta** vão para o servidor |
| Comandos pelo cabo USB | **Ficam** no ESP32, para teste e manutenção |

---

[Próximo: Requisitos funcionais →](REQUISITOS_FUNCIONAIS.md)
