# ADR-012: Criptografia de campo para CPF e notas clínicas, com hash para busca

- **Status:** Accepted
- **Data:** 2022-05-04
- **Relates to:** [ADR-013](ADR-013-tenancy-unificado-com-tenant-id.md) — a ADR-013 declara `depends on` esta decisão: a unificação do banco só começaria com a criptografia de campo em produção

## Contexto e Problema

Com a avaliação de unificar os dados das clínicas numa base única (ver [ADR-013](ADR-013-tenancy-unificado-com-tenant-id.md)), Rafael e Helena consultaram a DPO, Paula Mendes, sobre a mudança. A resposta, por e-mail em 2022-05-03: a LGPD não proíbe a unificação, mas ela encerra a proteção que a separação física dava "de graça". Por isso, a DPO condicionou a unificação a proteções adicionais nos campos mais sensíveis.

## Opções Consideradas

- **Confiar apenas na criptografia em repouso do banco gerenciado (disco do RDS)** — rejeitada pela DPO: protege contra roubo de disco/backup, mas não contra acesso pela aplicação nem contra consultas — qualquer pessoa ou rotina com acesso ao banco, ou uma consulta mal escrita que traga registros de outra clínica, enxerga os dados em texto claro.
- **Criptografia em nível de campo, gravando já cifrado pela aplicação** — escolhida, para `cpf` e `notas_clinicas`.
- **Busca por CPF** — a DPO sugeriu guardar ao lado do CPF cifrado uma "impressão digital" (hash com chave) para a busca continuar funcionando; essa foi a solução adotada. Alternativas para o mecanismo de busca não estão registradas.

## Decisão

- `cpf` e `notas_clinicas` com o cast `encrypted` do Laravel (gravação cifrada pela aplicação, campo a campo).
- Coluna `cpf_hash` (HMAC-SHA256 com chave própria, `CPF_HASH_KEY`, separada do banco) para a busca de paciente por CPF; a busca compara o hash.
- Os dados existentes seriam convertidos em todos os schemas por um comando próprio (`pacientes:criptografar`, commit `1896d92d18c9b63f4c8b6fec23fa66b33cc26f59`).
- A unificação da base só começa depois que a criptografia estiver em produção e os dados existentes tiverem sido convertidos (item 4 do e-mail da DPO; condição repetida na ata de 2022-05-20).

Situação registrada na ata de 2022-05-20: "Os casts e o `cpf_hash` já estão em produção desde 17/05 (Rafael e Juliana). Falta confirmar que o comando de conversão rodou em todos os schemas sem pendência." A confirmação ficou com a Juliana, com prazo em 2022-05-27; nenhuma fonte registra que ela aconteceu (ver Needs Input).

## Consequências

### Positivas

- Quem olha a tabela diretamente vê texto embaralhado nos campos sensíveis; a busca por CPF continua funcionando sem expor o número.
- Os casts e o `cpf_hash` entraram em produção em 2022-05-17, antes do primeiro commit da unificação (`396964c118618412a1348f5e32f91c7936a3d59d`, 2022-06-07; ver [ADR-013](ADR-013-tenancy-unificado-com-tenant-id.md)).

### Negativas

- As chaves de criptografia (`APP_KEY` e `CPF_HASH_KEY`) passam a ser críticas: perder a chave perde o dado.
- O campo `cpf` virou `text` (migration de 2022-05-10) para comportar o texto cifrado, maior que o `varchar(14)` original.
- Dados legados exigiram um comando de conversão com verificação (idempotente, checa se o valor já está cifrado).

## Evidências

- Rastro `contexto/emails/2022-05-03-dpo-criptografia.md` (2022-05-03 e 2022-05-04): orientações da DPO e a resposta do Rafael "vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação".
- Commit `1be1d2263713a962e87f4fadc2d13e584cc94b6c` (2022-05-10): "feat: criptografia de cpf e notas clínicas" — casts nos models e a migration `database/migrations/tenant/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php` (movida para `database/migrations/` no commit `08fab1a32bdad056719035be7f9ff32346cc3092`).
- Commit `98ff77d5258c648f8b977eb64405bfd9fa09739f` (2022-05-12): "feat: busca de paciente por cpf com hash" — `app/Criptografia/HashCpf.php` e a migration `database/migrations/tenant/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php` (movida no mesmo commit `08fab1a32bdad056719035be7f9ff32346cc3092`).
- Commit `1896d92d18c9b63f4c8b6fec23fa66b33cc26f59` (2022-05-17): "chore: comando para criptografar dados existentes" — `app/Console/Commands/CriptografarDadosPacientes.php`.
- Commit `0b019dedcf2340e775915175c5a0a1acc6f916c3` (2022-05-24): "test: criptografia de campos e busca por cpf" — `tests/Feature/CriptografiaTest.php` e `tests/Unit/HashCpfTest.php`.
- Arquivos no HEAD: `app/Models/Paciente.php` (cast `encrypted` em `cpf`), `app/Models/Agendamento.php` (cast `encrypted` em `notas_clinicas`), `app/Criptografia/HashCpf.php` (HMAC-SHA256 com `config('app.cpf_hash_key')`), `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.
- Rastro `contexto/atas/2022-05-20-reuniao-tenancy.md`: a condição "A unificação só começa depois que estiver em produção a criptografia de campos pedida pela DPO", o registro de que os casts e o `cpf_hash` estavam em produção desde 17/05, a conversão pendente e a ação "Avisar a Paula para atualizar o RIPD".
- Commit `d7a7363703c26481dc6652e7f883da19e99aa850` (2022-08-09): "chore: remove comandos de migração já executados" — remove `app/Console/Commands/UnificarSchemas.php` e `app/Console/Commands/MigrarAnexosParaS3.php`, mas mantém `app/Console/Commands/CriptografarDadosPacientes.php`, que o commit `827b1b71a4f067c7df7db0d2d6683b90d9a07422` (2022-06-28) tinha reescrito para o schema único.

## Needs Input

- Nenhuma fonte confirma que o `pacientes:criptografar` rodou em todos os schemas, sem pendência, antes da janela de migração de 2022-06-25: na ata de 2022-05-20 essa confirmação estava pendente (Juliana, até 2022-05-27), e a DPO recomendou unificar só depois de os dados existentes estarem convertidos. O histórico não resolve a dúvida: o comando foi reescrito para o schema único (`827b1b71a4f067c7df7db0d2d6683b90d9a07422`) e não saiu junto com os "comandos de migração já executados" (`d7a7363703c26481dc6652e7f883da19e99aa850`).
- Não há registro de que a Paula tenha sido avisada nem de que o RIPD tenha sido atualizado (ação do Rafael na ata de 2022-05-20, "após a data definida").
- As alternativas ao hash HMAC para a busca por CPF não estão registradas: a sugestão da DPO foi adotada sem discussão registrada de outras opções.
