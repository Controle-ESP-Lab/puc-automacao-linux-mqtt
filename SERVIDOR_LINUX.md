# Servidor Linux

[← Voltar para o início](README.md)

Guia **passo a passo** para preparar o servidor: Ubuntu, hora (chrony), **Eclipse Mosquitto com TLS e ACL**, PostgreSQL, backend e Nginx.

> **Este guia é um plano.** Os comandos são os previstos para a fase de implementação e devem ser testados numa máquina de teste antes de qualquer uso real. Onde aparece `TROQUE`, use um valor próprio; onde aparece um endereço como `10.50.0.0/24`, use o da rede real, combinado com a TI.

---

## 1. Onde o servidor pode rodar

| Opção | Quando usar | Observação |
|---|---|---|
| **Máquina virtual da TI da universidade** | Uso real (piloto na Área 3 e expansão) | Melhor opção: energia com nobreak, backup e rede já administrados |
| **PC ou notebook do laboratório com Ubuntu** | Desenvolvimento e apresentação | Não precisa comprar nada |
| **VirtualBox no notebook de alguém** | Desenvolvimento | Usar a rede em modo **bridge**, para o ESP32 enxergar o servidor |
| Raspberry Pi 4 ou 5 | Demonstração portátil | É uma **peça nova**: só com aprovação da equipe |

**Tamanho sugerido para o piloto:** 2 vCPU, 4 GB de RAM, 40 GB de SSD. Isso sobra para centenas de dispositivos; o que cresce com o tempo é o histórico no banco.

---

## 2. Visão das etapas

```mermaid
flowchart TD
    A["1. Instalar Ubuntu Server 24.04 LTS"] --> B["2. Atualizar, criar usuário,<br/>SSH com chave, firewall, fuso"]
    B --> C["3. Servidor de hora (chrony)"]
    C --> D["4. Instalar o Mosquitto"]
    D --> E["5. Criar certificados TLS"]
    E --> F["6. Configurar Mosquitto:<br/>listeners, senhas, ACL"]
    F --> G["7. Testar com mosquitto_pub / mosquitto_sub"]
    G --> H["8. Instalar o PostgreSQL"]
    H --> I["9. Instalar o backend<br/>(serviços puc-api e puc-worker)"]
    I --> J["10. Nginx com HTTPS"]
    J --> K["11. Backup automático"]
    K --> L(["Servidor pronto"])
```

---

## 3. Preparar o Ubuntu

```bash
# Atualizar tudo
sudo apt update && sudo apt full-upgrade -y

# Fuso horário de Brasília (o mesmo do projeto original: UTC-3)
sudo timedatectl set-timezone America/Sao_Paulo

# Atualizações de segurança automáticas
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

**SSH só com chave** (no seu computador, gere a chave com `ssh-keygen` e copie com `ssh-copy-id usuario@servidor`). Depois, no servidor, edite `/etc/ssh/sshd_config.d/10-puc.conf`:

```
PasswordAuthentication no
PermitRootLogin no
```

```bash
sudo systemctl reload ssh
```

**Firewall** (troque as redes pelos endereços reais):

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 10.10.0.0/24 to any port 22 proto tcp    # SSH só da rede administrativa
sudo ufw allow 443/tcp                                       # painel (HTTPS)
sudo ufw allow 80/tcp                                        # só para redirecionar para HTTPS
sudo ufw allow from 10.50.0.0/24 to any port 8883 proto tcp  # MQTT com TLS, só da rede dos ESP32
sudo ufw allow from 10.50.0.0/24 to any port 123 proto udp   # hora (NTP), só da rede dos ESP32
sudo ufw enable
sudo ufw status verbose
```

> Cuidado: se você estiver conectado por SSH, libere a porta 22 **antes** de `ufw enable`, ou vai perder o acesso.

---

## 4. Servidor de hora (chrony)

No projeto original, o ESP32 perdia a hora ao reiniciar sem internet. Aqui, o **próprio servidor** passa a ser o relógio da rede dos ESP32.

```bash
sudo apt install -y chrony
```

Acrescente ao fim de `/etc/chrony/chrony.conf`:

```
# Deixa os ESP32 perguntarem a hora
allow 10.50.0.0/24
# Continua servindo a hora mesmo se o servidor ficar sem internet
local stratum 10
```

```bash
sudo systemctl restart chrony
chronyc tracking      # mostra se o servidor está sincronizado
```

No firmware, o ESP32 usa o endereço do servidor como NTP: `configTzTime("<-03>3", "10.50.0.1")`.

---

## 5. Instalar o Mosquitto

```bash
sudo apt install -y mosquitto mosquitto-clients
mosquitto -h | head -1          # mostra a versão (esperado: 2.x)
sudo systemctl enable mosquitto
```

O Ubuntu já cria o arquivo principal `/etc/mosquitto/mosquitto.conf`, que liga a persistência e lê tudo o que estiver em `/etc/mosquitto/conf.d/`. **Não mexa nele**: a configuração do projeto vai num arquivo próprio (passo 7).

---

## 6. Certificados TLS

O TLS precisa de um **certificado** no broker, e cada ESP32 precisa confiar em quem assinou esse certificado (a **CA**). Há dois caminhos:

| Caminho | Quando |
|---|---|
| **Certificado fornecido pela TI** da universidade | Uso real. Pergunte à TI qual CA usar |
| **CA própria do projeto** (abaixo) | Desenvolvimento, apresentação e piloto, se a TI não fornecer |

Criando uma CA própria (num diretório seguro, **nunca** dentro do repositório):

```bash
mkdir -p ~/ca-puc && cd ~/ca-puc
chmod 700 ~/ca-puc

# 1) A CA (guarde ca.key em lugar seguro: quem tem ela pode criar certificados falsos)
openssl req -x509 -new -nodes -newkey rsa:2048 -sha256 -days 3650 \
  -keyout ca.key -out ca.crt -subj "/CN=PUC Automacao CA"

# 2) Chave e pedido do broker
openssl req -new -nodes -newkey rsa:2048 \
  -keyout broker.key -out broker.csr -subj "/CN=mqtt.puc.local"

# 3) Certificado do broker, válido para o nome E para o IP que os ESP32 usam
printf "subjectAltName=DNS:mqtt.puc.local,IP:10.50.0.1\n" > broker.ext
openssl x509 -req -in broker.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out broker.crt -days 825 -sha256 -extfile broker.ext

# 4) Copiar para o Mosquitto
sudo install -d -o mosquitto -g mosquitto -m 750 /etc/mosquitto/certs
sudo install -o mosquitto -g mosquitto -m 640 ca.crt broker.crt /etc/mosquitto/certs/
sudo install -o mosquitto -g mosquitto -m 600 broker.key /etc/mosquitto/certs/
```

O ESP32 recebe **só o `ca.crt`** (que é público) e confere se o broker apresenta um certificado assinado por ela. Assim ninguém consegue se passar pelo servidor.

> O ESP32 confere o **nome** ou o **IP** do certificado. Se o firmware conectar por IP (`10.50.0.1`), o IP precisa estar no `subjectAltName`, como no passo 3.

---

## 7. Configurar o Mosquitto

### 7.1 Arquivo do projeto

Crie `/etc/mosquitto/conf.d/puc.conf`:

```
# --- Regras gerais ---
per_listener_settings false
allow_anonymous false
password_file /etc/mosquitto/passwd
acl_file /etc/mosquitto/acl

# --- Listener 1: só para o próprio servidor (backend), sem TLS ---
listener 1883 127.0.0.1

# --- Listener 2: para os ESP32, com TLS ---
listener 8883
cafile   /etc/mosquitto/certs/ca.crt
certfile /etc/mosquitto/certs/broker.crt
keyfile  /etc/mosquitto/certs/broker.key
tls_version tlsv1.2

# --- Limites (protegem o broker de mensagens gigantes) ---
max_packet_size 16384
max_inflight_messages 20
max_queued_messages 100

# --- Log ---
log_timestamp_format %Y-%m-%dT%H:%M:%S
connection_messages true
```

Explicação rápida:

| Linha | Para que serve |
|---|---|
| `allow_anonymous false` | Ninguém conecta sem usuário e senha |
| `listener 1883 127.0.0.1` | A porta sem criptografia só existe **dentro** do servidor |
| `listener 8883` + certificados | A porta dos ESP32, com TLS |
| `tls_version tlsv1.2` | Versão **mínima** de TLS aceita |
| `max_packet_size` | Recusa mensagens acima de 16 KB (as nossas têm menos de 1 KB) |

### 7.2 Usuários (senhas)

Cada **ESP32** tem um usuário com o **nome igual ao identificador dele** (ex.: `esp-3c71bf`). O backend tem o usuário `backend`.

```bash
# -c CRIA o arquivo (use só na primeira vez: ele apaga o que existia!)
sudo mosquitto_passwd -c /etc/mosquitto/passwd backend

# Os próximos, SEM o -c
sudo mosquitto_passwd /etc/mosquitto/passwd esp-3c71bf

sudo chown mosquitto:mosquitto /etc/mosquitto/passwd
sudo chmod 600 /etc/mosquitto/passwd
```

O comando pede a senha e guarda só o **hash** dela. Na fase de implementação, o painel de administração vai gerar a credencial do dispositivo e atualizar este arquivo (ou migrar para o plugin *dynamic security* do Mosquitto, que permite criar usuários sem reiniciar o broker).

### 7.3 ACL (quem pode ler e escrever onde)

Crie `/etc/mosquitto/acl`:

```
# ===== Regras para TODOS os dispositivos =====
# %u = usuário que conectou = identificador do ESP32.
# Estrutura: puc/<campus>/<area>/<bloco>/<sala>/<dispositivo>/...
# Cada ESP32 só publica e só lê dentro do próprio ramo.

pattern write puc/+/+/+/+/%u/dispositivo/status
pattern write puc/+/+/+/+/%u/dispositivo/info
pattern write puc/+/+/+/+/%u/dispositivo/ack
pattern write puc/+/+/+/+/%u/ar/status
pattern write puc/+/+/+/+/%u/acesso/status
pattern write puc/+/+/+/+/%u/porta/status
pattern write puc/+/+/+/+/%u/porta/evento
pattern write puc/+/+/+/+/%u/temperatura
pattern write puc/+/+/+/+/%u/alerta

pattern read  puc/+/+/+/+/%u/ar/comando
pattern read  puc/+/+/+/+/%u/acesso/comando
pattern read  puc/+/+/+/+/%u/dispositivo/config

# Todo dispositivo pode saber se o backend está no ar
pattern read  puc/sistema/backend/status

# ===== Backend: acesso a toda a árvore =====
user backend
topic readwrite puc/#
```

```bash
sudo chown mosquitto:mosquitto /etc/mosquitto/acl
sudo chmod 600 /etc/mosquitto/acl
sudo systemctl restart mosquitto
sudo systemctl status mosquitto --no-pager
sudo journalctl -u mosquitto -n 30 --no-pager      # erros de configuração aparecem aqui
```

> **Por que o ESP32 não pode escrever em `.../comando`?** Para que um ESP32 invadido não consiga mandar comandos nem para ele mesmo, nem para outra sala.
>
> **Um limite da ACL:** o `+` deixa um ESP32 publicar num caminho com campus, área, bloco ou sala diferentes, desde que o último nível seja **o identificador dele**. Por isso o backend **confere** se o caminho do tópico bate com a sala cadastrada para aquele dispositivo e descarta (com alerta) o que não bater.

---

## 8. Testar o broker

Abra **dois terminais** no servidor.

Terminal 1, o "backend" escutando tudo:

```bash
mosquitto_sub -h 127.0.0.1 -p 1883 -u backend -P 'SENHA_DO_BACKEND' -t 'puc/#' -v
```

Terminal 2, fingindo ser o ESP32 da sala 101, **pela porta com TLS**:

```bash
mosquitto_pub -h mqtt.puc.local -p 8883 --cafile ~/ca-puc/ca.crt \
  -u esp-3c71bf -P 'SENHA_DO_ESP' \
  -t 'puc/campus1/area3/blocoa/sala101/esp-3c71bf/porta/status' \
  -m '{"estado":"fechada"}' -q 1
```

| Teste | Resultado esperado |
|---|---|
| Publicar no próprio ramo (acima) | Aparece no terminal 1 |
| Publicar com o ESP32 no ramo de **outro** dispositivo (`.../esp-999999/porta/status`) | **Não** aparece no terminal 1 (a ACL bloqueia) |
| Publicar com senha errada | Erro de conexão: *not authorised* |
| Conectar na 8883 sem `--cafile` | Erro de TLS |
| Conectar na 1883 a partir de **outra máquina** | Conexão recusada |

> Os comandos acima mostram a senha na tela e no histórico do terminal. Use senhas de teste e limpe o histórico depois (`history -c`).

---

## 9. PostgreSQL

```bash
sudo apt install -y postgresql
sudo systemctl enable postgresql
sudo -u postgres psql
```

Dentro do `psql`:

```sql
-- Dono das tabelas (usado só para criar e alterar tabelas, nas migrações)
CREATE ROLE puc_owner LOGIN;
\password puc_owner

-- Usuário da aplicação (o backend usa este)
CREATE ROLE puc_app LOGIN;
\password puc_app

CREATE DATABASE puc_automacao OWNER puc_owner;
\c puc_automacao
CREATE EXTENSION IF NOT EXISTS btree_gist;   -- necessária para impedir aulas em conflito
\q
```

Por padrão, o PostgreSQL do Ubuntu só aceita conexões **locais**, que é o que queremos. O modelo das tabelas está em [Banco de dados](BANCO_DE_DADOS.md).

> **Por que dois usuários?** O `puc_app` não pode apagar nem alterar a tabela de auditoria. Se alguém invadir o backend, não consegue apagar o rastro.

---

## 10. Backend

### 10.1 Pastas e usuário do sistema

```bash
sudo adduser --system --group --home /opt/puc-automacao puc
sudo apt install -y python3-venv git
sudo -u puc git clone https://github.com/<organizacao>/puc-automacao-linux-mqtt.git /opt/puc-automacao/app
sudo -u puc python3 -m venv /opt/puc-automacao/venv
sudo -u puc /opt/puc-automacao/venv/bin/pip install -r /opt/puc-automacao/app/servidor/requirements.txt
```

| Caminho | Conteúdo |
|---|---|
| `/opt/puc-automacao/app/` | Código (cópia do repositório) |
| `/opt/puc-automacao/venv/` | Ambiente Python |
| `/etc/puc-automacao/backend.env` | **Segredos** (fora do repositório, `chmod 600`) |
| `/var/backups/puc-automacao/` | Backups |

### 10.2 Arquivo de segredos

Primeiro, crie a pasta (só o root escreve; o usuário `puc` só lê):

```bash
sudo install -d -m 750 -o root -g puc /etc/puc-automacao
openssl rand -hex 32     # gera um valor aleatório para SEGREDO_SESSAO
```

Depois crie `/etc/puc-automacao/backend.env`:

```
DATABASE_URL=postgresql+psycopg://puc_app:TROQUE@127.0.0.1:5432/puc_automacao
MQTT_HOST=127.0.0.1
MQTT_PORT=1883
MQTT_USUARIO=backend
MQTT_SENHA=TROQUE
FUSO_HORARIO=America/Sao_Paulo
SEGREDO_SESSAO=TROQUE_por_um_valor_aleatorio_de_64_caracteres
```

E proteja o arquivo:

```bash
sudo chown root:puc /etc/puc-automacao/backend.env
sudo chmod 640 /etc/puc-automacao/backend.env
```

### 10.3 Serviços systemd

`/etc/systemd/system/puc-api.service` (API e painel em tempo real):

```ini
[Unit]
Description=PUC Automacao - API
After=network-online.target postgresql.service mosquitto.service
Wants=network-online.target

[Service]
User=puc
Group=puc
WorkingDirectory=/opt/puc-automacao/app/servidor
EnvironmentFile=/etc/puc-automacao/backend.env
ExecStart=/opt/puc-automacao/venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8000 --proxy-headers
Restart=always
RestartSec=5
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

`/etc/systemd/system/puc-worker.service` (agendador, ponte MQTT e monitor; **sempre um só**):

```ini
[Unit]
Description=PUC Automacao - agendador, ponte MQTT e monitor
After=network-online.target postgresql.service mosquitto.service
Wants=network-online.target

[Service]
User=puc
Group=puc
WorkingDirectory=/opt/puc-automacao/app/servidor
EnvironmentFile=/etc/puc-automacao/backend.env
ExecStart=/opt/puc-automacao/venv/bin/python -m app.worker
Restart=always
RestartSec=5
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now puc-api puc-worker
sudo journalctl -u puc-worker -f      # acompanhar o log ao vivo
```

> `Restart=always` faz o serviço voltar sozinho se travar. `enable` faz ele subir sozinho quando o servidor liga (por exemplo, depois de uma queda de energia).

---

## 11. Nginx com HTTPS

```bash
sudo apt install -y nginx
```

`/etc/nginx/sites-available/puc-automacao`:

```nginx
limit_req_zone $binary_remote_addr zone=login:10m rate=10r/m;

server {
    listen 80;
    server_name painel.puc.local;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name painel.puc.local;

    ssl_certificate     /etc/ssl/puc/painel.crt;
    ssl_certificate_key /etc/ssl/puc/painel.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    # Cabeçalhos de segurança
    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;
    add_header Referrer-Policy "same-origin" always;
    add_header Content-Security-Policy "default-src 'self'; connect-src 'self'; img-src 'self' data:; frame-ancestors 'none'" always;

    root /opt/puc-automacao/app/servidor/web;
    index index.html;

    # Login com limite de tentativas por IP
    location = /api/auth/login {
        limit_req zone=login burst=5 nodelay;
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Tempo real (WebSocket)
    location /ws {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 3600s;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/puc-automacao /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```

O certificado do painel (`painel.crt`) pode vir da TI, do Let's Encrypt (se o servidor tiver um nome público) ou da CA própria do passo 6 (nesse caso, cada computador precisa confiar na CA, o que só serve para teste).

---

## 12. Backup automático

`/usr/local/bin/puc-backup.sh`:

```bash
#!/bin/bash
set -euo pipefail
DESTINO=/var/backups/puc-automacao
DATA=$(date +%Y-%m-%d_%H%M)
install -d -m 700 "$DESTINO"

# Banco de dados (formato compactado do pg_dump)
runuser -u postgres -- pg_dump -Fc puc_automacao > "$DESTINO/banco_$DATA.dump"

# Configurações (CONTÉM SEGREDOS: o diretório é só do root)
tar -czf "$DESTINO/config_$DATA.tar.gz" \
  /etc/mosquitto /etc/puc-automacao /etc/nginx/sites-available /etc/chrony

# Apaga backups com mais de 30 dias
find "$DESTINO" -type f -mtime +30 -delete
```

`/etc/systemd/system/puc-backup.service`:

```ini
[Unit]
Description=Backup do PUC Automacao

[Service]
Type=oneshot
ExecStart=/usr/local/bin/puc-backup.sh
```

`/etc/systemd/system/puc-backup.timer`:

```ini
[Unit]
Description=Backup diario do PUC Automacao

[Timer]
OnCalendar=*-*-* 03:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo chmod 750 /usr/local/bin/puc-backup.sh
sudo systemctl daemon-reload
sudo systemctl enable --now puc-backup.timer
sudo systemctl start puc-backup.service      # roda um backup agora, para testar
ls -lh /var/backups/puc-automacao
```

**Restaurar** (teste isso pelo menos uma vez por mês, numa máquina de teste):

```bash
sudo -u postgres pg_restore --clean --if-exists -d puc_automacao /var/backups/puc-automacao/banco_AAAA-MM-DD_HHMM.dump
```

> Um backup que fica **só** no mesmo servidor não protege contra a perda do servidor. Copie os arquivos (criptografados) para outro lugar todo dia. Detalhes em [Segurança e disponibilidade](SEGURANCA_E_DISPONIBILIDADE.md#5-backup-e-recuperação).

---

## 13. Conferência final

| Verificação | Comando | Esperado |
|---|---|---|
| Serviços ativos | `systemctl is-active mosquitto postgresql nginx chrony puc-api puc-worker` | `active` em todos |
| Sobem sozinhos | `systemctl is-enabled mosquitto postgresql nginx chrony puc-api puc-worker puc-backup.timer` | `enabled` em todos |
| Portas abertas | `sudo ss -tulpn` | 1883, 5432 e 8000 só em `127.0.0.1`; 8883, 443 e 123 em todas |
| Firewall | `sudo ufw status` | Regras do passo 3 |
| Hora | `chronyc tracking` | `Leap status: Normal` |
| Broker com TLS | Testes do passo 8 | Todos como esperado |
| Backup | `ls /var/backups/puc-automacao` | Arquivo do dia |
| Reinício | `sudo reboot` e repetir a primeira linha | Tudo `active` sem intervenção |

---

## 14. Alternativa: Docker Compose

Para quem preferir contêineres, os mesmos serviços podem rodar com Docker Compose (`eclipse-mosquitto:2`, `postgres:16`, `nginx` e uma imagem do backend). A vantagem é subir tudo com um comando, igual em qualquer máquina. A desvantagem é mais uma camada para aprender e depurar. **A proposta recomenda a instalação direta** (deste guia) para o piloto, porque cada etapa fica visível e é mais fácil de explicar na apresentação. O `docker-compose.yml` pode entrar depois, na pasta `infra/`.

---

[← Anterior: Arquitetura](ARQUITETURA_DO_SISTEMA.md) · [Próximo: Comunicação MQTT →](COMUNICACAO_MQTT.md)
