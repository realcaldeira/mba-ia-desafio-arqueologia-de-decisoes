# ADR-010: Criptografia de campo para CPF e notas clínicas, com hash para busca

- **Status:** Accepted
- **Data:** 2022-05-04
- **Relates to:** [ADR-011](ADR-011-tenancy-unificado-com-tenant-id.md) — a ADR-011 declara `depends on` esta decisão: a unificação do banco só começou depois da criptografia estar em produção

## Contexto e Problema

Com a avaliação de unificar os dados das clínicas numa base única (ver [ADR-011](ADR-011-tenancy-unificado-com-tenant-id.md)), Rafael e Helena consultaram a DPO, Paula Mendes, sobre a mudança. A resposta, por e-mail em 2022-05-03: a LGPD não proíbe a unificação, mas ela encerra a proteção que a separação física dava "de graça". Por isso, a DPO condicionou a unificação a proteções adicionais nos campos mais sensíveis.

## Opções Consideradas

- **Confiar apenas na criptografia em repouso do banco gerenciado (disco do RDS)** — rejeitada pela DPO: protege contra roubo de disco/backup, mas não contra acesso pela aplicação nem contra consultas — qualquer pessoa ou rotina com acesso ao banco, ou uma consulta mal escrita que traga registros de outra clínica, enxerga os dados em texto claro.
- **Criptografia em nível de campo, gravando já cifrado pela aplicação** — escolhida, para `cpf` e `notas_clinicas`.
- **Busca por CPF** — a DPO sugeriu guardar ao lado do CPF cifrado uma "impressão digital" (hash com chave) para a busca continuar funcionando; essa foi a solução adotada. Alternativas para o mecanismo de busca não estão registradas.

## Decisão

- `cpf` e `notas_clinicas` com o cast `encrypted` do Laravel (gravação cifrada pela aplicação, campo a campo).
- Coluna `cpf_hash` (HMAC-SHA256 com chave própria, `CPF_HASH_KEY`, separada do banco) para a busca de paciente por CPF; a busca compara o hash.
- Dados existentes convertidos em todos os schemas, por comando próprio (`pacientes:criptografar`).
- A unificação da base só acontece depois que isso estiver em produção (condição registrada na ata de 2022-05-20 e cumprida: os casts e o `cpf_hash` estavam em produção desde 2022-05-17).

## Consequências

### Positivas

- Quem olha a tabela diretamente vê texto embaralhado nos campos sensíveis; a busca por CPF continua funcionando sem expor o número.
- Condição da DPO cumprida antes da unificação (ver [ADR-011](ADR-011-tenancy-unificado-com-tenant-id.md)).

### Negativas

- As chaves de criptografia (`APP_KEY` e `CPF_HASH_KEY`) passam a ser críticas: perder a chave perde o dado.
- O campo `cpf` virou `text` (migration de 2022-05-10) para comportar o texto cifrado, maior que o `varchar(14)` original.
- Dados legados exigiram um comando de conversão com verificação (idempotente, checa se o valor já está cifrado).

## Evidências

- Rastro `contexto/emails/2022-05-03-dpo-criptografia.md` (2022-05-03 e 2022-05-04): orientações da DPO e a resposta do Rafael "vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação".
- Commit `1be1d2263713a962e87f4fadc2d13e584cc94b6c` (2022-05-10): "feat: criptografia de cpf e notas clínicas" — casts nos models e a migration `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`.
- Commit `98ff77d5258c648f8b977eb64405bfd9fa09739f` (2022-05-12): "feat: busca de paciente por cpf com hash" — `app/Criptografia/HashCpf.php` e a migration `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.
- Commit `1896d92d18c9b63f4c8b6fec23fa66b33cc26f59` (2022-05-17): "chore: comando para criptografar dados existentes" — `app/Console/Commands/CriptografarDadosPacientes.php`.
- Commit `0b019dedcf2340e775915175c5a0a1acc6f916c3` (2022-05-24): "test: criptografia de campos e busca por cpf" — `tests/Feature/CriptografiaTest.php` e `tests/Unit/HashCpfTest.php`.
- Arquivos no HEAD: `app/Models/Paciente.php` (cast `encrypted` em `cpf`), `app/Models/Agendamento.php` (cast `encrypted` em `notas_clinicas`), `app/Criptografia/HashCpf.php` (HMAC-SHA256 com `config('app.cpf_hash_key')`), `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.
- Rastro `contexto/atas/2022-05-20-reuniao-tenancy.md`: a condição "A unificação só começa depois que estiver em produção a criptografia" e o registro de que os casts e o `cpf_hash` estavam em produção desde 17/05.

## Needs Input

- As alternativas ao hash HMAC para a busca por CPF (por exemplo, busca com chave derivada de tokenização) não estão registradas: a sugestão da DPO foi adotada sem discussão registrada de outras opções.
