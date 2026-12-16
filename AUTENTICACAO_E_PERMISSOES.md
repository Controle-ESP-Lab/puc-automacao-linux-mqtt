# Autenticação e permissões

[← Voltar para o início](README.md)

**Autenticação** = provar quem você é (login e senha). **Autorização** = o que você pode fazer depois de entrar. A proposta usa **RBAC** (*Role-Based Access Control*): o que cada pessoa pode fazer depende do **perfil** dela e do **escopo** (qual parte da universidade).

---

## 1. Perfis

| Perfil | Quem é | Resumo |
|---|---|---|
| **Professor** | Docente autorizado | Agenda as próprias aulas e acompanha as salas dessas aulas |
| **Segurança** | Profissional da segurança da universidade | Monitora, recebe alertas, libera e bloqueia acessos, intervém manualmente |
| **Administrador** | Pessoa da TI ou da coordenação responsável pelo sistema | Cadastra estrutura, dispositivos e usuários; aprova cadastros; atribui perfis |
| *Sistema* | O agendador (não é uma pessoa) | Executa as automações da agenda. Aparece no histórico como "AUTOMÁTICO" |

**Comparação com o original:** o perfil "Segurança" do original era o **administrador de tudo** (login fixo no código). Na proposta, a **administração** (cadastros e permissões) fica separada da **operação** (segurança), para que ninguém concentre todos os poderes sem necessidade. Uma mesma pessoa pode ter os dois perfis, se a universidade quiser.

Uma pessoa pode ter **mais de um perfil**, cada um com o seu escopo. Exemplo: professor na Área 3 e também administrador da Área 3.

---

## 2. Escopo

Todo perfil é dado **com um escopo**, que segue a hierarquia:

| Escopo | Exemplo | Vale para |
|---|---|---|
| Universidade | — | Tudo |
| Campus | Campus 1 | Todas as áreas do campus |
| Área | Área 3 | Todos os blocos e salas da Área 3 |
| Bloco | Área 3 / Bloco A | Todas as salas do bloco |
| Sala | Área 3 / Bloco A / Sala 101 | Só essa sala |

Exemplos de atribuição:

| Pessoa | Perfil | Escopo |
|---|---|---|
| Segurança da portaria da Área 3 | Segurança | Área 3 |
| Central de monitoramento | Segurança | Campus 1 |
| Professora de Cálculo | Professor | Área 3 / Bloco A (pode agendar em qualquer sala do bloco) |
| Professor de laboratório | Professor | Área 1 / Bloco C / Sala 12 (só o laboratório) |
| Equipe de TI do projeto | Administrador | Universidade |

---

## 3. Permissões

Cada perfil é um **conjunto de permissões**. As permissões têm nomes curtos, usados no código:

| Permissão | O que libera |
|---|---|
| `painel.ver` | Ver o painel das salas do escopo |
| `historico.ver` | Ver o histórico de eventos |
| `agenda.ver` | Ver a agenda e a disponibilidade das salas |
| `agenda.criar_propria` | Criar, editar e cancelar **as próprias** aulas |
| `agenda.gerenciar` | Criar, editar e cancelar **qualquer** aula |
| `ar.comandar` | Ligar, desligar e mudar a temperatura manualmente |
| `acesso.liberar` | Liberar o acesso (pulso + janela manual) |
| `acesso.liberar_na_aula` | Liberar o acesso **só durante a janela da própria aula** (D1) |
| `acesso.bloquear` | Bloquear o acesso (fechar a janela) |
| `sala.manter_ligada` | Adiar o encerramento automático |
| `alerta.ver` | Ver alertas |
| `alerta.reconhecer` | Reconhecer alertas |
| `estrutura.gerenciar` | Cadastrar campus, áreas, blocos e salas |
| `dispositivo.gerenciar` | Registrar, mover e revogar dispositivos |
| `usuario.gerenciar` | Cadastrar, aprovar, editar e desativar usuários |
| `perfil.atribuir` | Dar e tirar perfis de **outros** usuários |
| `auditoria.ver` | Ver a auditoria completa (inclusive logins e mudanças de permissão) |

---

## 4. Matriz de permissões

| Permissão | Professor | Segurança | Administrador |
|---|:---:|:---:|:---:|
| `painel.ver` | ⚠️ só salas das próprias aulas | ✅ | ✅ |
| `historico.ver` | ⚠️ só das próprias aulas | ✅ | ✅ |
| `agenda.ver` | ✅ (ocupação sem nomes de outros) | ✅ | ✅ |
| `agenda.criar_propria` | ✅ | ❌ | ✅ |
| `agenda.gerenciar` | ❌ | ❌ | ✅ |
| `ar.comandar` | ❌ (escolhe a temperatura no agendamento) | ✅ | ✅ |
| `acesso.liberar` | ❌ | ✅ | ✅ |
| `acesso.liberar_na_aula` | ⚠️ **a decidir (D1)** | — | — |
| `acesso.bloquear` | ❌ | ✅ | ✅ |
| `sala.manter_ligada` | ❌ | ✅ | ✅ |
| `alerta.ver` | ❌ | ✅ | ✅ |
| `alerta.reconhecer` | ❌ | ✅ | ✅ |
| `estrutura.gerenciar` | ❌ | ❌ | ✅ |
| `dispositivo.gerenciar` | ❌ | ❌ | ✅ |
| `usuario.gerenciar` | ❌ | ❌ | ✅ |
| `perfil.atribuir` | ❌ | ❌ | ✅ (nunca para si mesmo) |
| `auditoria.ver` | ❌ | ⚠️ só comandos e eventos de portas | ✅ |

Tudo sempre **dentro do escopo**: um segurança da Área 3 com `acesso.liberar` não libera uma sala da Área 1.

---

## 5. Cadastro e aprovação de usuários

```mermaid
flowchart TD
    A(["Professor acessa o painel"]) --> B["Solicitar cadastro:<br/>nome, e-mail institucional, senha"]
    B --> C["Conta criada como PENDENTE<br/>(não consegue fazer nada)"]
    C --> D["Administrador vê a solicitação"]
    D --> E{"Aprova?"}
    E -- Não --> F["Conta RECUSADA<br/>(fica no histórico)"]
    E -- Sim --> G["Administrador escolhe<br/>perfil + escopo"]
    G --> H["Conta ATIVA"]
    H --> I(["Professor entra e<br/>vê só o seu escopo"])
    H -. "desligamento, licença" .-> J["Conta DESATIVADA<br/>(sessões encerradas, histórico mantido)"]
    J -. "retorno" .-> H
```

| Situação da conta | Pode entrar? | Observação |
|---|:---:|---|
| Pendente | ❌ | Aguardando aprovação |
| Ativa | ✅ | — |
| Bloqueada temporariamente | ❌ | Muitas senhas erradas; libera sozinha depois de um tempo |
| Desativada | ❌ | Equivale ao "bloquear" do original: o cadastro e o histórico continuam |
| Recusada | ❌ | Solicitação negada |

- Seguranças e administradores **não** se cadastram sozinhos: são criados por um administrador.
- Usuários **nunca são apagados** de verdade, porque o histórico e a auditoria apontam para eles. "Excluir" = desativar.
- Professores só podem se cadastrar com **e-mail do domínio institucional** (regra configurável).

---

## 6. Ninguém dá poderes a si mesmo

| Regra | Como é garantida |
|---|---|
| Ninguém altera os **próprios** perfis ou escopos | O backend recusa quando `usuario_alvo == usuario_logado`, mesmo para administrador |
| Só quem tem `perfil.atribuir` dá perfis, e só **dentro do próprio escopo** | Um administrador da Área 3 não cria um administrador da universidade |
| Dar o perfil **Administrador** exige **confirmação de um segundo administrador** | A atribuição fica "aguardando segunda aprovação" (regra dos dois responsáveis) |
| Sempre existe pelo menos **um administrador da universidade ativo** | O backend impede desativar o último |
| Toda mudança de perfil vai para a **auditoria**, com antes e depois | Tabela de auditoria só aceita inserir (ver [Banco de dados](BANCO_DE_DADOS.md)) |
| A tela esconde o que a pessoa não pode, **mas quem decide é o servidor** | Cada rota da API confere a permissão, igual o `exigir()` do original faz com o 403 (RN04) |

O **primeiro administrador** é criado na instalação, por um comando no servidor (ex.: `puc-admin criar-admin`), e não por uma senha fixa no código, como era no original.

---

## 7. Senhas

| Item | Proposta | Original (para comparar) |
|---|---|---|
| Como é guardada | **Argon2id** (com "sal" aleatório por senha) | SHA-256 de `login:senha` |
| Tamanho | **Mínimo 10** caracteres, máximo 128 | 4 a 20 |
| Senhas fracas | Recusar as mais comuns ("1234567890", "puc12345"...) e senhas iguais ao login | — |
| Esqueceu a senha | Link de redefinição por e-mail (válido por 30 min, uso único) ou redefinição pelo administrador | Excluir e cadastrar de novo |
| Tentativas erradas | Depois de **5 erros**, espera crescente (1 min, 5 min, 15 min...) e registro na auditoria | — |
| Segundo fator | **Recomendado** para Administrador e Segurança: código de 6 dígitos de um app autenticador (TOTP) | — |

> **Por que Argon2id e não SHA-256?** O SHA-256 foi feito para ser **rápido**, o que ajuda quem tenta adivinhar senhas (bilhões de tentativas por segundo numa placa de vídeo). O Argon2id foi feito para ser **lento e gastar memória** de propósito, tornando a adivinhação muito mais cara. No ESP32 do original, SHA-256 era o possível; no servidor, dá para fazer o certo.

---

## 8. Sessões

| Item | Proposta |
|---|---|
| Como o navegador fica logado | Cookie de sessão com `HttpOnly`, `Secure` e `SameSite=Strict` (o JavaScript não lê o cookie, ele só vai por HTTPS e não é enviado por outros sites) |
| Onde a sessão fica | No servidor (tabela de sessões). Assim dá para **encerrar** a sessão de alguém na hora |
| Duração | Expira depois de **30 min sem uso** ou **12 h** no total (um turno da segurança) |
| Proteção contra CSRF | `SameSite=Strict` + token anti-CSRF nos pedidos que mudam algo |
| Desativar usuário | Encerra **todas** as sessões dele imediatamente |
| Trocar a senha | Encerra as outras sessões |
| Sair | Apaga a sessão no servidor |

> O original usa **HTTP Basic**, em que o navegador manda usuário e senha em **todo** pedido, sem criptografia. Para uma apresentação com rede própria isso foi adequado; num sistema real, sessão + HTTPS é o padrão.

---

## 9. Como a permissão é conferida

```mermaid
flowchart TD
    A(["Pedido chega na API"]) --> B{"Tem sessão<br/>válida?"}
    B -- Não --> E401["401: faça login"]
    B -- Sim --> C{"Conta<br/>ativa?"}
    C -- Não --> E401
    C -- Sim --> D{"Algum perfil do usuário<br/>tem a permissão pedida?"}
    D -- Não --> E403["403: sem permissão<br/>(registrado)"]
    D -- Sim --> F{"A sala/área do pedido<br/>está no escopo desse perfil?"}
    F -- Não --> E403
    F -- Sim --> G{"Regra extra?<br/>ex.: só na janela da própria aula,<br/>não pode alterar a si mesmo"}
    G -- "Não atende" --> E403
    G -- Atende --> H["Executa e registra<br/>na auditoria"]
```

Esboço no backend (ilustrativo):

```python
# Ilustrativo: cada rota declara a permissão e a sala afetada
@router.post("/salas/{sala_id}/acesso/liberar")
async def liberar_acesso(sala_id: int, pedido: PedidoLiberacao,
                         usuario = Depends(usuario_logado)):
    exigir(usuario, "acesso.liberar", sala_id=sala_id)        # 403 se não puder
    if fora_de_aula(sala_id) and not pedido.motivo:
        raise HTTPException(400, "Informe o motivo da liberação fora do horário de aula")
    comando = await comandos.pulso_fechadura(sala_id, usuario, pedido.motivo)
    return {"comando_id": comando.id, "status": comando.status}
```

---

## 10. Registro dos comandos manuais

**Todo comando manual** gera um registro com:

| Campo | Exemplo |
|---|---|
| Quem | Fulano de Tal (login `fulano.tal`, perfil Segurança, escopo Área 3) |
| Quando | 24/02/2027 21:14:03 (horário do servidor) |
| Onde | Campus 1 / Área 3 / Bloco A / Sala 101 / `esp-3c71bf` |
| O quê | `acesso.pulso` |
| Motivo | "Professor esqueceu material" (obrigatório fora de aula) |
| De onde | IP e navegador |
| Resultado | Executado às 21:14:04 (ou recusado, sem resposta) |

Também ficam registrados: logins (com sucesso e com falha), mudanças de cadastro, de perfil e de configuração, criação e cancelamento de aulas, e reconhecimento de alertas.

---

## 11. Login institucional (futuro)

Se a TI da universidade oferecer um login único (SSO, por OpenID Connect ou SAML), o sistema pode usar o **login da universidade** no lugar da senha própria. Isso evita mais uma senha para os professores e desativa o acesso automaticamente quando a pessoa sai da instituição. Os **perfis e escopos** continuam sendo dados dentro do sistema. Fica como evolução, dependendo da TI.

---

## 12. Identidade dos dispositivos

ESP32 **não são usuários** do painel. Eles têm uma identidade separada, só no broker MQTT:

| Item | Pessoas | Dispositivos |
|---|---|---|
| Onde autentica | Backend (painel) | Mosquitto (MQTT) |
| Credencial | Login + senha (+ segundo fator) | Identificador + senha própria (evolução: certificado) |
| Permissões | Perfis + escopo (RBAC) | ACL por tópico |
| Revogação | Desativar a conta | Apagar o usuário no broker e marcar o dispositivo como revogado |

Detalhes em [Comunicação MQTT](COMUNICACAO_MQTT.md#10-segurança-da-comunicação).

---

[← Anterior: Sistema de agendamento](SISTEMA_DE_AGENDAMENTO.md) · [Próximo: Banco de dados →](BANCO_DE_DADOS.md)
