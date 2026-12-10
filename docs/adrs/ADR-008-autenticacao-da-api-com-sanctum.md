# ADR-008: Autenticação da API do paciente com Laravel Sanctum (token opaco por dispositivo)

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relates to:** [ADR-007](ADR-007-api-rest-versionada-na-url-para-o-app-do-paciente.md) — autentica a API v1, decidida na mesma conversa
- **Amended by:** [ADR-013](ADR-013-tenancy-unificado-com-tenant-id.md) — em 2022 os tokens foram para o schema único e a clínica passou a ser identificada pelo dono do token, sem o header `X-Clinica`

## Contexto e Problema

A API do app do paciente (ver [ADR-007](ADR-007-api-rest-versionada-na-url-para-o-app-do-paciente.md)) precisava autenticar pacientes, que até então não acessavam o sistema. A Juliana levantou o requisito que pesou na escolha: "paciente perde o celular, clínica bloqueia o paciente, como derruba o token?".

## Opções Consideradas

- **JWT com o pacote `jwt-auth` do Tymon** — proposta da Beatriz, "que eu usava no meu emprego anterior". Rejeitada. Juliana: "jwt stateless é chato de revogar". As saídas da Beatriz ("blacklist no cache, ou token curto com refresh") foram descartadas pelo Rafael: "aí a gente reinventa sessão em cima de jwt".
- **Laravel Sanctum** — escolhida. Rafael: "o Sanctum resolve: token opaco guardado no banco, revogar é apagar a linha". Beatriz: "é oficial do laravel, menos uma dependência de terceiro. topo Sanctum".

## Decisão

- Autenticação da API com Laravel Sanctum: token opaco guardado no banco (`personal_access_tokens`), "um token por dispositivo" (Slack 2021-02-17 10:30).
- Login do paciente por e-mail, senha e clínica em `POST /api/v1/auth/token`.
- Na época do schema por clínica ([ADR-002](ADR-002-isolamento-por-schema-de-clinica-no-postgres.md)), a tabela de tokens ficou no schema da clínica. Rafael (2021-02-18): "o app manda o slug da clínica no login e no header X-Clinica, e o middleware ajusta o search_path antes do sanctum".

## Consequências

### Positivas

- Revogar o acesso de um paciente é apagar a linha do token em `personal_access_tokens`.
- Pacote oficial do framework, sem dependência de terceiro para a autenticação.

### Negativas

- O paciente passou a ter senha própria para o app: migration `database/migrations/tenant/2021_03_04_111500_add_senha_to_pacientes_table.php` (commit `e75f6080ff8b83a1ecdb9754a02260f4eaa3c467`) e senha definida na ficha do paciente pelo painel (commit `7e10085`, 2021-04-20).
- Com o schema por clínica, o paciente loga "antes de a gente saber a clínica" (Beatriz, 2021-02-18): o app precisou mandar o slug no login e no header `X-Clinica`. Esse mecanismo durou até 2022, quando a clínica passou a vir do dono do token (commit `9356b121db7b7a40b395f9a8108f1ccced9e6bb0`, 2022-07-12; ver [ADR-013](ADR-013-tenancy-unificado-com-tenant-id.md)). O login continua recebendo o slug da clínica (`app/Http/Controllers/Api/V1/AuthController.php` no HEAD).

## Evidências

- Rastro `contexto/slack/arquitetura.md` (2021-02-17, 10:20 a 10:30, e 2021-02-18): JWT × Sanctum, o fechamento "REST, /api/v1, Sanctum com um token por dispositivo" e onde ficaria a tabela de tokens.
- Commit `4381c6bdf5612e4cd1f7d14a301e9133456816bc` (2021-03-02): "feat(api): instala sanctum" — `config/sanctum.php` e a migration `database/migrations/tenant/2019_12_14_000001_create_personal_access_tokens_table.php`, movida para `database/migrations/` no commit `08fab1a32bdad056719035be7f9ff32346cc3092` (2022-06-09).
- Commit `e75f6080ff8b83a1ecdb9754a02260f4eaa3c467` (2021-03-04): "feat(api): login do paciente por token" — cria `app/Http/Controllers/Api/V1/AuthController.php`, põe `HasApiTokens` em `app/Models/Paciente.php` e faz o `app/Http/Middleware/DefinirSchemaTenant.php` ler o header `X-Clinica`.
- Commit `9356b121db7b7a40b395f9a8108f1ccced9e6bb0` (2022-07-12): "fix(api): tenant identificado pelo dono do token" — remove `app/Http/Middleware/IdentificarTenantPorCabecalho.php`.
- Arquivos no HEAD: `config/sanctum.php`, `app/Models/Paciente.php` (`HasApiTokens`), `app/Http/Controllers/Api/V1/AuthController.php`, `routes/api.php` (`auth:sanctum`), `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.

## Needs Input

- Nada relevante sobre a escolha: as alternativas e os motivos estão na conversa do Slack de 2021-02-17.
