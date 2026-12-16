# Requisitos funcionais

[← Voltar para o início](README.md)

Requisito funcional = **o que o sistema faz**. Cada requisito tem um código, uma prioridade e a origem (de onde veio o pedido).

**Prioridade**

| Sigla | Significado |
|---|---|
| **E** | Essencial: sem isso a proposta não atende a orientação |
| **I** | Importante: deve entrar, mas pode vir numa fase seguinte |
| **D** | Desejável: melhoria, entra se houver tempo |

**Origem:** `OR §n` = seção *n* da orientação do professor. `RFnn` = requisito do projeto original que continua valendo.

---

## 1. Autenticação e usuários (RF-AUT)

| Código | Requisito | Prior. | Origem |
|---|---|:---:|---|
| RF-AUT-01 | Fazer login com usuário e senha no painel web | E | OR §7, RF01 |
| RF-AUT-02 | Sair do sistema (encerrar a sessão) | E | OR §7 |
| RF-AUT-03 | Professor pode **solicitar cadastro**; o cadastro fica **pendente** até um administrador aprovar | I | OR §7 |
| RF-AUT-04 | Administrador cadastra, aprova, edita, desativa e reativa usuários | E | OR §7, RF06, RF07 |
| RF-AUT-05 | Administrador atribui perfis (Professor, Segurança, Administrador) com **escopo** (toda a universidade, uma área, um bloco ou uma sala) | E | OR §5, OR §7 |
| RF-AUT-06 | Nenhum usuário pode alterar os **próprios** perfis ou permissões | E | OR §7 |
| RF-AUT-07 | Usuário troca a própria senha | E | OR §10 |
| RF-AUT-08 | Recuperação de senha por link enviado ao e-mail institucional ou redefinição pelo administrador | I | OR §10 |
| RF-AUT-09 | Segundo fator (código no celular) para Administrador e Segurança | D | OR §10 |
| RF-AUT-10 | Bloquear temporariamente o login depois de várias senhas erradas | E | OR §10 |

## 2. Estrutura da universidade (RF-HIE)

| Código | Requisito | Prior. | Origem |
|---|---|:---:|---|
| RF-HIE-01 | Cadastrar e editar campus/unidades, áreas, blocos e salas | E | OR §5 |
| RF-HIE-02 | Cadastrar inicialmente as **Áreas 1, 2, 3 e 5** | E | OR §5 |
| RF-HIE-03 | Cada sala tem identificação única e configurações próprias (antecedência da automação, tempo máximo de porta aberta) | E | OR §5 |
| RF-HIE-04 | Desativar uma área, bloco ou sala sem apagar o histórico dela | I | OR §5 |
| RF-HIE-05 | Incluir áreas, salas e dispositivos novos **sem mudar o código** | E | OR §5 |

## 3. Dispositivos ESP32 (RF-DIS)

| Código | Requisito | Prior. | Origem |
|---|---|:---:|---|
| RF-DIS-01 | Registrar um dispositivo (identificador único, sala, função, protocolo do ar, sensores instalados) | E | OR §5, OR §8 |
| RF-DIS-02 | Gerar uma **credencial MQTT exclusiva** para cada dispositivo | E | OR §8 |
| RF-DIS-03 | Mostrar se o dispositivo está **online ou offline** e quando foi visto pela última vez | E | OR §5, OR §8 |
| RF-DIS-04 | Mostrar dados técnicos: versão do firmware, sinal do Wi-Fi, tempo ligado, último reinício | I | OR §8 |
| RF-DIS-05 | Revogar a credencial de um dispositivo (ex.: ESP32 roubado ou trocado) | E | OR §10 |
| RF-DIS-06 | Mover um dispositivo para outra sala | D | OR §5 |

## 4. Painel de monitoramento (RF-PAI)

| Código | Requisito | Prior. | Origem |
|---|---|:---:|---|
| RF-PAI-01 | **Um painel por área** (Áreas 1, 2, 3 e 5), mais uma visão geral para quem tem acesso a várias | E | OR §5 |
| RF-PAI-02 | Para cada sala, mostrar: identificação, **temperatura atual** (se houver sensor), **temperatura configurada**, **estado do ar**, **estado físico da porta**, **estado do acesso** (bloqueado ou liberado), **conexão do ESP32**, **próxima aula**, **histórico** e **alertas** | E | OR §5 |
| RF-PAI-03 | Atualizar o painel em tempo real (sem recarregar a página) | E | OR §4, RF08 |
| RF-PAI-04 | Filtrar salas por bloco e por situação (com alerta, offline, em aula) | I | OR §5 |
| RF-PAI-05 | Cada usuário só vê as áreas e salas do seu escopo | E | OR §7 |

## 5. Ar-condicionado (RF-AR)

| Código | Requisito | Prior. | Origem |
|---|---|:---:|---|
| RF-AR-01 | Ligar e desligar o ar de uma sala pelo painel | E | RF03 |
| RF-AR-02 | Subir e descer a temperatura de 1 em 1 °C, dentro dos limites do equipamento (17–30 °C no Elgin) | E | RF04 |
| RF-AR-03 | Mostrar se o comando foi **confirmado** pelo ESP32, ficou **sem resposta** ou foi **recusado** | E | OR §8 |
| RF-AR-04 | Configurar o protocolo infravermelho de cada dispositivo (ex.: COOLIX) | I | RF05 |
| RF-AR-05 | Registrar no histórico cada mudança de estado do ar, com autor | E | OR §6, OR §7 |

## 6. Acesso à sala (RF-ACE)

| Código | Requisito | Prior. | Origem |
|---|---|:---:|---|
| RF-ACE-01 | Segurança **libera** o acesso manualmente (pulso na fechadura) | E | OR §7, RF02 |
| RF-ACE-02 | Segurança **bloqueia** o acesso manualmente (encerra a janela de liberação) | E | OR §7 |
| RF-ACE-03 | Liberação manual fora do horário de aula exige **motivo** | I | OR §7 |
| RF-ACE-04 | Professor libera a porta da própria sala **somente durante a janela da própria aula** (a confirmar: decisão D1) | I | OR §7 |
| RF-ACE-05 | O relé nunca fica ligado além do pulso configurado (1 s) | E | OR §6 |
| RF-ACE-06 | Pedido de liberação repetido enquanto o pulso ainda está ativo é ignorado | E | RN17 |

## 7. Sensor de porta (RF-POR)

| Código | Requisito | Prior. | Origem |
|---|---|:---:|---|
| RF-POR-01 | Ler o microswitch (fechada = pressionado, aberta = solto) e informar o servidor | E | OR §4 |
| RF-POR-02 | Mostrar o estado físico da porta em tempo real | E | OR §4 |
| RF-POR-03 | Mostrar o estado físico **separado** do estado do acesso | E | OR §4 |
| RF-POR-04 | Registrar o histórico de abertura e fechamento | E | OR §4 |
| RF-POR-05 | Alertar porta aberta sem liberação (fora da janela de entrada e fora de aula) | E | OR §4, RN34 |
| RF-POR-06 | Alertar porta aberta além do tempo permitido para a sala | E | OR §4, RN35 |
| RF-POR-07 | Mostrar "estado desconhecido" (e não "fechada") quando o ESP32 estiver offline | E | OR §4 |
| RF-POR-08 | Detectar sensor com defeito (oscilando demais ou nunca mudando) | D | OR §4 |

## 8. Agendamento de aulas (RF-AGE)

| Código | Requisito | Prior. | Origem |
|---|---|:---:|---|
| RF-AGE-01 | Professor cadastra aula com: área, bloco, sala, disciplina, data, início, fim, temperatura desejada e recorrência | E | OR §6 |
| RF-AGE-02 | Professor edita e cancela **só os próprios** agendamentos (uma ocorrência ou a série inteira) | E | OR §7 |
| RF-AGE-03 | Professor consulta a disponibilidade das salas autorizadas para ele | E | OR §7 |
| RF-AGE-04 | O sistema **recusa** agendamento que conflita com outro na mesma sala | E | OR §6 |
| RF-AGE-05 | 15 min antes do início (configurável por sala): ligar o ar, definir a temperatura, liberar o acesso, atualizar o painel e registrar no histórico | E | OR §6, RF14 |
| RF-AGE-06 | No fim da aula: desligar o ar e bloquear o acesso, **a não ser que** outra aula comece em até 15 min na mesma sala ou a segurança tenha pedido para manter | E | OR §6, RF15 |
| RF-AGE-07 | Se a automação atrasar (servidor ou ESP32 fora do ar), executá-la assim que possível, **desde que a aula ainda não tenha acabado** | I | OR §10 |
| RF-AGE-08 | Alertar a segurança quando uma sala com aula estiver offline na hora da automação | E | OR §10 |
| RF-AGE-09 | Administrador cadastra feriados e dias sem aula, que suspendem as automações | I | OR §6 |
| RF-AGE-10 | Segurança pode "manter a sala ligada até HH:MM" ou "encerrar agora" | I | OR §7 |
| RF-AGE-11 | Cadastro de disciplinas (código e nome) | I | OR §9 |

## 9. Alertas (RF-ALE)

| Código | Requisito | Prior. | Origem |
|---|---|:---:|---|
| RF-ALE-01 | Gerar alertas de: porta aberta sem liberação, porta aberta demais, dispositivo offline, comando sem confirmação, automação não executada, sensor com defeito | E | OR §4, OR §5 |
| RF-ALE-02 | Mostrar os alertas abertos no painel, em destaque, para a segurança do escopo | E | OR §7 |
| RF-ALE-03 | A segurança **reconhece** o alerta (fica registrado quem e quando) | I | OR §7 |
| RF-ALE-04 | Encerrar o alerta sozinho quando a causa some (porta fechou, ESP32 voltou) | E | RN36 |
| RF-ALE-05 | Avisar por e-mail ou mensagem quando um alerta crítico ficar sem reconhecimento | D | OR §7 |

## 10. Histórico e auditoria (RF-HIS)

| Código | Requisito | Prior. | Origem |
|---|---|:---:|---|
| RF-HIS-01 | Registrar **todo comando manual** com usuário, data, hora, sala e resultado | E | OR §7 |
| RF-HIS-02 | Registrar toda automação da agenda | E | OR §6 |
| RF-HIS-03 | Registrar logins (com sucesso e com falha) | E | OR §9 |
| RF-HIS-04 | Registrar mudanças de cadastro e de permissão (antes e depois) | E | OR §7 |
| RF-HIS-05 | Consultar o histórico por sala, período, tipo de evento e usuário | E | OR §4, OR §5 |
| RF-HIS-06 | Guardar o histórico de temperatura (se houver sensor) | I | OR §9 |
| RF-HIS-07 | Exportar o histórico em CSV | D | — |

---

## 11. Quem pode fazer o quê (resumo)

| Funcionalidade | Professor | Segurança | Administrador | Sistema (agendador) |
|---|:---:|:---:|:---:|:---:|
| Ver painel das salas do escopo | ✅ só as das suas aulas | ✅ | ✅ | — |
| Cadastrar, editar e cancelar aula | ✅ só as próprias | ❌ | ✅ | — |
| Ligar e desligar o ar manualmente | ❌ | ✅ | ✅ | ✅ pela agenda |
| Mudar a temperatura | ✅ da própria aula, no cadastro | ✅ | ✅ | ✅ pela agenda |
| Liberar o acesso | ⚠️ só na janela da própria aula (D1) | ✅ | ✅ | ✅ pela agenda |
| Bloquear o acesso | ❌ | ✅ | ✅ | ✅ pela agenda |
| Ver estado da porta e histórico | ✅ das próprias salas na aula | ✅ | ✅ | — |
| Receber e reconhecer alertas | ❌ | ✅ | ✅ | — |
| Cadastrar áreas, salas e dispositivos | ❌ | ❌ | ✅ | — |
| Aprovar usuários e atribuir perfis | ❌ | ❌ | ✅ (nunca para si mesmo) | — |

A matriz completa, com cada permissão, está em [Autenticação e permissões](AUTENTICACAO_E_PERMISSOES.md#4-matriz-de-permissões).

---

[← Anterior: Contexto do projeto](CONTEXTO_DO_PROJETO.md) · [Próximo: Requisitos não funcionais →](REQUISITOS_NAO_FUNCIONAIS.md)
