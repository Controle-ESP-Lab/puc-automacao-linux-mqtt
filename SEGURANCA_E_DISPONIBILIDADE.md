# Segurança e disponibilidade

[← Voltar para o início](README.md)

O projeto original foi feito para uma **apresentação**: senhas padrão públicas, HTTP sem criptografia e rede própria. Esta proposta considera um **ambiente universitário real**, com pessoas de verdade entrando e saindo das salas.

---

## 1. Princípios

1. **Vida antes de patrimônio.** Nenhuma falha do sistema pode impedir alguém de **sair** de uma sala.
2. **Falhar fechado para entrar, aberto para sair.** Sem sistema, ninguém entra sem a chave; mas todos saem.
3. **Nenhuma ação física sem confirmação** e nenhuma ação física **repetida sozinha**.
4. **Menor privilégio.** Cada pessoa, serviço e dispositivo só pode o mínimo necessário.
5. **Tudo deixa rastro.** Quem fez, quando, onde e com qual resultado.
6. **Defesa em camadas.** Se uma proteção falhar, a próxima segura.

---

## 2. Ameaças e proteções

| Ameaça | O que poderia acontecer | Proteções |
|---|---|---|
| Senha de usuário descoberta | Alguém libera salas no lugar de outro | Argon2id, senha mínima de 10, bloqueio após 5 erros, segundo fator para segurança e administrador, sessões curtas, auditoria por IP |
| Escuta na rede Wi-Fi | Ler senhas ou comandos | HTTPS no painel, TLS no MQTT, rede separada para os ESP32 |
| Falsificar o servidor (um broker falso) | ESP32 obedeceria a comandos falsos | ESP32 confere o certificado do broker com a CA gravada |
| Falsificar um ESP32 | Mandar "porta fechada" falso | Senha MQTT exclusiva por dispositivo, ACL por ramo, conferência do caminho no backend |
| ESP32 roubado | Credencial usada em outro lugar | Revogar a credencial no broker; o painel mostra o dispositivo como revogado |
| Repetir um comando capturado (*replay*) | Destravar a porta de novo | TLS (não dá para capturar), `id` único + `expira_em` (ver [MQTT](COMUNICACAO_MQTT.md#8-comandos-antigos-e-duplicados)) |
| Professor dando a si mesmo poderes de segurança | Acesso indevido | Ninguém altera os próprios perfis; perfil Administrador exige dois administradores |
| Injeção de SQL ou de código na página | Roubo de dados, ações em nome de outro | ORM com parâmetros, validação de entrada (Pydantic), cabeçalho CSP, cookies `HttpOnly` |
| Invasor apagando o histórico | Esconder o que fez | Usuário do banco da aplicação **não pode** apagar a auditoria; backups diários |
| Força bruta no login | Adivinhar senhas | Limite de tentativas no Nginx e no backend |
| Enganar o sensor de porta (fita no microswitch) | Porta aberta sem alerta | Microswitch protegido; alerta "verificar sensor" quando há pulsos e nenhuma abertura (RP-09) |
| Cortar o fio do sensor | Esconder abertura | Ligação C + NO: fio cortado = "aberta" = alerta |
| Segredos no repositório público | Qualquer um conecta no broker | Nenhum segredo no Git; `.gitignore`; arquivos `.env` fora do repositório |

---

## 3. Credenciais e segredos

| Segredo | Onde fica | Quem acessa |
|---|---|---|
| Senhas dos usuários | Só o hash Argon2id, no banco | Ninguém lê |
| Senha do banco, do broker (backend), segredo de sessão | `/etc/puc-automacao/backend.env`, permissão 640 (root:puc) | Serviços do backend |
| Senhas MQTT dos ESP32 | Hash no `/etc/mosquitto/passwd`; a senha em si só na **NVS** de cada ESP32 | Mosquitto (hash) e o próprio ESP32 |
| Chave privada da CA | **Fora do servidor**, num local seguro (pendrive guardado ou cofre de senhas) | Só quem emite certificados |
| Chave privada do broker e do painel | `/etc/mosquitto/certs/`, `/etc/ssl/puc/`, permissão 600 | Mosquitto e Nginx |
| Segundo fator (TOTP) | No banco, criptografado pela aplicação | Backend |

**Regras:**

- **Nenhum** segredo no repositório. O repositório tem apenas arquivos de exemplo (`backend.env.exemplo`) com `TROQUE` no lugar dos valores.
- Senhas diferentes para cada ambiente (desenvolvimento, apresentação, produção).
- Trocar as senhas de serviço quando alguém com acesso sair da equipe.
- As senhas padrão do original (`1234`, `seguranca123`) são públicas e **não** são usadas em nada do sistema novo.

---

## 4. Rede

```mermaid
flowchart LR
    subgraph ADM["Rede administrativa"]
        PC["Computadores da<br/>segurança e da TI"]
    end
    subgraph USR["Rede de usuários / Wi-Fi da universidade"]
        CEL["Celulares e notebooks<br/>de professores"]
    end
    subgraph SRV["Servidor Linux"]
        NG["443 HTTPS"]
        MQ["8883 MQTT TLS"]
        NT["123 NTP"]
        SSH["22 SSH"]
    end
    subgraph IOT["Rede de dispositivos (VLAN só para ESP32)"]
        E["ESP32 das salas"]
    end
    PC -- "443" --> NG
    PC -- "22 (com chave)" --> SSH
    CEL -- "443" --> NG
    E -- "8883" --> MQ
    E -- "123/udp" --> NT
```

Repare que **não existe seta entre a rede dos ESP32 e as outras redes**: eles só conversam com o servidor.

| Regra | Por quê |
|---|---|
| ESP32 numa **rede separada** (VLAN), com Wi-Fi próprio | Um celular infectado na rede dos alunos não alcança os ESP32 |
| Da rede dos ESP32, só se chega ao servidor, nas portas 8883 e 123 | Um ESP32 invadido não serve de ponte para o resto da rede |
| ESP32 **não** aceita conexões de entrada (não tem servidor web no uso normal) | Não há porta aberta para atacar |
| SSH só da rede administrativa e só com chave | Evita tentativas de senha vindas de qualquer lugar |
| Painel acessível da rede da universidade; da internet, só se a TI decidir (de preferência por VPN) | Reduz a exposição |

A configuração de VLAN e do Wi-Fi dos dispositivos depende da **TI da universidade** (decisão D5). O ESP32 suporta redes WPA2 pessoais e também WPA2-Enterprise, se for essa a exigência da TI.

---

## 5. Backup e recuperação

| Item | Proposta |
|---|---|
| O que copiar | Banco (`pg_dump`), configurações (`/etc/mosquitto`, `/etc/puc-automacao`, Nginx, chrony) e certificados |
| Frequência | Diário, às 3 h (timer do `systemd`, ver [Servidor Linux](SERVIDOR_LINUX.md#12-backup-automático)) |
| Onde guardar | Regra **3-2-1**: 3 cópias, em 2 meios diferentes, 1 fora do servidor (ex.: servidor de backup da TI). Cópias externas **criptografadas**, porque contêm segredos |
| Por quanto tempo | 30 diários + 12 mensais |
| Teste | **Restaurar uma vez por mês** numa máquina de teste e conferir se o painel abre com os dados |
| Perda máxima aceitável (RPO) | 24 h no piloto. Para menos, ativar o arquivamento contínuo do PostgreSQL (WAL) |
| Tempo para voltar (RTO) | 4 h no piloto: reinstalar o servidor pelo guia + restaurar o backup |

**Roteiro de recuperação** (servidor perdido):

1. Instalar um Ubuntu novo seguindo o [guia do servidor](SERVIDOR_LINUX.md), até o passo 9.
2. Restaurar as configurações e certificados do backup (`tar -xzf config_*.tar.gz -C /`).
3. Restaurar o banco (`pg_restore`).
4. Subir os serviços e conferir o [checklist final](SERVIDOR_LINUX.md#13-conferência-final).
5. Os ESP32 reconectam **sozinhos** (mesmo endereço e mesma CA) e mandam o estado atual.

> Se o servidor novo tiver **outro IP ou nome**, os ESP32 não o encontrarão. Por isso a sugestão é que os ESP32 usem um **nome** (`mqtt.puc.local`, apontado pela TI) em vez de um IP fixo, e que o certificado tenha os dois.

---

## 6. O que acontece quando algo cai

| Falha | ESP32 | Fechadura | Ar-condicionado | Painel / servidor | Volta ao normal |
|---|---|---|---|---|---|
| **Falta energia na sala** | Desliga | Trava (sem energia, o relé solta) | Desliga junto (se estiver no mesmo circuito) | ESP32 offline em até 45 s; alerta | ESP32 liga com a porta **travada** (como no original), reconecta e manda o estado. O servidor reenvia o **estado do ar** se a aula ainda estiver acontecendo |
| **Falta energia no servidor** | Continua funcionando sozinho, tentando reconectar | Continua travada; pulsos já iniciados terminam normalmente | Fica como estava | Fora do ar | Servidor com **nobreak**. Ao voltar, os serviços sobem sozinhos e o agendador executa o que ficou atrasado (se a aula não acabou) |
| **Broker (Mosquitto) parado** | Tenta reconectar com espera crescente | Travada | Como estava | Backend detecta e alerta (monitoramento) | `Restart=always` no `systemd`; ESP32 reconectam |
| **Backend parado** | Recebe o LWT do backend (`puc/sistema/backend/status = offline`) | Travada | Como estava | Painel fora do ar | `Restart=always`; ao voltar, lê os estados retidos de todas as salas |
| **Wi-Fi da sala fora** | Funciona localmente; guarda até 50 eventos da porta | Travada | Como estava | ESP32 offline; alerta | Reconexão automática; eventos chegam com `atrasado: true` |
| **Banco parado** | Não percebe | Travada | Como estava | API responde erro; comandos manuais ficam indisponíveis | Restauração ou reinício do PostgreSQL |
| **ESP32 travado** (software) | O **watchdog** do ESP32 reinicia o chip | Relé solto no reinício | Como estava | Registro de reinício (`boot` novo) | Automático |
| **Relé "colado"** (defeito) | Não sabe | **Fica destravada** | — | Com o sensor: aberturas sem pulso geram alerta | Manutenção física |
| **Relógio errado** | Recusa pulsos de fechadura até ajustar | Travada | Comandos de ar aceitos | Alerta | NTP do servidor |

```mermaid
flowchart TD
    A(["ESP32 perde o servidor"]) --> B["Continua: pulso termina sozinho,<br/>sensor continua lendo,<br/>eventos vão para a fila"]
    B --> C{"Ficou sem servidor<br/>por mais de 10 min?"}
    C -- Não --> D["Só tenta reconectar"]
    C -- Sim --> E{"Modo de contingência<br/>aprovado? (D7)"}
    E -- Não --> D
    E -- Sim --> F["Usa a cópia local da agenda<br/>(seção 7)"]
    D --> G{"Reconectou?"}
    F --> G
    G -- Não --> C
    G -- Sim --> H["Manda estado completo e eventos guardados.<br/>Servidor reconcilia o estado do ar.<br/>Nenhum pulso antigo é executado"]
```

### Proteção do ar-condicionado sem servidor

Se o servidor cair durante uma aula e só voltar de madrugada, o ar ficaria ligado a noite toda. Proposta de regra no firmware: **se o ar está ligado e o ESP32 está sem servidor há mais de 4 horas** (e, no modo de contingência, nenhuma aula da cópia local está acontecendo), ele **desliga o ar** e registra o evento para enviar depois. O tempo fica em `dispositivo/config`.

---

## 7. Modo de contingência no ESP32

**Decisão D7 (opcional).** A orientação pede que o processamento **não fique concentrado** no ESP32. Mas, se o servidor cair, as aulas continuam acontecendo. Uma solução intermediária:

| Item | Como funciona |
|---|---|
| Cópia da agenda | O servidor publica em `dispositivo/config` (retido) as aulas **das próximas 24 h** daquela sala: só início, fim e temperatura |
| Quando é usada | Só depois de **10 min sem servidor** (LWT do backend ou broker fora) |
| O que o ESP32 faz com ela | Liga o ar e dá **um pulso** 15 min antes; desliga o ar no fim. Exatamente o que o original já fazia |
| O que **não** faz | Não aceita login, não cria aula, não gera alerta. Continua sendo um executor |
| Registro | Cada ação da contingência vira um evento com `origem: contingencia`, enviado quando o servidor voltar |

**Prós:** as aulas não são prejudicadas por uma queda do servidor. **Contras:** volta a ter um pouco de lógica no ESP32 (e precisa de testes próprios). Por isso fica como **fase opcional** no roadmap.

---

## 8. Saída de emergência

> **Regra mais importante de todo o projeto:** o sistema de controle de acesso **nunca** pode impedir alguém de **sair** da sala, com ou sem energia, com ou sem sistema.

| Item | Exigência |
|---|---|
| Fechadura | Do lado de **dentro**, a porta deve abrir **mecanicamente** (maçaneta ou tranqueta), sem depender de energia, do ESP32 ou do servidor. Testar isso **sem energia** antes de instalar em qualquer sala |
| Sem energia | Nada que dependa de energia pode ser necessário para sair |
| Catraca (se for o caso, decisão D3) | Deve **liberar o giro** sozinha quando falta energia ou quando o alarme de incêndio dispara, e deve existir uma **passagem de emergência** ao lado |
| Alarme de incêndio | Em instalação real, avaliar com a engenharia a integração: alarme disparado → todas as fechaduras e catracas liberadas |
| Normas | Seguir a ABNT **NBR 9077** (saídas de emergência em edifícios) e as **normas técnicas do Corpo de Bombeiros Militar de Goiás**. A validação final é da área de engenharia e segurança da universidade |
| Sensor de porta | Sair pela porta gera evento "porta aberta". **Durante a aula**, isso é normal (sem alerta). **Fora de aula**, gera alerta, mas o alerta **nunca** trava nada |

**Fail-safe × fail-secure** (termos que aparecem em catálogos de fechaduras):

| Tipo | Sem energia | Uso típico |
|---|---|---|
| *Fail-safe* (falha segura para pessoas) | **Destrava** | Rotas de fuga |
| *Fail-secure* (falha segura para o patrimônio) | **Continua travada** | Salas com equipamentos, desde que a saída por dentro seja mecânica |

A fechadura do projeto é acionada por pulso: sem energia ela **não destrava sozinha** pelo lado de fora. Isso é aceitável **somente** se a saída por dentro for mecânica, como descrito acima.

---

## 9. Intervenção manual

| Nível | Quem | Como | Quando |
|---|---|---|---|
| 1 | Segurança | Painel: liberar, bloquear, ligar/desligar ar, manter sala ligada, suspender automação | Uso normal |
| 2 | Segurança | **Chave mecânica** da fechadura | Sistema ou energia fora |
| 3 | Técnico | **Comandos pelo cabo USB** no ESP32 (`abrir`, `ligar`, `desligar`, `info`), como no original | Manutenção |
| 4 | Técnico | **Modo de manutenção** do ESP32: rede própria com página simples, só para teste (opcional, desligado no uso normal) | Instalação e diagnóstico |
| 5 | Administrador | Suspender a automação de uma sala, área ou de todo o sistema | Reforma, evento especial, falha generalizada |

Toda intervenção dos níveis 1 e 5 fica na **auditoria**. As dos níveis 3 e 4 ficam registradas como eventos do próprio ESP32 quando ele reconecta.

---

## 10. Monitoramento

| O que vigiar | Como | Alerta quando |
|---|---|---|
| ESP32 offline | LWT + batimento | Offline há mais de 2 min (em horário de aula: imediato) |
| Comandos sem resposta | Tabela `comando` | Mais de 10 s sem `ack` |
| Automação não executada | Tabela `aula` | Aula começou sem `preparo_executado_em` |
| Serviços do servidor | `systemd` + verificação periódica (ex.: Uptime Kuma, ferramenta gratuita) | Qualquer serviço parado |
| Disco | Verificação diária | Mais de 80 % ocupado |
| Certificados | Verificação diária | Vencem em menos de 30 dias |
| Backup | Verificação diária | Backup do dia não existe ou está vazio |
| Hora | `chronyc tracking` | Servidor fora de sincronia |

---

## 11. Resposta a incidentes (resumo)

1. **Conter:** desativar o usuário suspeito, revogar o dispositivo suspeito, suspender a automação se necessário.
2. **Investigar:** consultar a auditoria (quem, quando, de onde) e os logs dos serviços (`journalctl`).
3. **Corrigir:** trocar senhas e segredos afetados; restaurar backup se houver dados alterados.
4. **Registrar:** o que aconteceu, o impacto e o que muda para não repetir.
5. **Comunicar:** à TI e à coordenação; se houver dados pessoais envolvidos, seguir o procedimento de LGPD da universidade.

---

## 12. Checklist antes de qualquer uso real

| # | Item |
|---|---|
| 1 | Saída por dentro testada **sem energia** em cada sala |
| 2 | Aprovação da área de engenharia e segurança da universidade |
| 3 | Rede dos dispositivos separada, combinada com a TI |
| 4 | Certificados válidos e CA guardada fora do servidor |
| 5 | Nenhuma senha padrão; nenhum segredo no repositório |
| 6 | Backup testado com restauração |
| 7 | Nobreak no servidor e no equipamento de rede |
| 8 | Todos os testes de [MQTT](COMUNICACAO_MQTT.md#12-como-testar-a-comunicação-na-fase-de-implementação) e do [sensor](SENSOR_DE_PORTA.md#9-plano-de-teste-quando-for-implementado) aprovados |
| 9 | Seguranças treinados no painel e na intervenção manual |
| 10 | Política de privacidade e prazos de guarda aprovados (LGPD) |

---

[← Anterior: Banco de dados](BANCO_DE_DADOS.md) · [Próximo: Diagramas →](DIAGRAMAS.md)
