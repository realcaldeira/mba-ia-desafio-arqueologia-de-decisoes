# ADR-006: API REST v1 com Sanctum para o app do paciente

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relates to:** [ADR-001](ADR-001-monolito-laravel-com-telas-blade.md) — a API mora no mesmo monólito do painel Blade
- **Amended by:** [ADR-011](ADR-011-tenancy-unificado-com-tenant-id.md) — em 2022, a identificação da clínica na API deixou de usar o header `X-Clinica` e passou a usar o dono do token

## Contexto e Problema

Em fevereiro de 2021, Rafael e Beatriz fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Tudo o que existia era o painel em Blade. A Beatriz precisava de uma API. App de loja não dá para forçar atualização — pacientes ficam meses com a versão velha instalada — então o contrato da API não poderia quebrar.

## Opções Consideradas

- **Versão na URL (`/api/v1/...`)** — escolhida. Mais fácil de enxergar no log e de rotear; no app é só a base URL. Se mudar muito, vira `/api/v2` e a v1 continua viva até o pessoal atualizar.
- **Versão no header** — considerada ("mais correto"), mas a URL venceu pela visibilidade e pelo roteamento.
- **Autenticação com JWT (o pacote do Tymon que a Beatriz usava no emprego anterior)** — rejeitada. JWT stateless é chato de revogar: paciente perde o celular ou a clínica bloqueia o paciente — como derruba o token? Blacklist no cache ou token curto com refresh seria reinventar sessão em cima de JWT.
- **Sanctum** — escolhida. Token opaco guardado no banco; revogar é apagar a linha; pacote oficial do Laravel, menos uma dependência de terceiro. Um token por dispositivo.

## Decisão

REST com a versão na URL, dentro do mesmo monólito (`routes/api.php`): `/api/v1/...`. Autenticação com Laravel Sanctum, um token por dispositivo. Na época, o app mandava o slug da clínica no login e no header `X-Clinica`, e o middleware ajustava o `search_path` antes do Sanctum (mecanismo do schema por clínica — ver [ADR-002](ADR-002-isolamento-por-schema-de-clinica-no-postgres.md) e [ADR-011](ADR-011-tenancy-unificado-com-tenant-id.md)).

## Consequências

### Positivas

- `/api/v1` em produção em 2021-03-24 (Slack) e o app 3.0 (2023) continuou usando a v1 sem precisar de v2 (Slack 2023-08-01).
- Contrato estável para o app; revogação de token trivial (apagar a linha de `personal_access_tokens`).

### Negativas

- API e painel no mesmo deploy: evolução acoplada (consequência do monólito, ver [ADR-001](ADR-001-monolito-laravel-com-telas-blade.md)).
- A identificação da clínica pelo header `X-Clinica` durou até 2022, quando passou a ser feita pelo dono do token (commit `9356b121db7b7a40b395f9a8108f1ccced9e6bb0`, 2022-07-12); o login continua recebendo o slug da clínica (`app/Http/Controllers/Api/V1/AuthController.php` no HEAD).

## Evidências

- Rastro `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18): discussão de versão na URL vs header, JWT vs Sanctum, e o fechamento "REST, /api/v1, Sanctum com um token por dispositivo".
- Commit `4381c6bdf5612e4cd1f7d14a301e9133456816bc` (2021-03-02): "feat(api): instala sanctum" — `config/sanctum.php` e a migration `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- Commit `e75f6080ff8b83a1ecdb9754a02260f4eaa3c467` (2021-03-04): "feat(api): login do paciente por token" — cria `app/Http/Controllers/Api/V1/AuthController.php`.
- Commit `4f09b9cc92ba4f9a98cd5bb7c585511f180a7934` (2021-03-23): "test(api): endpoints da v1" — `tests/Feature/Api/AgendamentosTest.php`.
- Arquivos no HEAD: `routes/api.php` (prefixo `v1`), `app/Http/Controllers/Api/V1/AuthController.php`, `config/sanctum.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.

## Needs Input

- O `docs/ARQUITETURA.md` de 2019 planejava "App do paciente em React Native, consumindo uma API GraphQL". Nenhuma fonte explica por que o GraphQL foi abandonado em favor do REST: a discussão de 2021-02-17 já começa com REST como proposta, sem menção ao plano de 2019. Faltaria a ata/thread de quando e por que o plano de GraphQL caiu.
