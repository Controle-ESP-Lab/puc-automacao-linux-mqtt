# Requisitos não funcionais

[← Voltar para o início](README.md)

Requisito não funcional = **como o sistema deve ser** (seguro, rápido, confiável...). Sempre que possível, o requisito tem uma **meta que dá para medir**. As metas são **propostas** para o piloto e podem ser ajustadas na aprovação.

---

## 1. Segurança física (vem antes de todos os outros)

| Código | Requisito | Meta / como verificar |
|---|---|---|
| RNF-FIS-01 | O controle de acesso **nunca impede a saída** de pessoas, inclusive sem energia | Teste: com a fonte e o ESP32 desligados, a porta abre por dentro |
| RNF-FIS-02 | A fechadura **nunca fica energizada** além do pulso configurado | Pulso máximo de 1 s; o firmware desliga o relé mesmo se a conexão cair no meio do pulso |
| RNF-FIS-03 | Ao ligar ou reiniciar, o ESP32 deixa a porta **travada** e o relé **desligado** | Teste: 20 reinícios seguidos, nenhum pulso |
| RNF-FIS-04 | Nenhum comando antigo é executado depois de uma reconexão | Teste descrito em [Comunicação MQTT](COMUNICACAO_MQTT.md#8-comandos-antigos-e-duplicados) |
| RNF-FIS-05 | Seguir as normas de saídas de emergência aplicáveis (ABNT NBR 9077 e normas técnicas do Corpo de Bombeiros de Goiás) | Validação com a área de engenharia e segurança da universidade antes de qualquer instalação real |

## 2. Segurança da informação

| Código | Requisito | Meta / como verificar |
|---|---|---|
| RNF-SEG-01 | Toda comunicação fora do servidor é **criptografada** | Painel só em HTTPS; MQTT dos ESP32 só em TLS (porta 8883). Porta 1883 aberta só para o próprio servidor |
| RNF-SEG-02 | Senhas guardadas só como **hash Argon2id** | Nenhuma senha legível no banco, nos logs ou no código |
| RNF-SEG-03 | Cada ESP32 tem **credencial própria** e só acessa os tópicos dele (ACL) | Teste: um ESP32 tenta publicar no tópico de outra sala e é recusado |
| RNF-SEG-04 | Nenhum segredo (senha, chave, certificado privado) no repositório | Arquivo `.gitignore` e revisão antes de cada commit |
| RNF-SEG-05 | Toda permissão é conferida **no servidor**, nunca só escondendo o botão na tela | Teste: chamar a API direto com um perfil sem permissão retorna erro 403 |
| RNF-SEG-06 | Registro de auditoria que **não pode ser alterado** pela aplicação | O usuário do banco da aplicação só tem permissão de inserir e ler a tabela de auditoria |
| RNF-SEG-07 | Proteção contra força bruta no login | Bloqueio progressivo após 5 erros seguidos |

## 3. Desempenho

| Código | Requisito | Meta |
|---|---|---|
| RNF-DES-01 | Tempo entre confirmar "Liberar acesso" no painel e a fechadura destravar | **≤ 2 s** em 95 % dos casos (o mesmo do original, RNF02) |
| RNF-DES-02 | Tempo para uma mudança da porta (aberta/fechada) aparecer no painel | **≤ 2 s** |
| RNF-DES-03 | Tempo para o painel perceber que um ESP32 caiu | **≤ 90 s** (keepalive de 30 s + LWT) |
| RNF-DES-04 | Precisão da automação da agenda | Executada em até **60 s** depois do horário previsto |
| RNF-DES-05 | Carregamento do painel de uma área com 50 salas | **≤ 3 s** numa rede comum |

## 4. Disponibilidade e confiabilidade

| Código | Requisito | Meta |
|---|---|---|
| RNF-DIS-01 | Serviços sobem sozinhos depois de reiniciar o servidor | Mosquitto, PostgreSQL, backend e Nginx como serviços `systemd` habilitados |
| RNF-DIS-02 | ESP32 reconecta sozinho ao Wi-Fi e ao broker | Sem intervenção humana, com espera crescente entre tentativas |
| RNF-DIS-03 | O ESP32 continua seguro e útil sem o servidor | Comportamento definido em [Segurança e disponibilidade](SEGURANCA_E_DISPONIBILIDADE.md#6-o-que-acontece-quando-algo-cai) |
| RNF-DIS-04 | Backup diário do banco, com teste de restauração | Perda máxima aceitável (RPO): **24 h**. Tempo para voltar (RTO): **4 h** no piloto |
| RNF-DIS-05 | Disponibilidade do servidor no horário de aulas | Meta do piloto: **99 %** de segunda a sábado, das 7 h às 23 h |
| RNF-DIS-06 | Hora correta mesmo sem internet | Servidor NTP local (chrony) para os ESP32 |

## 5. Escalabilidade

| Código | Requisito | Meta |
|---|---|---|
| RNF-ESC-01 | Um servidor atende muitas salas | Projeto para **até 500 dispositivos** num servidor de 2 vCPU e 4 GB de RAM (o Mosquitto aguenta bem mais; o limite prático é o backend e o banco) |
| RNF-ESC-02 | Áreas, blocos, salas e dispositivos novos entram por cadastro | Nenhuma mudança de código ou de configuração do broker além de criar a credencial do dispositivo |
| RNF-ESC-03 | Tópicos MQTT organizados por hierarquia | Permite assinar "tudo de uma área" com um curinga (ver [MQTT](COMUNICACAO_MQTT.md)) |
| RNF-ESC-04 | Histórico cresce sem deixar o sistema lento | Índices por sala e data; política de retenção (ver [Banco de dados](BANCO_DE_DADOS.md#6-retenção-e-crescimento)) |

## 6. Usabilidade

| Código | Requisito | Meta |
|---|---|---|
| RNF-USA-01 | Funciona no navegador do celular e do computador, sem instalar aplicativo | Testado em Chrome (Android) e Safari (iPhone) |
| RNF-USA-02 | Tudo em português do Brasil, com textos simples | Revisão por alguém que não participou do projeto |
| RNF-USA-03 | Ações perigosas pedem confirmação | "Liberar acesso", "Bloquear", "Desligar ar", "Excluir" |
| RNF-USA-04 | Cores e ícones para o estado de cada sala | Verde = normal, amarelo = atenção, vermelho = alerta, cinza = offline. Sempre com texto junto (não só cor) |

## 7. Manutenção e evolução

| Código | Requisito | Meta |
|---|---|---|
| RNF-MAN-01 | Documentação para leigos, como no projeto original | Cada fase do roadmap entrega o seu guia passo a passo |
| RNF-MAN-02 | Mudanças no banco versionadas | Migrações com Alembic, nunca alterar tabela "na mão" em produção |
| RNF-MAN-03 | Firmware com versão | O ESP32 informa a versão no tópico `dispositivo/info` |
| RNF-MAN-04 | Logs do servidor consultáveis | `journalctl` por serviço; logs da aplicação em formato estruturado |
| RNF-MAN-05 | Atualização do firmware sem cabo (OTA) | Desejável, fase posterior |

## 8. Privacidade (LGPD)

| Código | Requisito | Meta |
|---|---|---|
| RNF-PRI-01 | Guardar só os dados pessoais necessários | Nome, login, e-mail institucional e perfil. Nada de CPF ou foto |
| RNF-PRI-02 | Prazo de guarda definido para logs de acesso e histórico | Proposta: 1 ano para histórico operacional, 2 anos para auditoria (a validar com a universidade) |
| RNF-PRI-03 | Só quem precisa vê o histórico de pessoas | Professor não vê o histórico de outros professores |

## 9. Compatibilidade com o projeto original

| Código | Requisito | Meta |
|---|---|---|
| RNF-COM-01 | O repositório original não é alterado | Nenhum commit, branch ou pull request no original |
| RNF-COM-02 | Reaproveitar o hardware já montado | Mesmos pinos: D4 (IR), D33 (relé), D27 (sensor) |
| RNF-COM-03 | O firmware original continua disponível para a apresentação | Quem quiser demonstrar a versão antiga grava o `.ino` original de novo |

---

[← Anterior: Requisitos funcionais](REQUISITOS_FUNCIONAIS.md) · [Próximo: Arquitetura do sistema →](ARQUITETURA_DO_SISTEMA.md)
