# Banco de dados

[← Voltar para o início](README.md)

Modelo de dados para guardar **estrutura da universidade, dispositivos, usuários, permissões, agenda, comandos, eventos, alertas e auditoria**.

---

## 1. Por que PostgreSQL

| Opção | Pontos fortes | Pontos fracos para este projeto | Veredito |
|---|---|---|---|
| **PostgreSQL** | Relacional e robusto; **restrição de exclusão** (impede duas aulas na mesma sala no mesmo horário direto no banco); tipos de data com fuso e **intervalos de tempo** (`tstzrange`); JSON quando precisar; gratuito; pacote oficial no Ubuntu | Um pouco mais para aprender que o SQLite | ✅ **Escolhido** |
| SQLite | Um arquivo só, zero instalação | Um escritor por vez; fraco com API + agendador + ponte MQTT escrevendo juntos; sem restrição de exclusão | Bom só para protótipo |
| MySQL / MariaDB | Muito conhecido | Sem restrição de exclusão nem tipo de intervalo; conflito de agenda teria que ser garantido só no código | Possível, mas inferior aqui |
| MongoDB | Flexível para documentos | A hierarquia universidade → sala e as permissões são naturalmente **relacionais**; garantir "sem conflito" é mais difícil | Não recomendado |
| InfluxDB / TimescaleDB | Ótimos para séries de medições | Só resolvem o histórico de temperatura | **TimescaleDB** (extensão do PostgreSQL) fica como evolução, se o histórico crescer muito |

---

## 2. Diagrama entidade-relacionamento

```mermaid
erDiagram
    UNIVERSIDADE ||--o{ CAMPUS : tem
    CAMPUS ||--o{ AREA : tem
    AREA ||--o{ BLOCO : tem
    BLOCO ||--o{ SALA : tem
    SALA ||--o{ DISPOSITIVO : tem
    DISPOSITIVO ||--|| ESTADO_DISPOSITIVO : "estado atual"

    USUARIO ||--o{ USUARIO_PAPEL : recebe
    PAPEL ||--o{ USUARIO_PAPEL : "atribuído em"
    PAPEL ||--o{ PAPEL_PERMISSAO : contem
    PERMISSAO ||--o{ PAPEL_PERMISSAO : "faz parte"
    USUARIO ||--o{ SESSAO : abre
    USUARIO ||--o{ LOG_ACESSO : gera

    USUARIO ||--o{ AGENDAMENTO : "é professor de"
    DISCIPLINA ||--o{ AGENDAMENTO : "é ministrada em"
    SALA ||--o{ AGENDAMENTO : recebe
    AGENDAMENTO ||--o{ AULA : gera
    SALA ||--o{ AULA : "acontece em"
    SALA ||--o{ JANELA_ACESSO : tem
    AULA ||--o| JANELA_ACESSO : abre

    DISPOSITIVO ||--o{ COMANDO : recebe
    USUARIO ||--o{ COMANDO : envia
    AULA ||--o{ COMANDO : dispara
    DISPOSITIVO ||--o{ EVENTO_PORTA : registra
    DISPOSITIVO ||--o{ LEITURA_TEMPERATURA : mede
    SALA ||--o{ ALERTA : tem
    USUARIO ||--o{ AUDITORIA : "é autor"

    SALA {
        int id PK
        int bloco_id FK
        text slug
        text nome
        smallint antecedencia_min
        int porta_max_aberta_s
        smallint temperatura_padrao
    }
    DISPOSITIVO {
        int id PK
        int sala_id FK
        text identificador
        text funcao
        text protocolo_ar
        bool tem_sensor_porta
    }
    USUARIO {
        int id PK
        text login
        text email
        text senha_hash
        text situacao
    }
    USUARIO_PAPEL {
        int id PK
        int usuario_id FK
        int papel_id FK
        int area_id FK
        int sala_id FK
        int concedido_por FK
    }
    AGENDAMENTO {
        bigint id PK
        int sala_id FK
        int professor_id FK
        int disciplina_id FK
        date data_inicio
        date data_fim
        smallint dias_semana
        time hora_inicio
        time hora_fim
        smallint temperatura
    }
    AULA {
        bigint id PK
        bigint agendamento_id FK
        int sala_id FK
        tstzrange periodo
        text status
        timestamptz preparo_executado_em
    }
    COMANDO {
        uuid id PK
        int dispositivo_id FK
        text tipo
        jsonb parametros
        text origem
        text status
        timestamptz expira_em
    }
    EVENTO_PORTA {
        bigint id PK
        int dispositivo_id FK
        text estado
        timestamptz ocorrido_em
        text classificacao
    }
    AUDITORIA {
        bigint id PK
        int usuario_id FK
        text acao
        jsonb antes
        jsonb depois
        timestamptz ocorrido_em
    }
```

O diagrama mostra só os campos principais. A definição completa está na seção 4.

---

## 3. As tabelas, em palavras simples

| Grupo | Tabela | O que guarda |
|---|---|---|
| **Estrutura** | `universidade`, `campus`, `area`, `bloco`, `sala` | A hierarquia. A sala guarda as configurações da automação (antecedência, tempo máximo de porta aberta, temperatura padrão) |
| **Dispositivos** | `dispositivo` | Cada ESP32: identificador, sala, função, protocolo do ar, sensores, se foi revogado |
| | `estado_dispositivo` | **Uma linha por ESP32** com o último estado conhecido (online, ar, porta, pulso). É o que o painel lê |
| **Pessoas** | `usuario` | Nome, login, e-mail, hash da senha, situação da conta |
| | `papel`, `permissao`, `papel_permissao` | Os perfis (Professor, Segurança, Administrador) e as permissões de cada um |
| | `usuario_papel` | Quem tem qual perfil, **com qual escopo**, quem concedeu e quem aprovou |
| | `sessao` | Sessões abertas (para poder encerrar) |
| **Agenda** | `disciplina` | Código e nome das disciplinas |
| | `agendamento` | A **série** (ou a aula única): sala, professor, disciplina, datas, dias, horário, temperatura |
| | `aula` | Cada **ocorrência**, com o intervalo de tempo e o resultado da automação |
| | `dia_sem_aula` | Feriados e recessos |
| | `janela_acesso` | Períodos em que a sala está **liberada** (por aula ou manual) |
| **Operação** | `comando` | Todo comando enviado a um ESP32, com origem, autor, validade e resultado |
| | `evento_porta` | Cada abertura e fechamento, com classificação |
| | `leitura_temperatura` | Temperatura medida (só com sensor) |
| | `alerta` | Alertas abertos e resolvidos, com quem reconheceu |
| **Rastro** | `log_acesso` | Tentativas de login |
| | `auditoria` | Tudo o que alguém mudou ou comandou, com antes e depois. **Só aceita inserir** |

---

## 4. SQL de referência

> **Ilustrativo.** Na implementação, as tabelas serão criadas por **migrações do Alembic**, não colando este SQL. Ele serve para discutir o modelo e mostrar as regras que o banco garante sozinho.

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

-- =========================================================
-- Estrutura da universidade
-- =========================================================
CREATE TABLE universidade (
  id    smallserial PRIMARY KEY,
  slug  text NOT NULL UNIQUE CHECK (slug ~ '^[a-z0-9-]{1,30}$'),
  nome  text NOT NULL
);

CREATE TABLE campus (
  id              serial PRIMARY KEY,
  universidade_id smallint NOT NULL REFERENCES universidade(id),
  slug            text NOT NULL CHECK (slug ~ '^[a-z0-9-]{1,30}$'),
  nome            text NOT NULL,
  ativo           boolean NOT NULL DEFAULT true,
  UNIQUE (universidade_id, slug)
);

CREATE TABLE area (
  id        serial PRIMARY KEY,
  campus_id int NOT NULL REFERENCES campus(id),
  slug      text NOT NULL CHECK (slug ~ '^[a-z0-9-]{1,30}$'),
  nome      text NOT NULL,
  ativo     boolean NOT NULL DEFAULT true,
  UNIQUE (campus_id, slug)
);

CREATE TABLE bloco (
  id      serial PRIMARY KEY,
  area_id int NOT NULL REFERENCES area(id),
  slug    text NOT NULL CHECK (slug ~ '^[a-z0-9-]{1,30}$'),
  nome    text NOT NULL,
  ativo   boolean NOT NULL DEFAULT true,
  UNIQUE (area_id, slug)
);

CREATE TABLE sala (
  id                 serial PRIMARY KEY,
  bloco_id           int NOT NULL REFERENCES bloco(id),
  slug               text NOT NULL CHECK (slug ~ '^[a-z0-9-]{1,30}$'),
  nome               text NOT NULL,
  antecedencia_min   smallint NOT NULL DEFAULT 15 CHECK (antecedencia_min BETWEEN 0 AND 120),
  tolerancia_fim_min smallint NOT NULL DEFAULT 15,  -- outra aula em até X min mantém a sala ligada
  desligar_ar_no_fim boolean  NOT NULL DEFAULT true,
  janela_entrada_s   int      NOT NULL DEFAULT 15,  -- porta aberta até X s após o pulso = entrada autorizada
  porta_max_aberta_s int      NOT NULL DEFAULT 60,  -- fora de aula
  temperatura_padrao smallint NOT NULL DEFAULT 23,
  automacao_ativa    boolean  NOT NULL DEFAULT true,
  ativo              boolean  NOT NULL DEFAULT true,
  UNIQUE (bloco_id, slug)
);

-- =========================================================
-- Dispositivos
-- =========================================================
CREATE TABLE dispositivo (
  id               serial PRIMARY KEY,
  sala_id          int REFERENCES sala(id),
  identificador    text NOT NULL UNIQUE CHECK (identificador ~ '^[a-z0-9-]{3,40}$'), -- = usuário no broker
  funcao           text NOT NULL DEFAULT 'ar+porta' CHECK (funcao IN ('ar', 'porta', 'ar+porta')),
  protocolo_ar     text NOT NULL DEFAULT 'COOLIX',
  temp_min         smallint NOT NULL DEFAULT 17,
  temp_max         smallint NOT NULL DEFAULT 30,
  tem_sensor_porta boolean NOT NULL DEFAULT false,
  tem_sensor_temp  boolean NOT NULL DEFAULT false,
  criado_em        timestamptz NOT NULL DEFAULT now(),
  revogado_em      timestamptz,
  CHECK (temp_min < temp_max)
);

CREATE TABLE estado_dispositivo (
  dispositivo_id int PRIMARY KEY REFERENCES dispositivo(id),
  online         boolean NOT NULL DEFAULT false,
  visto_em       timestamptz,
  boot           text,
  seq            bigint,
  firmware       text,
  ip             inet,
  rssi           smallint,
  ar_ligado      boolean,
  ar_temperatura smallint,
  porta          text CHECK (porta IN ('aberta', 'fechada', 'desconhecida', 'sem_sensor')),
  porta_desde    timestamptz,
  pulso_ativo    boolean,
  temperatura_c  numeric(4,1),
  atualizado_em  timestamptz NOT NULL DEFAULT now()
);

-- =========================================================
-- Usuários, perfis e permissões (RBAC)
-- =========================================================
CREATE TABLE usuario (
  id            serial PRIMARY KEY,
  login         text NOT NULL UNIQUE CHECK (login ~ '^[a-z0-9._-]{3,40}$'),
  nome          text NOT NULL,
  email         text NOT NULL UNIQUE,
  senha_hash    text,          -- Argon2id. Nulo se usar login institucional
  totp_segredo  text,          -- segundo fator, criptografado pela aplicação
  situacao      text NOT NULL DEFAULT 'pendente'
                  CHECK (situacao IN ('pendente', 'ativo', 'desativado', 'recusado')),
  falhas_login  smallint NOT NULL DEFAULT 0,
  bloqueado_ate timestamptz,
  criado_em     timestamptz NOT NULL DEFAULT now(),
  ultimo_login  timestamptz
);
-- Observação: a instalação cria um usuário técnico "instalacao" (desativado),
-- que aparece como quem concedeu o perfil do primeiro administrador.

CREATE TABLE papel (
  id     smallserial PRIMARY KEY,
  codigo text NOT NULL UNIQUE,         -- PROFESSOR, SEGURANCA, ADMIN
  nome   text NOT NULL
);

CREATE TABLE permissao (
  id        smallserial PRIMARY KEY,
  codigo    text NOT NULL UNIQUE,      -- ex.: acesso.liberar
  descricao text NOT NULL
);

CREATE TABLE papel_permissao (
  papel_id     smallint NOT NULL REFERENCES papel(id),
  permissao_id smallint NOT NULL REFERENCES permissao(id),
  PRIMARY KEY (papel_id, permissao_id)
);

CREATE TABLE usuario_papel (
  id            serial PRIMARY KEY,
  usuario_id    int NOT NULL REFERENCES usuario(id),
  papel_id      smallint NOT NULL REFERENCES papel(id),
  -- Escopo: no máximo UM preenchido. Todos nulos = universidade inteira.
  campus_id     int REFERENCES campus(id),
  area_id       int REFERENCES area(id),
  bloco_id      int REFERENCES bloco(id),
  sala_id       int REFERENCES sala(id),
  concedido_por int NOT NULL REFERENCES usuario(id),
  aprovado_por  int REFERENCES usuario(id),   -- segunda aprovação (obrigatória para ADMIN, na aplicação)
  concedido_em  timestamptz NOT NULL DEFAULT now(),
  revogado_em   timestamptz,
  CHECK (num_nonnulls(campus_id, area_id, bloco_id, sala_id) <= 1),
  CHECK (concedido_por <> usuario_id),                     -- ninguém concede a si mesmo
  CHECK (aprovado_por IS NULL
         OR (aprovado_por <> usuario_id AND aprovado_por <> concedido_por))
);

CREATE TABLE sessao (
  id           text PRIMARY KEY,       -- hash do token (o token em si fica só no cookie)
  usuario_id   int NOT NULL REFERENCES usuario(id),
  criada_em    timestamptz NOT NULL DEFAULT now(),
  ultimo_uso   timestamptz NOT NULL DEFAULT now(),
  expira_em    timestamptz NOT NULL,
  encerrada_em timestamptz,
  ip           inet,
  user_agent   text
);

-- =========================================================
-- Agenda
-- =========================================================
CREATE TABLE disciplina (
  id     serial PRIMARY KEY,
  codigo text NOT NULL UNIQUE,
  nome   text NOT NULL
);

CREATE TABLE agendamento (               -- a "série" (ou aula única)
  id            bigserial PRIMARY KEY,
  sala_id       int NOT NULL REFERENCES sala(id),
  professor_id  int NOT NULL REFERENCES usuario(id),
  disciplina_id int NOT NULL REFERENCES disciplina(id),
  data_inicio   date NOT NULL,
  data_fim      date NOT NULL,
  dias_semana   smallint NOT NULL DEFAULT 0 CHECK (dias_semana BETWEEN 0 AND 127), -- bit 0 = dom ... bit 6 = sab; 0 = aula única
  hora_inicio   time NOT NULL,
  hora_fim      time NOT NULL,
  temperatura   smallint NOT NULL,       -- limites conferidos com os do dispositivo, na aplicação
  observacao    text,
  criado_por    int NOT NULL REFERENCES usuario(id),
  criado_em     timestamptz NOT NULL DEFAULT now(),
  cancelado_em  timestamptz,
  CHECK (data_fim >= data_inicio),
  CHECK (hora_fim > hora_inicio)
);

CREATE TABLE aula (                      -- cada ocorrência
  id                        bigserial PRIMARY KEY,
  agendamento_id            bigint NOT NULL REFERENCES agendamento(id),
  sala_id                   int NOT NULL REFERENCES sala(id),  -- pode diferir da série (troca de sala num dia)
  periodo                   tstzrange NOT NULL CHECK (NOT isempty(periodo)),  -- [início, fim)
  temperatura               smallint NOT NULL,
  status                    text NOT NULL DEFAULT 'agendada'
                              CHECK (status IN ('agendada', 'suspensa', 'preparada', 'em_andamento',
                                                'encerrada', 'cancelada', 'falha')),
  preparo_executado_em      timestamptz,
  encerramento_executado_em timestamptz,
  observacao                text,
  -- A regra mais importante: duas aulas válidas na mesma sala NUNCA se sobrepõem.
  CONSTRAINT aula_sem_conflito
    EXCLUDE USING gist (sala_id WITH =, periodo WITH &&)
    WHERE (status NOT IN ('cancelada', 'suspensa'))
);

CREATE TABLE dia_sem_aula (
  id        serial PRIMARY KEY,
  data      date NOT NULL,
  campus_id int REFERENCES campus(id),   -- nulo = todos os campi
  descricao text NOT NULL,
  UNIQUE NULLS NOT DISTINCT (data, campus_id)
);

CREATE TABLE janela_acesso (
  id            bigserial PRIMARY KEY,
  sala_id       int NOT NULL REFERENCES sala(id),
  periodo       tstzrange NOT NULL,
  origem        text NOT NULL CHECK (origem IN ('aula', 'manual')),
  aula_id       bigint REFERENCES aula(id),
  usuario_id    int REFERENCES usuario(id),
  motivo        text,
  encerrada_em  timestamptz,
  encerrada_por int REFERENCES usuario(id),
  CHECK ((origem = 'aula' AND aula_id IS NOT NULL)
      OR (origem = 'manual' AND usuario_id IS NOT NULL))
);

-- =========================================================
-- Operação: comandos, eventos, medições, alertas
-- =========================================================
CREATE TABLE comando (
  id             uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  dispositivo_id int NOT NULL REFERENCES dispositivo(id),
  tipo           text NOT NULL CHECK (tipo IN ('ar.definir', 'acesso.pulso')),
  parametros     jsonb NOT NULL DEFAULT '{}',
  origem         text NOT NULL CHECK (origem IN ('usuario', 'agenda', 'sistema')),
  usuario_id     int REFERENCES usuario(id),
  aula_id        bigint REFERENCES aula(id),
  motivo         text,
  criado_em      timestamptz NOT NULL DEFAULT now(),
  enviado_em     timestamptz,
  expira_em      timestamptz NOT NULL,
  status         text NOT NULL DEFAULT 'pendente'
                   CHECK (status IN ('pendente', 'enviado', 'executado', 'recusado', 'expirado', 'sem_resposta')),
  respondido_em  timestamptz,
  detalhe        text,
  CHECK (origem <> 'usuario' OR usuario_id IS NOT NULL),
  CHECK (origem <> 'agenda'  OR aula_id IS NOT NULL)
);

CREATE TABLE evento_porta (
  id             bigserial PRIMARY KEY,
  dispositivo_id int NOT NULL REFERENCES dispositivo(id),
  sala_id        int NOT NULL REFERENCES sala(id),
  estado         text NOT NULL CHECK (estado IN ('aberta', 'fechada')),
  ocorrido_em    timestamptz NOT NULL,              -- relógio do ESP32
  recebido_em    timestamptz NOT NULL DEFAULT now(),-- relógio do servidor
  classificacao  text CHECK (classificacao IN ('entrada_autorizada', 'durante_aula',
                                               'sem_liberacao', 'fechamento')),
  comando_id     uuid REFERENCES comando(id),       -- pulso relacionado, se houver
  atrasado       boolean NOT NULL DEFAULT false,
  boot           text NOT NULL,
  seq            bigint NOT NULL,
  UNIQUE (dispositivo_id, boot, seq)                -- a mesma mensagem (QoS 1) não entra duas vezes
);

CREATE TABLE leitura_temperatura (
  dispositivo_id int NOT NULL REFERENCES dispositivo(id),
  medido_em      timestamptz NOT NULL,
  valor_c        numeric(4,1) NOT NULL,
  PRIMARY KEY (dispositivo_id, medido_em)
);

CREATE TABLE alerta (
  id              bigserial PRIMARY KEY,
  tipo            text NOT NULL,   -- porta_sem_liberacao, porta_aberta_demais, dispositivo_offline,
                                   -- comando_sem_resposta, automacao_falhou, sensor_instavel,
                                   -- sensor_suspeito, sala_encerrada_porta_aberta, topico_invalido
  severidade      text NOT NULL CHECK (severidade IN ('info', 'atencao', 'critico')),
  sala_id         int REFERENCES sala(id),
  dispositivo_id  int REFERENCES dispositivo(id),
  mensagem        text NOT NULL,
  aberto_em       timestamptz NOT NULL DEFAULT now(),
  reconhecido_por int REFERENCES usuario(id),
  reconhecido_em  timestamptz,
  resolvido_em    timestamptz
);
-- No máximo UM alerta aberto do mesmo tipo para a mesma sala/dispositivo
CREATE UNIQUE INDEX alerta_um_aberto ON alerta (tipo, sala_id, dispositivo_id)
  NULLS NOT DISTINCT WHERE resolvido_em IS NULL;

-- =========================================================
-- Rastro: logins e auditoria
-- =========================================================
CREATE TABLE log_acesso (
  id              bigserial PRIMARY KEY,
  ocorrido_em     timestamptz NOT NULL DEFAULT now(),
  usuario_id      int REFERENCES usuario(id),
  login_informado text NOT NULL,
  resultado       text NOT NULL CHECK (resultado IN ('sucesso', 'senha_errada', 'conta_inativa',
                                                     'bloqueado', 'segundo_fator_errado')),
  ip              inet,
  user_agent      text
);

CREATE TABLE auditoria (
  id          bigserial PRIMARY KEY,
  ocorrido_em timestamptz NOT NULL DEFAULT now(),
  usuario_id  int REFERENCES usuario(id),  -- nulo = sistema (agendador)
  acao        text NOT NULL,               -- ex.: acesso.pulso, usuario.aprovar, perfil.atribuir
  entidade    text,                        -- ex.: sala, usuario, agendamento
  entidade_id text,
  sala_id     int REFERENCES sala(id),
  antes       jsonb,
  depois      jsonb,
  motivo      text,
  ip          inet,
  user_agent  text
);
```

### 4.1 O banco protegendo as regras

| Regra de negócio | Garantida por |
|---|---|
| Sem duas aulas na mesma sala ao mesmo tempo | `aula_sem_conflito` (restrição de exclusão com `btree_gist`) |
| Aulas encostadas (19:00–19:00) são permitidas | `tstzrange` com fim aberto `[início, fim)` |
| Ninguém concede perfil a si mesmo | `CHECK (concedido_por <> usuario_id)` |
| Escopo com um nível só | `CHECK (num_nonnulls(...) <= 1)` |
| Evento de porta duplicado pelo QoS 1 não entra duas vezes | `UNIQUE (dispositivo_id, boot, seq)` |
| Não abrir o mesmo alerta duas vezes | Índice único parcial `alerta_um_aberto` |
| Comando manual sempre tem autor | `CHECK (origem <> 'usuario' OR usuario_id IS NOT NULL)` |
| Identificadores só com caracteres válidos para tópicos | `CHECK (slug ~ '^[a-z0-9-]{1,30}$')` |

---

## 5. Índices principais

```sql
CREATE INDEX ON comando (dispositivo_id, criado_em DESC);
CREATE INDEX ON comando (status) WHERE status IN ('pendente', 'enviado');
CREATE INDEX ON aula (status) WHERE preparo_executado_em IS NULL OR encerramento_executado_em IS NULL;
CREATE INDEX ON aula (agendamento_id);
CREATE INDEX ON evento_porta (sala_id, ocorrido_em DESC);
CREATE INDEX ON janela_acesso USING gist (sala_id, periodo);
CREATE INDEX ON alerta (sala_id) WHERE resolvido_em IS NULL;
CREATE INDEX ON auditoria (ocorrido_em DESC);
CREATE INDEX ON auditoria (usuario_id, ocorrido_em DESC);
CREATE INDEX ON auditoria (sala_id, ocorrido_em DESC);
CREATE INDEX ON log_acesso (login_informado, ocorrido_em DESC);
```

---

## 6. Retenção e crescimento

Estimativa para **500 dispositivos**:

| Dado | Volume aproximado | Guardar por (proposta) | Depois |
|---|---|---|---|
| `estado_dispositivo` | 500 linhas (só a última) | Sempre | — |
| `dispositivo/info` (batimento) | **Não vira histórico** | — | Só atualiza `estado_dispositivo` |
| `leitura_temperatura` (se houver sensor) | Gravar a cada **5 min** ou quando mudar 0,5 °C: até ~144 mil linhas por dia | 90 dias | Média por hora numa tabela de resumo, guardada por 2 anos |
| `comando` | Algumas por sala por dia | 1 ano | Apagar |
| `evento_porta` | Dezenas por sala por dia | 1 ano | Apagar |
| `alerta` | Poucos por dia | 2 anos | Apagar |
| `log_acesso`, `auditoria` | Poucos milhares por dia | **2 anos** (a validar com a universidade, LGPD) | Exportar e apagar |

- Uma tarefa diária (no `puc-worker`) apaga o que passou do prazo.
- Se alguma tabela passar de dezenas de milhões de linhas, **particionar por mês** (o PostgreSQL faz isso nativamente) ou adotar o **TimescaleDB** para as leituras de temperatura.

---

## 7. Permissões dentro do banco

```sql
-- Executar como puc_owner (dono das tabelas), depois das migrações
GRANT USAGE ON SCHEMA public TO puc_app;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO puc_app;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO puc_app;

-- Rastro: a aplicação só INSERE e LÊ. Ninguém apaga ou altera pela aplicação.
REVOKE UPDATE, DELETE, TRUNCATE ON auditoria, log_acesso FROM puc_app;
```

A limpeza de registros antigos de `auditoria` e `log_acesso` (seção 6) é feita por uma tarefa que conecta como `puc_owner`, separada da aplicação.

---

## 8. Dados do ESP32 original

O ESP32 original guarda os dados na NVS (namespace `controle`). Como são dados de **bancada e apresentação**, a recomendação é **recadastrar** no sistema novo. Para referência, a correspondência é:

| Chave na NVS do original | Formato | No banco novo |
|---|---|---|
| `marca` | índice do protocolo (0 = COOLIX) | `dispositivo.protocolo_ar = 'COOLIX'` |
| `temp` | última temperatura | `sala.temperatura_padrao` |
| `usuarios` | `login\|hash\|nome\|ativo` por linha | **Não migra**: o hash SHA-256 não pode ser convertido para Argon2id. Cada pessoa se cadastra de novo |
| `agenda` | `dias\|inicio\|fim\|nome` (minutos desde 00:00) | `agendamento` com `dias_semana = dias`, `hora_inicio = inicio/60 : inicio%60`, disciplina = `nome`, na sala piloto, com datas do semestre |

Os dias da semana usam **a mesma convenção** nos dois (bit 0 = domingo ... bit 6 = sábado), então a agenda pode ser transcrita diretamente a partir do comando serial `agenda` do original.

---

[← Anterior: Autenticação e permissões](AUTENTICACAO_E_PERMISSOES.md) · [Próximo: Segurança e disponibilidade →](SEGURANCA_E_DISPONIBILIDADE.md)
