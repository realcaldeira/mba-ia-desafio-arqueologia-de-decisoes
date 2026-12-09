# ADRs da Horalis — índice

Decisões arquiteturais da Horalis reconstruídas a partir do código, do histórico do git e dos rastros em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`. Cada ADR registra a decisão, as opções, as consequências e as evidências (commits, arquivos e rastros). O que as fontes não respondem está marcado como **Needs Input** dentro da ADR; onde as fontes divergem, a ADR registra a divergência e a fonte adotada.

Formato: MADR, com títulos de seção em português. Status possíveis: `Accepted` (vigente) e `Superseded` (substituída por outra ADR).

## Linha do tempo

| ADR | Título | Status | Data | Decisão |
|-----|--------|--------|------|---------|
| [001](ADR-001-monolito-laravel-com-telas-blade.md) | Monólito Laravel com telas Blade (sem front-end separado) | Accepted | 2019-04-02 | Um monólito PHP/Laravel com telas Blade, sem SPA |
| [002](ADR-002-isolamento-por-schema-de-clinica-no-postgres.md) | Isolamento das clínicas por schema no PostgreSQL | Superseded | 2019-04-02 | Um schema por clínica, por orientação da LGPD |
| [003](ADR-003-lembretes-por-email-sincronos-via-cron.md) | Lembretes de consulta por e-mail, síncronos, via cron | Superseded | 2019-06-04 | Envio síncrono de e-mail pelo comando de cron |
| [004](ADR-004-fila-redis-e-worker-para-lembretes.md) | Fila Redis com worker dedicado para os lembretes | Accepted | 2020-02-12 | Lembretes passam a ser despachados por fila Redis |
| [005](ADR-005-canal-de-lembretes-e-sms-twilio.md) | Interface de canal para lembretes e SMS via Twilio | Accepted | 2020-03-10 | `CanalLembrete` + SMS/Twilio; e-mail vira uma implementação |
| [006](ADR-006-api-rest-v1-com-sanctum-para-o-app-do-paciente.md) | API REST v1 com Sanctum para o app do paciente | Accepted | 2021-02-17 | REST `/api/v1` no monólito, Sanctum, token por dispositivo |
| [007](ADR-007-migracao-da-vps-para-aws.md) | Migração da infraestrutura da VPS para a AWS | Accepted | 2021-05-11 | RDS, ElastiCache, balanceador, worker e scheduler na AWS |
| [008](ADR-008-anexos-no-s3-com-url-temporaria.md) | Anexos no S3 com URL temporária | Accepted | 2021-08-10 | Anexos saem do disco local e vão para o S3 privado |
| [009](ADR-009-sessoes-no-redis.md) | Sessões no Redis | Accepted | 2021-08-10 | Sessões saem de arquivo e vão para o Redis |
| [010](ADR-010-criptografia-de-cpf-e-notas-clinicas.md) | Criptografia de campo para CPF e notas clínicas, com hash para busca | Accepted | 2022-05-04 | Casts `encrypted` + `cpf_hash` (HMAC-SHA256), antes da unificação |
| [011](ADR-011-tenancy-unificado-com-tenant-id.md) | Multi-tenancy unificado — schema único com tenant_id e escopo global | Accepted | 2022-05-20 | Schema único + `tenant_id` + escopo global; fim do schema por clínica |
| [012](ADR-012-whatsapp-como-canal-principal-de-lembretes.md) | WhatsApp (Cloud API da Meta) como canal principal, com SMS de fallback | Accepted | 2023-09-12 | Cadeia de canais WhatsApp → SMS; e-mail removido depois |

## Relações entre as ADRs

```mermaid
flowchart LR
    ADR001["ADR-001 Monólito Laravel + Blade"]
    ADR002["ADR-002 Schema por clínica"]
    ADR003["ADR-003 Lembretes por e-mail síncrono"]
    ADR004["ADR-004 Fila Redis + worker"]
    ADR005["ADR-005 Canais de lembrete + SMS"]
    ADR006["ADR-006 API v1 + Sanctum"]
    ADR007["ADR-007 Migração para a AWS"]
    ADR008["ADR-008 Anexos no S3"]
    ADR009["ADR-009 Sessões no Redis"]
    ADR010["ADR-010 Criptografia de campos"]
    ADR011["ADR-011 Tenancy unificado"]
    ADR012["ADR-012 WhatsApp principal"]

    ADR001 -->|"relates to"| ADR006
    ADR003 -->|"superseded by"| ADR004
    ADR004 -->|"relates to"| ADR005
    ADR005 -->|"amended by"| ADR012
    ADR002 -->|"superseded by"| ADR011
    ADR011 -->|"depends on"| ADR010
    ADR011 -->|"amends"| ADR006
    ADR007 -->|"relates to"| ADR008
    ADR007 -->|"relates to"| ADR009
    ADR008 -->|"relates to"| ADR009
```

Cada seta acima corresponde a uma relação declarada nos metadados das duas ADRs do par (para `supersedes`/`amends`, nas duas; para `depends on`/`relates to`, nas duas ou na ADR que aponta).

## Candidatos avaliados que não viraram ADR

Critério usado: a regra dos 3 Es — a decisão precisa ser **Estrutural** (molda a arquitetura do sistema), **Evidente** (foi realmente uma decisão, com registro) e **Estável** (não é uma mudança efêmera que será desfeita ou repetida em breve). Cada candidato abaixo falha em pelo menos um dos Es.

### 1. Busca de pacientes com Laravel Scout + Meilisearch (PoC de 2023)

- **Evidência:** Slack `contexto/slack/geral.md` (2023-05-09 a 2023-06-06) e commits `a08461fc0cb50af41cc54b34c174871369376799` e `8629f57bfac93805951caaa655e00a959f5058b8` (adoção do PoC) e os reverts `a9de541185860b5e164fdb14b2c329185673d6e7`, `307e5646c83b09b9c5473f5ad69b03268945080b` e `c99efbbac1a1724a64b197d73d141070b8cf849b` (2023-06-06).
- **Por que não é ADR:** não foi uma decisão — foi explicitamente um teste com prazo ("é teste. duas semanas e a gente decide"). Falha os Es **Evidente** (não houve decisão de adotar) e **Estável** (revertido em três semanas, o `config/scout.php` e o meilisearch do compose foram desfeitos). A decisão real ("não compensa; reverter") é de produto, não de arquitetura.

### 2. Troca do php-cs-fixer pelo Pint (2023-01)

- **Evidência:** Slack `contexto/slack/geral.md` (2023-01-10) e commits `d1794073071cb7cb398a449f7e4a3a5e6151d563` e `97ab0bf1e98e3c4afc095bd5b347f9744e8947cf`.
- **Por que não é ADR:** ferramenta de formatação de código não molda a arquitetura do sistema — falha o E **Estrutural**. É uma escolha de tooling com efeito apenas no estilo do código.

### 3. Upgrades de framework (Laravel 6/8/9/10 e PHP 7.4/8.0/8.1/8.2)

- **Evidência:** commits `5f57d55eba6cef474fddde79203bc89281db14dc` (2019-12-10), `2069974c6e9fbb0afcfdd17583dc4f9e6cd222eb` (2021-01-12), `9cae2ef4e8387d16f0e50feafec4517f8c7656e8` (2022-09-13), `40d1dc920a67d06ba275319ba5a08b52ea31e078` (2023-07-11) e Slack `contexto/slack/arquitetura.md` (2023-07-05).
- **Por que não é ADR:** manutenção rotineira do monólito — a arquitetura não muda entre versões (mesmos componentes, mesmas fronteiras). Falha o E **Estrutural** e, na prática, o **Estável** (o time repete o upgrade a cada 1–2 anos; o próprio commit de 2023 é o quarto da série). O detalhe "passar a versionar o composer.lock" (Slack 2023-07-05) é prática de gestão de dependências, não decisão de arquitetura.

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
- **Por que não é ADR:** janela de deploy fora do horário comercial, pausar o worker em deploys com migration, alerta de volume no Sentry e o comunicado de incidentes são práticas operacionais de processo de deploy — falham o E **Estrutural** (não alteram a arquitetura). A única ação que gerou decisão de arquitetura foi "Avaliar o modelo de multi-tenancy", e essa virou a [ADR-011](ADR-011-tenancy-unificado-com-tenant-id.md).

## Como ler

1. Comece pela [ADR-001](ADR-001-monolito-laravel-com-telas-blade.md) e siga a ordem numérica (que é a ordem cronológica das decisões).
2. Use o diagrama acima para seguir substituições (002 → 011, 003 → 004), emendas (005 → 012, 006 → 011) e dependências (010 → 011).
3. O retrato atual do sistema está em [`../HLD.md`](../HLD.md) e nos diagramas [`../c4/`](../c4/); o HLD aponta para as ADRs vigentes (status `Accepted`).
