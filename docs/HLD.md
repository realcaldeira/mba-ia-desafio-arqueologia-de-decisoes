# HLD — Horalis (estado atual)

> Retrato da Horalis como está no HEAD do repositório, conferido no código (app, config, rotas, migrations, `docker-compose.yml`) e cruzado com os rastros. Este documento descreve o sistema de hoje; o que deixou de existir aparece apenas como nota histórica, com link para a ADR que o desfez. As escolhas com ADR vigente apontam para ela. O repositório não traz a configuração de produção: o que este documento diz sobre produção (AWS, número de instâncias) vem dos rastros, com a data da fonte.

## 1. Objetivo técnico

A Horalis é um SaaS de agendamento para clínicas: a recepção e os profissionais operam um **painel web** (telas servidas no servidor) e os pacientes usam o **app móvel**, que consome uma **API HTTP versionada**. O mesmo sistema envia **lembretes de consulta** por WhatsApp com fallback de SMS, guarda **anexos** de exames/documentos e **isola os dados de cada clínica** dentro de uma base compartilhada. Tudo isso roda num **monólito Laravel** ([ADR-001](adrs/ADR-001-monolito-laravel-com-telas-blade.md)), com **PHP 8.2 e Laravel 10** (`composer.json`).

## 2. Arquitetura geral

Monólito Laravel (PHP 8.2 / Laravel 10) com duas interfaces públicas no mesmo código: o painel em **Blade** e a **API v1** em JSON ([ADR-001](adrs/ADR-001-monolito-laravel-com-telas-blade.md), [ADR-007](adrs/ADR-007-api-rest-versionada-na-url-para-o-app-do-paciente.md), [ADR-008](adrs/ADR-008-autenticacao-da-api-com-sanctum.md)). A mesma imagem roda em três processos: a aplicação (PHP-FPM), o **worker** da fila e o **scheduler** (`docker-compose.yml`). Em produção, na AWS, a aplicação fica atrás de um **balanceador de carga**, com worker e scheduler em contêineres próprios ([ADR-009](adrs/ADR-009-migracao-da-vps-para-aws.md)); as últimas fontes que contam instâncias falam em duas (Slack 2021-08-18 e postmortem de 2022). Todo estado que precisa ser compartilhado entre instâncias vive fora do disco local: **sessões e cache no Redis** ([ADR-011](adrs/ADR-011-sessoes-no-redis.md)) e **anexos no S3** ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)). O banco é um **PostgreSQL único** com todas as clínicas no mesmo schema, separadas por `tenant_id` e escopo global na aplicação ([ADR-013](adrs/ADR-013-tenancy-unificado-com-tenant-id.md)).

```
navegador (painel) ──HTTPS──> balanceador ──> nginx ──FastCGI──> PHP-FPM (Laravel 10)
app do paciente   ──HTTPS──> balanceador ──> nginx ──FastCGI──> PHP-FPM (Laravel 10)
PHP-FPM ──SQL──> PostgreSQL (RDS)             worker ──Redis──> fila notificacoes/default
PHP-FPM ──Redis──> ElastiCache (sessão/cache) scheduler ──schedule:work──> lembretes:enfileirar
PHP-FPM ──HTTPS──> S3 (anexos)                worker ──HTTPS──> WhatsApp Cloud API → Twilio (fallback)
PHP-FPM/worker ──HTTPS──> Sentry
```

## 3. Componentes

### 3.1 Painel web (Blade)

Telas servidas no servidor (`resources/views/`), com CSS próprio em `public/css/painel.css` — sem build de JavaScript ([ADR-001](adrs/ADR-001-monolito-laravel-com-telas-blade.md)). Rotas em `routes/web.php`, protegidas por sessão (`auth`) e pelo middleware de tenant:

- agenda do dia, com navegação entre dias;
- criação de agendamentos, mudança de status (agendado, confirmado, cancelado, faltou, realizado) e upload de anexos;
- cadastro, listagem e busca de pacientes (busca por nome e por CPF);
- profissionais e lista de espera;
- login/logout com papéis `admin`, `recepcao` e `profissional` (`app/Models/User.php`).

### 3.2 API v1 (app do paciente)

REST com a versão na URL (`/api/v1/...`), no mesmo monólito ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url-para-o-app-do-paciente.md)), autenticada por **Sanctum** (token opaco, nomeado pelo dispositivo) ([ADR-008](adrs/ADR-008-autenticacao-da-api-com-sanctum.md)):

- `POST /api/v1/auth/token` — login do paciente com e-mail, senha e slug da clínica (`app/Http/Controllers/Api/V1/AuthController.php`);
- `GET /api/v1/horarios` — horários livres de um profissional/serviço numa data;
- `GET/POST/DELETE /api/v1/agendamentos` — listagem, marcação (com `reagendar_de` para reagendamento) e cancelamento do paciente.

O tenant da requisição é identificado pelo **dono do token** (paciente → `tenant_id`), via middleware `IdentificarTenant` ([ADR-013](adrs/ADR-013-tenancy-unificado-com-tenant-id.md)).

### 3.3 Tenancy

Schema único com isolamento lógico por aplicação ([ADR-013](adrs/ADR-013-tenancy-unificado-com-tenant-id.md)):

- `app/Tenancy/TenantContext.php` — guarda o tenant ativo da requisição (singleton);
- `app/Tenancy/TenantScope.php` — escopo global do Eloquent filtrando por `tenant_id`, **só quando há `TenantContext` ativo**;
- `app/Tenancy/BelongsToTenant.php` — trait dos models da clínica: aplica o escopo e preenche `tenant_id` na criação;
- `app/Http/Middleware/IdentificarTenant.php` — resolve o tenant pelo usuário da sessão (painel) ou pelo dono do token (API).

O `TenantContext` só é definido nas requisições HTTP (middleware `IdentificarTenant` e login da API). No worker, no scheduler e nos comandos não há contexto, então as consultas não recebem o filtro automático: o `lembretes:enfileirar` filtra por `tenant_id` no próprio código, e o job de lembrete busca o agendamento só pelo id (ver [ADR-013](adrs/ADR-013-tenancy-unificado-com-tenant-id.md), "O que a implementação fez diferente da ata").

O `search_path` da conexão é fixo em `public` (`config/database.php`). As tabelas comuns (sem escopo) são `tenants` e `personal_access_tokens` (tokens de paciente vivem no schema único; a coluna `schema` de `tenants` foi removida em 2022).

### 3.4 Lembretes

Fluxo assíncrono por fila Redis ([ADR-004](adrs/ADR-004-fila-redis-e-worker-para-lembretes.md)), com a interface `CanalLembrete` ([ADR-006](adrs/ADR-006-interface-de-canais-para-os-lembretes.md)) e a cadeia de canais WhatsApp → SMS ([ADR-014](adrs/ADR-014-whatsapp-como-canal-principal-de-lembretes.md), [ADR-005](adrs/ADR-005-sms-via-twilio-para-os-lembretes.md)):

- `app/Console/Commands/EnfileirarLembretes.php` (`lembretes:enfileirar`): roda a cada 10 minutos pelo scheduler (`app/Console/Kernel.php`, com `withoutOverlapping`); percorre os tenants, calcula "agora" no fuso de cada clínica (`Tenant::agora()`), seleciona agendamentos das próximas 24 h sem lembrete e despacha um job por lembrete, com trava no cache para não despachar duas vezes;
- `app/Jobs/EnviarLembreteAgendamento.php`: job na fila `notificacoes` (`$tries = 3`, `$timeout = 30`, `$backoff = [30, 120, 300]`), com só o id do agendamento no payload;
- `app/Lembretes/FabricaDeCanais.php` + `app/Lembretes/CanalComFallback.php`: cadeia `whatsapp` (Cloud API da Meta, template aprovado) → `sms` (Twilio), com driver `log` em desenvolvimento; os dois canais exigem `telefone`;
- o e-mail saiu da cadeia em 2023-09 e a classe `EmailCanal` foi apagada em 2023-12 ([ADR-014](adrs/ADR-014-whatsapp-como-canal-principal-de-lembretes.md)).

O worker consome `notificacoes,default` com `--tries=3 --timeout=60` (`docker-compose.yml`).

### 3.5 Agenda e disponibilidade

`app/Agenda/Disponibilidade.php` concentra a lógica de horários livres: faixas de `disponibilidades` por dia da semana, bloqueios (profissional, clínica e feriados de `config/feriados.php`), conflitos com agendamentos não cancelados e corte em "agora" no fuso do tenant. Usado tanto pelo painel quanto pela API.

### 3.6 Anexos

`app/Anexos/ArmazenamentoAnexos.php` grava no disco `s3` (chave do objeto no formato tenants/{tenant_id}/agendamentos/{id}/{uuid}.{ext}) e gera **URL temporária de 10 minutos** para download ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)). O download passa pelo painel (`GET /anexos/{id}` → redirect para a URL assinada). Em desenvolvimento, o `docker-compose.yml` sobe um s3mock no lugar do S3.

### 3.7 Criptografia

Campos sensíveis gravados cifrados pela aplicação ([ADR-012](adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas.md)):

- `pacientes.cpf` e `agendamentos.notas_clinicas` com cast `encrypted` do Laravel;
- `pacientes.cpf_hash` (HMAC-SHA256 com `CPF_HASH_KEY`, `app/Criptografia/HashCpf.php`) para a busca por CPF;
- comando `pacientes:criptografar` para converter dados legados (idempotente: pula o que já está cifrado).

### 3.8 Eventos, comandos e infraestrutura de execução

- Evento `AgendamentoStatusAlterado` com dois listeners: `RegistrarMudancaDeStatus` (log da mudança de status) e `AvisarListaEspera` (em cancelamentos, marca `avisado_em` nas entradas da lista de espera daquele dia e registra no log; o código não envia mensagem ao paciente);
- comandos: `lembretes:enfileirar`, `relatorios:faltas` (taxa de faltas por profissional) e `pacientes:criptografar`;
- contêineres do `docker-compose.yml`: `nginx` (com gzip), `app` (PHP-FPM, entrypoint que espera o Postgres e roda migrate+seed no dev), `worker` (queue:work), `scheduler` (schedule:work), `postgres` (imagem 16), `redis` (imagem 7) e `s3` (s3mock no dev). Em produção, Postgres e Redis são gerenciados (RDS e ElastiCache, Slack 2021-06-07) e a aplicação roda atrás do balanceador ([ADR-009](adrs/ADR-009-migracao-da-vps-para-aws.md)); as versões usadas em produção não aparecem nas fontes.

## 4. Fluxo de requisição

**Painel (Blade):** navegador → balanceador → nginx → PHP-FPM. A sessão (Redis, [ADR-011](adrs/ADR-011-sessoes-no-redis.md)) autentica o usuário; o middleware `IdentificarTenant` define o `TenantContext`; os controllers usam os models, que o escopo global filtra por `tenant_id` ([ADR-013](adrs/ADR-013-tenancy-unificado-com-tenant-id.md)); o Eloquent fala com o PostgreSQL.

**API v1:** app → `POST /auth/token` (e-mail, senha, slug da clínica) → token Sanctum; nas rotas seguintes, o token autentica o paciente e o tenant vem do dono do token. Respostas JSON, paginação de 20 itens na listagem de agendamentos, erros 401/403/404/409/422 conforme o caso.

**Lembretes:** scheduler (`schedule:work`) → `lembretes:enfileirar` a cada 10 min → jobs na fila `notificacoes` (Redis) → worker → `CanalComFallback`: WhatsApp se `aceita_whatsapp` e tiver telefone, senão SMS; falha de um canal cai no próximo; sucesso grava `lembrete_enviado_em` no agendamento. Sem nenhum canal aceito (paciente sem telefone), o job falha.

## 5. Modelo de dados

PostgreSQL (16 no compose de dev; a versão do RDS não aparece nas fontes), schema `public`, multi-tenant por `tenant_id` ([ADR-013](adrs/ADR-013-tenancy-unificado-com-tenant-id.md)). Tabelas (`database/migrations/`):

| Tabela | Papel | Campos sensíveis/notáveis |
|---|---|---|
| `tenants` | Clínicas | `nome`, `slug` (único), `timezone` (padrão America/Sao_Paulo); coluna `schema` removida em 2022 |
| `users` | Equipe do painel | `papel` (`admin`/`recepcao`/`profissional`), `password` (hash) |
| `pacientes` | Pacientes | `cpf` (cast `encrypted`), `cpf_hash` (HMAC-SHA256), `senha` (hash), `aceita_whatsapp`, `telefone` (opcional), `email` (único por tenant) |
| `profissionais` | Profissionais da clínica | `ativo`, `especialidade`, `registro` |
| `servicos` | Serviços | `duracao_minutos` |
| `disponibilidades` | Faixas de atendimento | `dia_semana`, `hora_inicio`, `hora_fim` |
| `bloqueios` | Férias/folgas | `data`, `data_fim`, `motivo`, `profissional_id` |
| `agendamentos` | Consultas | `inicio`, `fim`, `status` (agendado/confirmado/cancelado/faltou/realizado), `notas_clinicas` (cast `encrypted`), `convenio`, `link_teleconsulta`, `lembrete_enviado_em` |
| `anexos` | Metadados de anexos | `caminho` (objeto no S3), `nome_original`, `tipo`, `tamanho` |
| `lista_espera` | Lista de espera | `data_desejada`, `avisado_em` |
| `personal_access_tokens` | Tokens Sanctum | tokens dos pacientes (só `Paciente` usa `HasApiTokens`) |
| `failed_jobs`, `password_resets` | Jobs que falharam; recuperação de senha (tabela do skeleton, sem rotas de uso no HEAD) | — |

Datas/horários são gravados e comparados no fuso de cada clínica (`Tenant::agora()`); a aplicação usa o fuso America/Sao_Paulo por padrão (`config/app.php`).

## 6. Interfaces públicas

| Interface | Rotas | Autenticação |
|---|---|---|
| Painel web | `routes/web.php`: `/login`, `/agenda`, `/agendamentos/*`, `/pacientes/*`, `/profissionais`, `/anexos/{id}`, `/lista-espera` | Sessão (Redis) + papéis |
| API v1 | `routes/api.php`: `/api/v1/auth/token`, `/api/v1/horarios`, `/api/v1/agendamentos` | Sanctum (token Bearer) |
| Health check | `GET /health` → `{"status":"ok"}` (criada na migração para a AWS, [ADR-009](adrs/ADR-009-migracao-da-vps-para-aws.md); as fontes não dizem quem a consulta) | Nenhuma |

## 7. Escalabilidade

- Aplicação sem estado local: sessões/cache no Redis ([ADR-011](adrs/ADR-011-sessoes-no-redis.md)) e anexos no S3 ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)) permitem rodar várias instâncias atrás do balanceador ([ADR-009](adrs/ADR-009-migracao-da-vps-para-aws.md); duas nas fontes de 2021–2022).
- Processamento de lembretes fora do request, em fila Redis com worker dedicado ([ADR-004](adrs/ADR-004-fila-redis-e-worker-para-lembretes.md)) e scheduler em contêiner próprio.
- Migrations de banco rodam uma única vez, independentemente do número de clínicas ([ADR-013](adrs/ADR-013-tenancy-unificado-com-tenant-id.md)).
- Limites conhecidos: o Postgres é uma instância de RDS (postmortem de 2022) e o Redis concentra fila, cache e sessões.

## 8. Segurança

- **Isolamento entre clínicas** por escopo global `tenant_id` ([ADR-013](adrs/ADR-013-tenancy-unificado-com-tenant-id.md)), verificado por testes de isolamento (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`). Risco conhecido e aceito na ADR: consultas que burlam o escopo (SQL cru, `DB::table`, `withoutGlobalScopes`) — mitigado por revisão obrigatória e testes. O escopo só vale dentro de requisições HTTP (ver 3.3).
- **Dados sensíveis cifrados em nível de campo** (`cpf`, `notas_clinicas`) + `cpf_hash` para busca, chave fora do banco ([ADR-012](adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas.md)).
- **Anexos privados**: bucket sem acesso público, download por URL pré-assinada com validade de 10 minutos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-temporaria.md)).
- **Autenticação**: sessão para o painel; Sanctum para a API ([ADR-008](adrs/ADR-008-autenticacao-da-api-com-sanctum.md)), com tokens sem expiração (`'expiration' => null` em `config/sanctum.php`) e sem rota de revogação no código — revogar é apagar a linha em `personal_access_tokens`; senhas com hash (`bcrypt`); papéis no painel.
- **Proteções de framework**: CSRF no painel; limite de 60 requisições por minuto na API, contado por usuário ou, sem usuário (caso do `POST /api/v1/auth/token`), por IP (`RouteServiceProvider`); validações de entrada (ex.: CPF com dígitos verificadores em `app/Rules/Cpf.php`). O middleware `TrustProxies` está registrado (`app/Http/Kernel.php`), mas sem proxies confiáveis desde o upgrade `40d1dc9` (`protected $proxies;`; ver Riscos e [ADR-009](adrs/ADR-009-migracao-da-vps-para-aws.md)).

## 9. Observabilidade

- **Sentry** (`sentry-laravel` 4) para erros em produção, configurado por `config/sentry.php` e `SENTRY_LARAVEL_DSN` — a detecção rápida no incidente de 2022 é citada no postmortem.
- **Logs** em `stderr` (`LOG_CHANNEL=stderr` no `.env.example`), com eventos de negócio registrados (mudança de status de agendamento, entradas da lista de espera marcadas como avisadas, falhas de canal de lembrete).
- **Health check** (`GET /health`), sem dependência de banco ou Redis: responde `{"status":"ok"}` se o PHP atende.
- **Fila**: tabela `failed_jobs` para jobs que falharam; retries/backoff configurados no job e no worker.
- Sem métricas ou tracing próprios no repositório (Sentry com `SENTRY_TRACES_SAMPLE_RATE=0` no `.env.example`).

## 10. Riscos

1. **Documentação desatualizada**: `docs/ARQUITETURA.md` é de 2019 e descreve schema por clínica, lembretes síncronos por e-mail, sessão em arquivo, anexos no disco local e VPS — nada disso é o estado atual. Risco de quem chega novo (ou um agente de IA) tratar o documento como vigente.
2. **Isolamento por disciplina**: o escopo global pode ser contornado por SQL cru ou `withoutGlobalScopes`; a mitigação é processo (revisão) e teste, não garantia técnica ([ADR-013](adrs/ADR-013-tenancy-unificado-com-tenant-id.md)).
3. **Sem filtro de tenant fora do HTTP**: worker, scheduler e comandos rodam sem `TenantContext`, então o `TenantScope` não filtra nada ali. Todo job ou comando novo precisa filtrar por `tenant_id` no próprio código; um esquecimento mistura clínicas sem que o escopo global impeça ([ADR-013](adrs/ADR-013-tenancy-unificado-com-tenant-id.md)).
4. **Proxy não confiável atrás do balanceador**: desde `40d1dc9` (2023-07-11) a aplicação não confia em nenhum proxy, e o repositório não tem outra configuração para isso. Se a produção não declarar os proxies de outro jeito (as fontes não dizem), o IP visto pela aplicação é o do balanceador: o limite de 60/min do `POST /api/v1/auth/token` passa a ser compartilhado por todos os pacientes, e `isSecure()` e as URLs geradas podem sair com o esquema errado ([ADR-009](adrs/ADR-009-migracao-da-vps-para-aws.md), Needs Input).
5. **Chaves de criptografia críticas**: `APP_KEY` e `CPF_HASH_KEY` — perder a chave perde `cpf` e `notas_clinicas` cifrados ([ADR-012](adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas.md)).
6. **Conversão dos dados legados sem confirmação registrada**: nenhuma fonte confirma que o `pacientes:criptografar` rodou em todos os dados antes da unificação. Se sobrou algum `cpf` ou `notas_clinicas` em texto claro, ele está hoje na base única; o comando continua no código e é idempotente ([ADR-012](adrs/ADR-012-criptografia-de-cpf-e-notas-clinicas.md), Needs Input).
7. **Tokens da API sem expiração e sem revogação pelo sistema**: um token de celular perdido continua válido até alguém apagar a linha no banco ([ADR-008](adrs/ADR-008-autenticacao-da-api-com-sanctum.md)).
8. **Paciente sem telefone fica sem lembrete**: os dois canais da cadeia exigem telefone e `telefone` é opcional no cadastro; o job falha e vai para `failed_jobs` ([ADR-014](adrs/ADR-014-whatsapp-como-canal-principal-de-lembretes.md)).
9. **Redis concentra fila, cache e sessões**: indisponibilidade do Redis derruba sessões, cache e despacho de lembretes ao mesmo tempo.
10. **Dependência de serviços externos** para fluxos críticos: Twilio, WhatsApp Cloud API (Meta), S3 e Sentry; timeout de 10 s e retries mitigam falhas transitórias nos canais de lembrete.
11. **Fila com entrega ao menos uma vez**: a trava de despacho é por cache com TTL de 1 hora; corrida entre execuções do enfileirador continua possível em caso de atraso extremo.
12. **Acoplamento do monólito**: painel e API no mesmo deploy ([ADR-001](adrs/ADR-001-monolito-laravel-com-telas-blade.md), [ADR-007](adrs/ADR-007-api-rest-versionada-na-url-para-o-app-do-paciente.md)); mudanças na API podem arrastar o painel e vice-versa — no incidente de 2022 o mesmo deploy derrubou os dois.
13. **Banco em instância única**: o postmortem de 2022 registra uma instância de RDS e o impacto de operação longa no banco; as fontes não registram replicação nem failover, nem para o Postgres nem para o Redis.
