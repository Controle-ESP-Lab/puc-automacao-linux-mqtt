# Comunicação MQTT

[← Voltar para o início](README.md)

Como o servidor e os ESP32 conversam: **tópicos**, **mensagens**, **QoS**, **LWT**, **confirmação de comandos** e como evitar **comandos repetidos ou antigos**.

---

## 1. MQTT em um minuto

Pense num **correio com caixas postais**:

- cada caixa tem um **endereço** (o **tópico**);
- quem quer receber cartas de uma caixa **assina** (*subscribe*) aquela caixa;
- quem quer mandar uma carta **publica** (*publish*) no endereço;
- o **carteiro** (o **broker**, aqui o Mosquitto) entrega a carta para todos os assinantes.

Ninguém fala direto com ninguém: todos falam com o broker. Por isso o servidor **não precisa saber o IP** de cada ESP32, e o ESP32 não precisa aceitar conexões de fora (o que seria arriscado).

```mermaid
flowchart LR
    B["Backend<br/>(assina puc/#)"] -- "publica comando em<br/>.../sala101/esp-3c71bf/acesso/comando" --> M(("Mosquitto"))
    M -- "entrega" --> E["ESP32 da sala 101<br/>(assina os próprios .../comando)"]
    E -- "publica estado em<br/>.../sala101/esp-3c71bf/porta/status" --> M
    M -- "entrega" --> B
```

---

## 2. Estrutura dos tópicos

```
puc/{campus}/{area}/{bloco}/{sala}/{dispositivo}/{recurso}/{tipo}
```

| Nível | Exemplo | Regra |
|---|---|---|
| `puc` | `puc` | Raiz fixa (a universidade) |
| `{campus}` | `campus1` | Identificador curto do campus ou unidade |
| `{area}` | `area3` | `area1`, `area2`, `area3`, `area5`... |
| `{bloco}` | `blocoa` | Identificador do bloco |
| `{sala}` | `sala101` | Identificador da sala |
| `{dispositivo}` | `esp-3c71bf` | Identificador **único** do ESP32 (é também o usuário dele no broker) |
| `{recurso}` | `ar`, `acesso`, `porta`, `dispositivo` | O que está sendo controlado ou informado |
| `{tipo}` | `comando`, `status`, `evento`, `ack` | O tipo da mensagem |

**Regras de nome:** só letras minúsculas, números e hífen (`[a-z0-9-]`), sem acento, sem espaço, sem `/`, `+` ou `#`. Os nomes "bonitos" (com acento, como "Sala 101 – Laboratório") ficam no **banco**; o tópico usa o identificador curto, que **não muda** depois que o dispositivo é instalado.

**Por que existe o nível `{dispositivo}`?** A orientação sugeria terminar na sala. Mas uma sala grande pode ter **dois aparelhos de ar** (o LED IR só alcança 10–20 cm do visor, então seriam dois ESP32), ou um ESP32 para o ar e outro para a porta. Com o nível de dispositivo, isso funciona sem conflito, e o identificador do dispositivo serve para a **ACL** (cada ESP32 só mexe no próprio ramo).

### 2.1 Da sugestão da orientação para a proposta

| Sugestão da orientação | Proposta | Por que mudou |
|---|---|---|
| `puc/area3/bloco1/sala101/temperatura` | `puc/campus1/area3/bloco1/sala101/esp-3c71bf/temperatura` | Nível de campus (hierarquia pedida) e de dispositivo |
| `.../ar/comando` | `.../ar/comando` | Igual |
| `.../ar/status` | `.../ar/status` | Igual |
| `.../porta/comando` | `.../acesso/comando` | A **porta** (física) não recebe comando: quem recebe é a **fechadura**. Separar os nomes evita confundir "porta aberta" com "acesso liberado" |
| `.../porta/status` | `.../porta/status` + `.../porta/evento` | O status diz como a porta **está**; o evento registra cada **mudança**, para o histórico |
| `.../acesso/status` | `.../acesso/status` | Igual |
| `.../dispositivo/status` | `.../dispositivo/status` (LWT) + `.../dispositivo/info` + `.../dispositivo/ack` + `.../dispositivo/config` | Online/offline, dados técnicos, confirmação de comandos e configuração |

### 2.2 Assinaturas úteis com curingas

| Quem | Assina | Recebe |
|---|---|---|
| Backend | `puc/#` | Tudo |
| Ferramenta de diagnóstico da Área 3 | `puc/+/area3/#` | Tudo da Área 3 |
| Painel de portas de um bloco | `puc/+/area3/blocoa/+/+/porta/status` | Estado das portas do bloco A |
| Todos os online/offline | `puc/+/+/+/+/+/dispositivo/status` | Conexão de todos os ESP32 |

`+` = um nível qualquer. `#` = todos os níveis daqui para baixo.

---

## 3. Tabela de tópicos

Os tópicos abaixo são **relativos** ao ramo do dispositivo: `puc/{campus}/{area}/{bloco}/{sala}/{dispositivo}/`.

| Tópico | Direção | QoS | Retida? | Quando | Conteúdo |
|---|---|:---:|:---:|---|---|
| `ar/comando` | Servidor → ESP32 | 1 | **Não** | Quando alguém ou a agenda muda o ar | Estado completo desejado do ar |
| `ar/status` | ESP32 → Servidor | 1 | Sim | Depois de cada comando e ao conectar | Último estado enviado ao ar |
| `acesso/comando` | Servidor → ESP32 | 1 | **Não** | Quando alguém ou a agenda libera o acesso | Pedido de pulso na fechadura |
| `acesso/status` | ESP32 → Servidor | 1 | Sim | Início e fim do pulso, e ao conectar | Se o relé está ativo |
| `porta/status` | ESP32 → Servidor | 1 | Sim | A cada mudança e ao conectar | `aberta`, `fechada` ou `sem_sensor` |
| `porta/evento` | ESP32 → Servidor | 1 | Não | A cada mudança confirmada pelo debounce | Mudança com horário (para o histórico) |
| `temperatura` | ESP32 → Servidor | 0 | Sim | A cada 60 s (só com sensor, decisão D2) | Temperatura medida |
| `alerta` | ESP32 → Servidor | 1 | Não | Problema detectado no próprio ESP32 | Ex.: sensor oscilando |
| `dispositivo/status` | ESP32 → Servidor (e o broker, pelo LWT) | 1 | Sim | Ao conectar; o broker publica `offline` se ele sumir | Online ou offline |
| `dispositivo/info` | ESP32 → Servidor | 0 | Sim | Ao conectar e a cada 60 s (serve de "batimento") | Firmware, IP, sinal, memória, tempo ligado |
| `dispositivo/ack` | ESP32 → Servidor | 1 | Não | Para **cada** comando recebido | Resultado do comando |
| `dispositivo/config` | Servidor → ESP32 | 1 | Sim | Quando o administrador muda a configuração | Tempos, protocolo do ar, limites |

E um tópico do sistema, fora da árvore das salas:

| Tópico | Direção | QoS | Retida? | Conteúdo |
|---|---|:---:|:---:|---|
| `puc/sistema/backend/status` | Backend → todos (LWT do backend) | 1 | Sim | Se o backend está no ar. O ESP32 usa isso para entrar no modo de contingência |

> **Por que comandos nunca são retidos?** Uma mensagem retida fica guardada no broker e é entregue para quem assinar **depois**. Se um pulso de fechadura fosse retido, **todo ESP32 que reconectasse destravaria a porta de novo**. Por isso só **estados** são retidos, nunca **ações**.

---

## 4. Mensagens (formato JSON)

Todas as mensagens são **JSON** pequeno (menos de 1 KB). Horários em **segundos desde 1970 (UTC)**, o formato que o ESP32 usa internamente. Toda mensagem do ESP32 leva `boot` (código sorteado a cada vez que ele liga) e `seq` (contador que só cresce), para o servidor descartar mensagens fora de ordem.

### 4.1 Comando do ar (`ar/comando`)

```json
{
  "id": "6f1d2c9e-6b0a-4d4f-9f5e-2a1c7d3b8e10",
  "tipo": "ar.definir",
  "origem": "agenda",
  "emitido_em": 1803504300,
  "expira_em": 1803504360,
  "params": { "ligado": true, "temperatura": 22, "modo": "frio", "ventilacao": "auto" }
}
```

O comando leva o **estado completo** (como o `IRac` já faz no original). Mandar duas vezes dá o mesmo resultado.

### 4.2 Comando de acesso (`acesso/comando`)

```json
{
  "id": "0b6c7c1e-2f8d-4a51-a7a4-0e5d1f9b3c22",
  "tipo": "acesso.pulso",
  "origem": "usuario",
  "emitido_em": 1803504305,
  "expira_em": 1803504315
}
```

O servidor **não escolhe** a duração do pulso: ela é fixa no ESP32 (1 s, como no original). Assim, nem um servidor invadido consegue manter a fechadura energizada.

> **E o "bloquear acesso"?** Com a fechadura atual (acionada por pulso), não há nada físico para "bloquear": ela já trava sozinha depois de 1 s. "Bloquear" é um estado **do servidor**, que encerra a janela em que a porta pode ser liberada. Ver [Agendamento](SISTEMA_DE_AGENDAMENTO.md#6-o-que-liberar-o-acesso-significa-na-prática).

### 4.3 Confirmação (`dispositivo/ack`)

```json
{
  "id": "0b6c7c1e-2f8d-4a51-a7a4-0e5d1f9b3c22",
  "resultado": "executado",
  "detalhe": "",
  "em": 1803504306,
  "repetido": false,
  "boot": "a91f",
  "seq": 118
}
```

| `resultado` | Significado |
|---|---|
| `executado` | Comando cumprido |
| `recusado` | Não executou. `detalhe` diz o motivo: `pulso_ativo`, `parametro_invalido`, `relogio_nao_ajustado`, `tipo_desconhecido` |
| `expirado` | Chegou depois de `expira_em`: **não** executou |

Se o mesmo `id` chegar de novo, o ESP32 **não executa outra vez**: só repete a resposta anterior com `"repetido": true` (ver seção 8).

### 4.4 Estados

`ar/status`:

```json
{ "ligado": true, "temperatura": 22, "modo": "frio", "ventilacao": "auto",
  "protocolo": "COOLIX", "cmd_id": "6f1d2c9e-...", "em": 1803504301, "boot": "a91f", "seq": 117 }
```

`acesso/status`:

```json
{ "pulso_ativo": false, "ultimo_pulso_em": 1803504306, "cmd_id": "0b6c7c1e-...", "boot": "a91f", "seq": 119 }
```

`porta/status` e `porta/evento`:

```json
{ "estado": "aberta", "em": 1803504309, "ms_desde_ultimo_pulso": 3150, "atrasado": false, "boot": "a91f", "seq": 120 }
```

`ms_desde_ultimo_pulso` ajuda o servidor a decidir se foi **entrada autorizada** (até 15 s depois do pulso) mesmo que o relógio do ESP32 esteja alguns segundos diferente. `atrasado: true` indica um evento que ficou guardado enquanto o ESP32 estava sem conexão.

`dispositivo/status` (publicado pelo ESP32 ao conectar) e o LWT (publicado pelo broker se ele sumir):

```json
{ "online": true, "boot": "a91f", "fw": "1.0.0" }
```

```json
{ "online": false }
```

`dispositivo/info`:

```json
{ "fw": "1.0.0", "ip": "10.50.0.23", "rssi": -61, "uptime_s": 3600, "heap_livre": 182340,
  "reset": "power_on", "sensores": { "porta": true, "temperatura": false }, "boot": "a91f", "seq": 121 }
```

### 4.5 Configuração (`dispositivo/config`)

```json
{
  "versao": 7,
  "debounce_ms": 100,
  "protocolo_ar": "COOLIX",
  "temp_min": 17,
  "temp_max": 30,
  "intervalo_info_s": 60
}
```

O tempo do pulso **não** está aqui de propósito: ele é fixo no firmware.

---

## 5. QoS e mensagens retidas

| QoS | Garantia | Onde usamos | Por quê |
|:---:|---|---|---|
| 0 | No máximo uma vez (pode perder) | `temperatura`, `dispositivo/info` | São periódicas: se uma se perder, a próxima chega em 60 s |
| 1 | Pelo menos uma vez (pode **duplicar**) | Comandos, confirmações, estados, eventos | Não pode perder. A duplicação é tratada pelo `id` (seção 8) |
| 2 | Exatamente uma vez | Não usamos | Mais lento (4 mensagens por envio), nem toda biblioteca do ESP32 suporta, e o `id` já resolve as duplicatas |

> Por que não confiar só no QoS 2? Porque ele garante "exatamente uma vez" **entre o ESP32 e o broker**, não de ponta a ponta. Se o backend reiniciar e reenviar, o QoS 2 não ajuda. O `id` do comando funciona em qualquer caso.

---

## 6. Conexão, LWT e online/offline

### 6.1 Como o ESP32 se conecta

| Parâmetro | Valor | Por quê |
|---|---|---|
| Versão do protocolo | MQTT 3.1.1 | Suportada pela biblioteca do ESP32 (espMqttClient) e pelo Mosquitto |
| Client ID | Igual ao identificador (`esp-3c71bf`) | Único: se um segundo aparelho usar o mesmo ID, o broker derruba o primeiro (e o monitor percebe) |
| Usuário / senha | Identificador / senha própria (na NVS) | Autenticação individual |
| `clean_session` | **true** | O broker **não guarda** comandos para o ESP32 enquanto ele está offline. É a primeira proteção contra comandos antigos |
| Keepalive | 30 s | O broker percebe a queda em até 45 s (1,5 × keepalive) |
| LWT | Tópico `.../dispositivo/status`, conteúdo `{"online":false}`, QoS 1, **retida** | Se o ESP32 sumir sem avisar, o broker publica isso sozinho |

### 6.2 Sequência de conexão

```mermaid
sequenceDiagram
    participant E as ESP32
    participant M as Mosquitto
    participant B as Backend
    E->>M: CONNECT (id, usuário, senha, TLS, LWT = offline)
    M-->>E: CONNACK (aceito)
    E->>M: SUBSCRIBE .../ar/comando, .../acesso/comando, .../dispositivo/config, puc/sistema/backend/status
    M-->>E: config retida + status do backend
    E->>M: .../dispositivo/status {online: true} (retida)
    E->>M: .../dispositivo/info, .../ar/status, .../acesso/status, .../porta/status
    E->>M: Eventos guardados enquanto estava offline (atrasado: true)
    M->>B: Entrega tudo
    B->>B: Marca online, compara estado desejado x reportado
    B->>M: Se o ar deveria estar ligado: NOVO comando ar.definir
    Note over E,M: ... minutos depois, falta energia na sala ...
    M->>M: 45 s sem sinal do ESP32
    M->>B: LWT: .../dispositivo/status {online: false}
    B->>B: Marca offline, porta = desconhecida, abre alerta
```

### 6.3 Online, offline e "suspeito"

O LWT sozinho pode demorar ou falhar (por exemplo, se o broker reiniciar). Por isso o monitor do servidor usa **três sinais**:

| Sinal | Regra |
|---|---|
| LWT | `{"online": false}` → **offline** na hora |
| Batimento | Sem `dispositivo/info` há mais de 150 s → **offline** |
| Reinício | `boot` diferente do anterior → registra "ESP32 reiniciou" (pode indicar queda de energia ou travamento) |

Enquanto o dispositivo está offline, o painel mostra a porta como **"desconhecida"**, nunca como "fechada".

---

## 7. Confirmação de comandos

```mermaid
stateDiagram-v2
    [*] --> pendente: backend grava no banco
    pendente --> enviado: publicado no broker
    enviado --> executado: ack executado
    enviado --> recusado: ack recusado
    enviado --> expirado: ack expirado
    enviado --> sem_resposta: 10 s sem ack
    sem_resposta --> executado: ack chega atrasado
    executado --> [*]
    recusado --> [*]
    expirado --> [*]
    sem_resposta --> [*]
```

- **Todo** comando tem um `id` único (UUID), gerado pelo backend e gravado no banco **antes** de ser publicado.
- O painel mostra o resultado: ✅ executado, ⛔ recusado (com o motivo), ⏱️ sem resposta.
- **Sem resposta** gera alerta para a segurança e **não** é reenviado automaticamente no caso da fechadura. No caso do ar, o servidor pode mandar um **comando novo** (com outro `id`) quando o ESP32 voltar, se a sala ainda deveria estar com o ar ligado.

---

## 8. Comandos antigos e duplicados

São **quatro camadas** de proteção. Cada uma cobre um buraco da anterior:

| # | Proteção | Onde | Protege contra |
|---|---|---|---|
| 1 | Comandos **nunca retidos** | Backend | ESP32 que reconecta e recebe um comando guardado no broker |
| 2 | `clean_session = true` | ESP32 | Broker guardando comandos na fila enquanto o ESP32 está offline |
| 3 | `expira_em` (10 s para a fechadura, 60 s para o ar) | ESP32 confere | Comando atrasado na rede, ou reenviado pelo QoS 1 muito depois |
| 4 | Memória dos últimos 32 `id` | ESP32 | Duplicata do QoS 1 (o mesmo comando chegando duas vezes) |

E uma regra de projeto que vale mais que todas: **ações (pulso na fechadura) nunca são reenviadas automaticamente.** Se o comando ficou sem resposta, quem decide se tenta de novo é uma pessoa ou o agendador, gerando um **comando novo**.

> **E se o ESP32 estiver sem hora?** A camada 3 depende do relógio. Como o servidor de hora (NTP) roda na **mesma máquina** do broker, se o ESP32 alcança o broker, ele também alcança o relógio. Mesmo assim, se a hora não estiver ajustada, o ESP32 **recusa pulsos da fechadura** (`relogio_nao_ajustado`) e gera alerta; comandos do ar (que são estados, inofensivos se repetidos) continuam aceitos. Nesse caso raro, a porta abre pela chave mecânica.

### Esboço do tratamento no ESP32 (ilustrativo)

```cpp
// Ilustrativo: mostra a ordem das verificações, não é o firmware final.
void aoReceberComando(JsonDocument& msg) {
  const char* id = msg["id"] | "";
  if (strlen(id) == 0) return;                                  // sem id: ignora

  if (jaRecebido(id)) { reenviarAck(id); return; }              // camada 4: duplicata

  const char* tipo = msg["tipo"] | "";
  bool ehFechadura = strcmp(tipo, "acesso.pulso") == 0;

  if (!relogioOk()) {
    if (ehFechadura) { responder(id, "recusado", "relogio_nao_ajustado"); return; }
  } else if (time(nullptr) > (time_t)(msg["expira_em"] | 0)) {
    responder(id, "expirado", "");                              // camada 3: vencido
    return;
  }

  if (ehFechadura) {
    if (portaDestravada) { responder(id, "recusado", "pulso_ativo"); return; }
    abrirPorta("servidor");                                     // mesmo pulso de 1 s do original
    responder(id, "executado", "");
  } else if (strcmp(tipo, "ar.definir") == 0) {
    if (!aplicarEstadoAr(msg["params"])) { responder(id, "recusado", "parametro_invalido"); return; }
    responder(id, "executado", "");
  } else {
    responder(id, "recusado", "tipo_desconhecido");
  }
}
```

`responder()` publica o `ack` e guarda o `id` e o resultado na memória circular, para a camada 4.

---

## 9. Reconexão automática

```mermaid
flowchart TD
    A(["Conexão caiu"]) --> B{"Wi-Fi<br/>conectado?"}
    B -- Não --> C["Reconecta o Wi-Fi<br/>(automático do ESP32)"]
    C --> B
    B -- Sim --> D["Espera: 1, 2, 4, 8, 16, 32, 60 s...<br/>+ 0 a 1 s sorteado"]
    D --> E["Tenta conectar no broker (TLS)"]
    E --> F{"Conectou?"}
    F -- Não --> D
    F -- Sim --> G["Assina os tópicos,<br/>publica online e estado completo,<br/>envia eventos guardados"]
    G --> H(["Normal"])
```

- A **espera crescente** evita que o ESP32 fique martelando o broker.
- O **tempo sorteado** evita que, quando a energia volta num bloco inteiro, **centenas de ESP32 tentem ao mesmo tempo** no mesmo segundo.
- Enquanto está desconectado, o ESP32 **continua funcionando localmente**: o relé segue desligando sozinho depois do pulso e as mudanças da porta vão para uma **fila de até 50 eventos** na memória, enviada ao reconectar.
- O backend também reconecta sozinho ao broker e usa uma **sessão persistente** (`clean_session = false`, client ID fixo), para receber os eventos que chegaram enquanto ele reiniciava. Para isso, o limite `max_queued_messages` do broker deve ser maior que o número de eventos esperados nesse intervalo (o guia do [Servidor](SERVIDOR_LINUX.md) usa 100 como ponto de partida; para centenas de salas, aumentar para 1000).

---

## 10. Segurança da comunicação

| Item | Como |
|---|---|
| **Autenticação dos dispositivos** | Usuário e senha **exclusivos por ESP32**, gravados na NVS (nunca no código). Evolução possível: certificado de cliente por dispositivo (mTLS) |
| **Identificação única** | Identificador definido no provisionamento (sugestão: `esp-` + os 6 últimos dígitos do MAC). O banco garante que não há dois iguais |
| **ACL** | Cada ESP32 só **lê** os próprios `comando` e `config`, e só **escreve** os próprios `status`, `evento`, `ack` e `info`. Ver o arquivo completo em [Servidor Linux](SERVIDOR_LINUX.md#73-acl-quem-pode-ler-e-escrever-onde) |
| **TLS** | Porta 8883, TLS 1.2 ou superior. O ESP32 tem o certificado da CA gravado e **recusa** um broker com certificado diferente |
| **Porta sem TLS** | 1883 só em `127.0.0.1` (o backend, na mesma máquina) |
| **Conferência do caminho** | O backend confere se o tópico recebido bate com a sala cadastrada para aquele dispositivo |
| **Revogação** | Apagar o usuário do dispositivo no broker: ele não conecta mais (ESP32 roubado ou trocado) |
| **Navegadores** | **Não** acessam o broker. Falam só com o backend, que confere as permissões |

---

## 11. Bibliotecas

| Lado | Biblioteca | Observação |
|---|---|---|
| ESP32 | **espMqttClient** (com `espMqttClientSecure`) | Publica com QoS 0, 1 e 2; suporta TLS |
| ESP32 | ArduinoJson 7 | Montar e ler JSON |
| ESP32 | IRremoteESP8266 2.9.0 | A mesma do original |
| ESP32 (não usar) | PubSubClient | Só **publica com QoS 0**: não serve para confirmações nem eventos |
| Backend | aiomqtt (sobre paho-mqtt) | Assíncrono, combina com o FastAPI |

---

## 12. Como testar a comunicação (na fase de implementação)

| Teste | Como | Esperado |
|---|---|---|
| Duplicata | Publicar o **mesmo** comando de pulso duas vezes | Um pulso só; dois `ack`, o segundo com `repetido: true` |
| Comando vencido | Publicar um pulso com `expira_em` no passado | `ack` = `expirado`, **sem** pulso |
| Comando durante queda | Desligar o Wi-Fi do ESP32, publicar um pulso, religar 30 s depois | **Nenhum** pulso; o comando fica `sem_resposta` no servidor |
| LWT | Tirar o ESP32 da tomada | Painel mostra offline em até 45 s |
| ACL | Com as credenciais de um ESP32, publicar no ramo de outro | Mensagem não chega ao backend |
| TLS | Conectar com um certificado de outra CA | Conexão recusada |
| Reconexão em massa | Reiniciar o broker com vários ESP32 conectados | Todos voltam, em momentos diferentes |
| Estado retido | Reiniciar o backend | Ele recebe o último estado de todas as salas imediatamente |

---

[← Anterior: Servidor Linux](SERVIDOR_LINUX.md) · [Próximo: Sensor de porta →](SENSOR_DE_PORTA.md)
