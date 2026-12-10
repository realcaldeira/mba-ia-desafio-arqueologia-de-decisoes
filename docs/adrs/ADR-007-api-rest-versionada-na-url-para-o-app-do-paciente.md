# ADR-007: API REST versionada na URL (`/api/v1`) para o app do paciente

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relates to:** [ADR-001](ADR-001-monolito-laravel-com-telas-blade.md) — a API mora no mesmo monólito do painel Blade; e [ADR-008](ADR-008-autenticacao-da-api-com-sanctum.md) — a autenticação desta API, decidida na mesma conversa

## Contexto e Problema

Em 2021-02-17, Rafael e Beatriz fecharam o escopo da primeira versão do app do paciente: "ver horários livres, marcar, ver os agendamentos e cancelar". Tudo o que existia era o painel em Blade (Beatriz: "vou precisar de uma API. hoje tudo é Blade, né?"; Rafael: "tudo blade. a api mora no mesmo monolito, em routes/api.php"). Um app de loja não pode ser forçado a atualizar, então o contrato da API não poderia quebrar.

## Opções Consideradas

- **REST com a versão na URL (`/api/v1/...`)** — escolhida. Proposta da Beatriz: "app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada" e "se mudar muito, vira /api/v2 e a v1 continua viva até o pessoal atualizar". Sobre a URL: "na URL é mais fácil de enxergar no log e de rotear. e no app é só a base url". Rafael: "vai de URL. simples".
- **Versão no header** — levantada pelo Marcos (versão no header não seria mais "correto"?). A Beatriz concordou que "até seria", mas a URL venceu pela visibilidade no log, pelo roteamento e pela simplicidade no app.

## Decisão

API REST dentro do mesmo monólito (`routes/api.php`), com a versão na URL: `/api/v1/...`. O contrato da v1 não quebra; uma mudança grande vira `/api/v2`, com a v1 viva até os apps instalados serem atualizados. A autenticação desta API é a [ADR-008](ADR-008-autenticacao-da-api-com-sanctum.md).

## Consequências

### Positivas

- `/api/v1` em produção em 2021-03-24 (Slack: "/api/v1 em produção. app enviado pras lojas").
- O contrato se manteve: no upgrade para o Laravel 10, "a api não mudou nada pra fora" (Slack 2023-07-05), e o app 3.0 "continua usando /api/v1, não precisou de v2" (Slack 2023-08-01).

### Negativas

- Compromisso de manter a v1 viva enquanto houver app antigo instalado: uma mudança incompatível exige uma `/api/v2` em paralelo.
- A API compartilha o deploy do monólito: no incidente de 2022-04-12, o mesmo deploy deu erro 500 no painel e em `GET /api/v1/agendamentos` para as clínicas não migradas (`docs/postmortems/2022-04-12-deploy-travado.md`, seção "Impacto").

## Evidências

- Rastro `contexto/slack/arquitetura.md` (2021-02-17, 10:00 a 10:16): escopo do app, API no monólito, versão na URL × header, e o fechamento "REST, /api/v1, Sanctum com um token por dispositivo" (10:30).
- Rastro `contexto/slack/arquitetura.md` (2021-03-24, 2023-07-05 e 2023-08-01): v1 em produção e contrato mantido.
- Commit `e75f6080ff8b83a1ecdb9754a02260f4eaa3c467` (2021-03-04): "feat(api): login do paciente por token" — cria o grupo `Route::prefix('v1')` em `routes/api.php` e `app/Http/Controllers/Api/V1/AuthController.php`.
- Commit `c1f87bc` (2021-03-09): "feat(api): horários livres do profissional" — cria `app/Http/Controllers/Api/V1/HorarioController.php`.
- Commit `5d1b376` (2021-03-11): "feat(api): agendamentos do paciente" — cria `app/Http/Controllers/Api/V1/AgendamentoController.php`.
- Commit `4f09b9cc92ba4f9a98cd5bb7c585511f180a7934` (2021-03-23): "test(api): endpoints da v1" — `tests/Feature/Api/AgendamentosTest.php`.
- Arquivos no HEAD: `routes/api.php` (prefixo `v1`), `app/Http/Controllers/Api/V1/AuthController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`.

## Needs Input

- O `docs/ARQUITETURA.md` de 2019 planejava "App do paciente em React Native, consumindo uma API GraphQL". Nenhuma fonte explica por que o GraphQL foi abandonado em favor do REST: a discussão de 2021-02-17 já começa com REST como proposta, sem menção ao plano de 2019. Faltaria a conversa de quando e por que o plano de GraphQL caiu.
