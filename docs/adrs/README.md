# ADRs da Horalis — índice

Decisões arquiteturais da Horalis reconstruídas a partir do código, do histórico do git e dos rastros em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`. Cada ADR registra uma decisão, as opções, as consequências e as evidências (commits, arquivos e rastros). O que as fontes não respondem está marcado como **Needs Input** dentro da ADR; onde as fontes divergem, a ADR registra a divergência e a fonte adotada.

Formato: MADR, com títulos de seção em português. Status usados: `Accepted` (vigente) e `Superseded` (substituída por outra ADR). Decisões tomadas no mesmo dia aparecem na ordem em que foram fechadas na conversa.

## Linha do tempo

| ADR | Título | Status | Data | Decisão |
|-----|--------|--------|------|---------|
| [001](ADR-001-monolito-laravel-com-telas-blade.md) | Monólito Laravel com telas Blade (sem front-end separado) | Accepted | 2019-04-02 | Um monólito PHP/Laravel com telas Blade, sem SPA |
| [002](ADR-002-isolamento-por-schema-de-clinica-no-postgres.md) | Isolamento das clínicas por schema no PostgreSQL | Superseded | 2019-04-02 | Um schema por clínica, por orientação do advogado (LGPD) |
| [003](ADR-003-lembretes-por-email-sincronos-via-cron.md) | Lembretes de consulta por e-mail, síncronos, via cron | Superseded | 2019-06-04 | Envio síncrono de e-mail pelo comando de cron |
| [004](ADR-004-fila-redis-e-worker-para-lembretes.md) | Fila Redis com worker dedicado para os lembretes | Accepted | 2020-02-12 | Lembretes despachados por fila Redis; `withoutOverlapping` junto |
| [005](ADR-005-sms-via-twilio-para-os-lembretes.md) | SMS via Twilio como canal dos lembretes | Accepted | 2020-03-10 | Lembretes por SMS, pelo Twilio |
| [006](ADR-006-interface-de-canais-para-os-lembretes.md) | Interface `CanalLembrete` para os canais de lembrete | Accepted | 2020-03-10 | Uma implementação por canal; um canal para todos, escolhido no `.env` |
| [007](ADR-007-api-rest-versionada-na-url-para-o-app-do-paciente.md) | API REST versionada na URL (`/api/v1`) para o app do paciente | Accepted | 2021-02-17 | REST no monólito, versão na URL, v1 sem quebra de contrato |
| [008](ADR-008-autenticacao-da-api-com-sanctum.md) | Autenticação da API do paciente com Laravel Sanctum | Accepted | 2021-02-17 | Sanctum (token opaco no banco, um por dispositivo) em vez de JWT |
| [009](ADR-009-migracao-da-vps-para-aws.md) | Migração da infraestrutura da VPS para a AWS | Accepted | 2021-05-11 | RDS, ElastiCache, balanceador, worker e scheduler na AWS |
| [010](ADR-010-anexos-no-s3-com-url-temporaria.md) | Anexos no S3 com URL temporária | Accepted | 2021-08-10 | Anexos saem do disco local e vão para o S3 privado |
| [011](ADR-011-sessoes-no-redis.md) | Sessões no Redis | Accepted | 2021-08-10 | Sessões saem de arquivo e vão para o Redis |
| [012](ADR-012-criptografia-de-cpf-e-notas-clinicas.md) | Criptografia de campo para CPF e notas clínicas, com hash para busca | Accepted | 2022-05-04 | Casts `encrypted` + `cpf_hash` (HMAC-SHA256), antes da unificação |
| [013](ADR-013-tenancy-unificado-com-tenant-id.md) | Multi-tenancy unificado — schema único com tenant_id e escopo global | Accepted | 2022-05-20 | Schema único + `tenant_id` + escopo global; fim do schema por clínica |
| [014](ADR-014-whatsapp-como-canal-principal-de-lembretes.md) | WhatsApp (Cloud API da Meta) como canal principal de lembretes, com SMS de fallback | Accepted | 2023-09-12 | Cadeia de canais WhatsApp → SMS; e-mail fora da cadeia |

## Relações entre as ADRs

```mermaid
flowchart LR
    ADR001["ADR-001 Monólito Laravel + Blade"]
    ADR002["ADR-002 Schema por clínica"]
    ADR003["ADR-003 Lembretes por e-mail síncrono"]
    ADR004["ADR-004 Fila Redis + worker"]
    ADR005["ADR-005 SMS via Twilio"]
    ADR006["ADR-006 Interface CanalLembrete"]
    ADR007["ADR-007 API REST /api/v1"]
    ADR008["ADR-008 Sanctum na API"]
    ADR009["ADR-009 Migração para a AWS"]
    ADR010["ADR-010 Anexos no S3"]
    ADR011["ADR-011 Sessões no Redis"]
    ADR012["ADR-012 Criptografia de campos"]
    ADR013["ADR-013 Tenancy unificado"]
    ADR014["ADR-014 WhatsApp principal"]

    ADR001 -->|"relates to"| ADR007
    ADR002 -->|"superseded by"| ADR013
    ADR003 -->|"superseded by"| ADR004
    ADR004 -->|"relates to"| ADR006
    ADR005 -->|"relates to"| ADR006
    ADR005 -->|"amended by"| ADR014
    ADR006 -->|"amended by"| ADR014
    ADR007 -->|"relates to"| ADR008
    ADR008 -->|"amended by"| ADR013
    ADR009 -->|"relates to"| ADR010
    ADR009 -->|"relates to"| ADR011
    ADR010 -->|"relates to"| ADR011
    ADR013 -->|"depends on"| ADR012
```

Cada seta corresponde a um par de ADRs relacionadas nos metadados. Substituição (`supersedes`/`superseded by`) e emenda (`amends`/`amended by`) aparecem nas duas ADRs do par; `relates to` também. A dependência aparece como `depends on` na [ADR-013](ADR-013-tenancy-unificado-com-tenant-id.md) e como `relates to` na [ADR-012](ADR-012-criptografia-de-cpf-e-notas-clinicas.md).

## Candidatos avaliados que não viraram ADR

Critério usado: a regra dos 3 Es — a decisão precisa ser **Estrutural** (molda a arquitetura do sistema), **Evidente** (foi realmente uma decisão, com registro) e **Estável** (não é uma mudança efêmera que será desfeita ou repetida em breve). Cada candidato abaixo falha em pelo menos um dos Es.

### 1. Busca de pacientes com Laravel Scout + Meilisearch (PoC de 2023)

- **Evidência:** Slack `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) e commits `a08461fc0cb50af41cc54b34c174871369376799` e `8629f57bfac93805951caaa655e00a959f5058b8` (o PoC), `0494bd3` (meilisearch no compose) e os reverts `a9de541185860b5e164fdb14b2c329185673d6e7`, `307e5646c83b09b9c5473f5ad69b03268945080b` e `c99efbbac1a1724a64b197d73d141070b8cf849b` (2023-06-06).
- **Por que não é ADR:** foi um experimento com prazo ("ok, mas é teste. duas semanas e a gente decide"), revertido em menos de um mês. Falha o E **Estável**: nada do PoC ficou no sistema (os três reverts tiram o Scout, o meilisearch do compose e a busca nova). Houve, sim, uma decisão explícita no fim do teste — Marcos: "resultado do teste da busca: não compensou"; Rafael: "pode reverter" —, mas ela mantém a arquitetura como estava (Thiago: "a busca de hoje no banco dá conta"), então também não há nada **Estrutural** novo a registrar.

### 2. Troca do php-cs-fixer pelo Pint (2023-01)

- **Evidência:** Slack `contexto/slack/geral.md` (2023-01-10) e commits `d1794073071cb7cb398a449f7e4a3a5e6151d563` e `97ab0bf1e98e3c4afc095bd5b347f9744e8947cf`.
- **Por que não é ADR:** ferramenta de formatação de código não molda a arquitetura do sistema — falha o E **Estrutural**. É uma escolha de tooling com efeito apenas no estilo do código.

### 3. Upgrades de framework (Laravel 6/8/9/10 e PHP 7.4/8.0/8.1/8.2)

- **Evidência:** commits `5f57d55eba6cef474fddde79203bc89281db14dc` (2019-12-10), `2069974c6e9fbb0afcfdd17583dc4f9e6cd222eb` (2021-01-12), `9cae2ef4e8387d16f0e50feafec4517f8c7656e8` (2022-09-13), `40d1dc920a67d06ba275319ba5a08b52ea31e078` (2023-07-11) e Slack `contexto/slack/arquitetura.md` (2023-07-05).
- **Por que não é ADR:** manutenção rotineira do monólito — a arquitetura não muda entre versões (mesmos componentes, mesmas fronteiras). Falha o E **Estrutural** e, na prática, o **Estável** (o time repete o upgrade a cada 1–2 anos; o commit de 2023 é o quarto da série). O detalhe "o composer.lock vai passar a ser versionado" (Slack 2023-07-05) é prática de gestão de dependências, não decisão de arquitetura. Um efeito colateral do upgrade de 2023, que desfez a configuração de proxy de 2021, está registrado na [ADR-009](ADR-009-migracao-da-vps-para-aws.md) como Needs Input.

### 4. Ajuste de timeout, tentativas e backoff dos jobs de lembrete (2024-03)

- **Evidência:** Slack `contexto/slack/arquitetura.md` (2024-03-12/13) e commit `83763e2beb4958222488dd3b5d155b52557f7e02`.
- **Por que não é ADR:** parâmetros operacionais de execução da fila (`$timeout = 30`, `$tries = 3`, `$backoff`, `--tries=3 --timeout=60`, `retry_after` 90). Não muda a arquitetura — falha o E **Estrutural** — e são valores calibrados para o provedor do momento, sujeitos a novo ajuste — falha o **Estável**.

### 5. Adoção do Sentry (2019-09)

- **Evidência:** commit `2bc64ae064287f55df5d36950b667cfa4c472758` (2019-09-10, "sentry"; cria `config/sentry.php`) e upgrade `4e03756aaef1151205a80cb854ceeb0b8fbffeeb` (2024-09-24).
- **Por que não é ADR:** ferramenta de observabilidade anexada ao monólito, sem discussão registrada e sem efeito sobre a estrutura do sistema — falha o E **Estrutural** (e o **Evidente**, já que nenhum rastro registra a decisão). Seu valor aparece no postmortem de 2022 ("O Sentry detectou o problema em dois minutos"), mas isso não a torna decisão de arquitetura.

### 6. Bumps de versão de PostgreSQL e Redis no compose

- **Evidência:** commits `ea995858705bf0b1cfc7c617988c58c2a5428a2d` (2022-01-18, Postgres 13), `3962b4f174e66b138730d1f7d7b30678bf3555c3` (2023-04-11, Redis 7 + Postgres 15) e `c83bd4a26be20914901eaecb83e8a2abd747c4ee` (2024-05-14, Postgres 16).
- **Por que não é ADR:** manutenção de versões de infraestrutura, repetida periodicamente sem discussão registrada — falha os Es **Estrutural** e **Estável**. A escolha estrutural (usar Postgres e Redis) já está coberta pelas ADRs de origem de cada tecnologia.

### 7. Ações operacionais do postmortem de 2022-04-12

- **Evidência:** `docs/postmortems/2022-04-12-deploy-travado.md` (tabela de ações) e commit `d2bbdab72f72c2cf9339a50438d9c832f8a0356d` (2022-04-20, log de tempo por schema).
- **Por que não é ADR:** janela de deploy fora do horário comercial, pausar o worker em deploys com migration, alerta de volume no Sentry e o comunicado de incidentes são práticas operacionais de processo de deploy — falham o E **Estrutural** (não alteram a arquitetura). A única ação que gerou decisão de arquitetura foi "Avaliar o modelo de multi-tenancy", e essa virou a [ADR-013](ADR-013-tenancy-unificado-com-tenant-id.md).

## Como ler

1. Comece pela [ADR-001](ADR-001-monolito-laravel-com-telas-blade.md) e siga a ordem numérica (que é a ordem cronológica das decisões).
2. Use o diagrama acima para seguir substituições (002 → 013, 003 → 004), emendas (005 e 006 → 014, 008 → 013) e a dependência (013 → 012).
3. O retrato atual do sistema está em [`docs/HLD.md`](../HLD.md) e nos diagramas de [`docs/c4/`](../c4/); o HLD aponta para as ADRs vigentes (status `Accepted`).
