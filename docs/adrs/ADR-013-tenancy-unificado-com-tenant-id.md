# ADR-013: Multi-tenancy unificado — schema único com tenant_id e escopo global

- **Status:** Accepted
- **Data:** 2022-05-20
- **Supersedes:** [ADR-002](ADR-002-isolamento-por-schema-de-clinica-no-postgres.md) — o schema por clínica deixou de existir
- **Depends on:** [ADR-012](ADR-012-criptografia-de-cpf-e-notas-clinicas.md) — a unificação só começaria com a criptografia de campo em produção
- **Amends:** [ADR-008](ADR-008-autenticacao-da-api-com-sanctum.md) — na API, os tokens foram para o schema único e o tenant passou a ser identificado pelo dono do token, eliminando o header `X-Clinica`

## Contexto e Problema

Em 2022-04-12, a release 2.14 (coluna `convenio` em `agendamentos`) exigiu rodar `tenants:migrate` em 380 schemas; o comando levou 5h30 e, durante todo o tempo, parte das clínicas ficou com erro 500, porque o código novo ia para as duas instâncias antes de todos os schemas estarem migrados (estado misto). O postmortem registrou como ação "Avaliar o modelo de multi-tenancy (responsável: Rafael)". A avaliação virou a reunião de 2022-05-20.

Problemas que qualquer opção precisava resolver (registrados na ata):

1. o tempo de migration cresce com o número de clínicas (380 na época, previsão de 600+ até o fim de 2023);
2. durante o deploy existe um estado misto, com parte das clínicas no schema novo e parte no antigo.

## Opções Consideradas

- **(a) Manter um schema por clínica, rodando as migrations em paralelo por schema** — rejeitada. Só reduz o tempo (protótipo da Juliana: de 5h30 para ~50 minutos com 8 processos); não muda a natureza do problema. O tempo continua crescendo com o número de clínicas, o estado misto continua existindo e o paralelismo é limitado pela carga que o banco aguenta (índices em tabelas grandes em paralelo podem derrubar o desempenho para todos).
- **(b) Um banco por clínica** — rejeitada. Piora a migração (380 bancos em vez de 380 schemas, com conexão separada para cada um) e complica custo e gestão de conexões: cada instância da aplicação e o worker precisariam abrir conexões para muitos bancos, e o limite de conexões do RDS já era preocupação.
- **(c) Schema único com Row Level Security (RLS) do Postgres** — rejeitada. Conflita com o pool de conexões: seria preciso setar uma variável de sessão com a clínica a cada request/transação e garantir a limpeza — com conexões reaproveitadas, uma requisição poderia herdar a variável da anterior e enxergar dados de outra clínica (exatamente o que se queria evitar); os jobs do worker teriam o mesmo cuidado. Além disso, ninguém do time dominava RLS e erros de política são difíceis de perceber em teste. A ata registra que "a ideia não é ruim em si e pode ser revisitada se o time ganhar experiência, mas não como base da mudança agora".
- **(d) Schema único com coluna `tenant_id` e escopo global na aplicação** — escolhida. Todas as tabelas de clínica passam a ter `tenant_id`; uma trait nos models (`BelongsToTenant`) aplica escopo global filtrando por `tenant_id` e preenche o campo na criação; um middleware identifica a clínica do usuário logado (ou do token, na API); os jobs carregam o tenant no payload; o `tenants:migrate` deixa de existir — volta a ser `php artisan migrate` normal.

## Decisão

Unificar os dados das clínicas num schema único com `tenant_id` e escopo global na aplicação (opção d), condicionada à criptografia de campo da [ADR-012](ADR-012-criptografia-de-cpf-e-notas-clinicas.md) estar em produção, com os dados existentes convertidos. A migration passa a rodar uma vez só, e o deploy deixa de ter estado misto: ou a tabela tem a coluna nova para todo mundo, ou não tem para ninguém.

Riscos discutidos na reunião e assumidos na decisão:

- uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica — mitigação: testes de isolamento entre clínicas na suíte e revisão obrigatória de qualquer uso de `withoutGlobalScopes` ou `DB::table`;
- a separação física deixa de existir, aumentando o peso dos dados sensíveis em texto claro — mitigação: a criptografia de campo da [ADR-012](ADR-012-criptografia-de-cpf-e-notas-clinicas.md). Na data da ata, os casts e o `cpf_hash` estavam em produção e a conversão dos dados existentes ainda não tinha confirmação (ver Needs Input da [ADR-012](ADR-012-criptografia-de-cpf-e-notas-clinicas.md)).

### Divergência entre fontes sobre o motivo

As fontes divergem sobre o motivo da decisão:

- A **ata da reunião** (2022-05-20) registra que o motivo é o **deploy** (tempo de migration e estado misto). A economia de RDS é citada como "efeito colateral bem-vindo" e a ata é explícita: "**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy".
- O **Slack** (`#geral`, 2023-10-17) tem a Helena dizendo, para uma apresentação ao conselho: "a unificação do banco foi pra economizar no RDS", e o Thiago confirmando que "a conta caiu bastante depois disso".

**Fonte adotada: a ata de 2022-05-20.** É o documento contemporâneo à decisão, redigido na própria reunião por um participante (Marcos Teixeira) e com a ressalva explícita de Rafael. A mensagem da Helena é de 17 meses depois, escrita de memória num contexto de apresentação comercial; o `contexto/LEIA-ME.md` da própria tech lead alerta que "as pessoas falam de memória" e que mensagem de chat "nem sempre é precisa". A fala do Thiago confirma apenas que a conta de infra caiu (o efeito colateral), não que a economia foi o motivo.

### O que a implementação fez diferente da ata

A ata previa que "os jobs carregam o `tenant_id` no payload" e deu à Beatriz a ação "Ajustar API `/api/v1` e jobs para carregar o tenant (token e payload)". O commit `827b1b71a4f067c7df7db0d2d6683b90d9a07422` fez o contrário no job de lembrete: tirou o `tenantId` do construtor de `app/Jobs/EnviarLembreteAgendamento.php`, que passou a receber só o id do agendamento. No HEAD, o `TenantScope` só filtra quando há um `TenantContext` ativo, e o contexto só é definido nas requisições HTTP (`app/Http/Middleware/IdentificarTenant.php` e o login da API). Por isso as consultas do worker, do scheduler e dos comandos rodam sem o filtro automático de tenant; o `lembretes:enfileirar` filtra por `tenant_id` explicitamente (`app/Console/Commands/EnfileirarLembretes.php`). As fontes não registram se isso foi decidido (ver Needs Input).

## Consequências

### Positivas

- `php artisan migrate` roda uma vez, independentemente do número de clínicas; o deploy deixa de ter estado misto.
- Menos conexões e menos metadados no banco; a conta de infra caiu depois da mudança (Slack 2023-10-17) — efeito colateral, não motivo.
- Migração de dados em janela de produção concluída em 2022-06-25 (sábado): "contagens batendo em todas as tabelas" (Slack 2022-06-27).

### Negativas

- A separação física entre clínicas deixou de existir: o isolamento passou a depender de disciplina (escopo global) e dos testes de isolamento (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`).
- Migração de dados complexa: comando próprio para copiar os schemas `clinica_<slug>` para o schema único preenchendo `tenant_id`, com verificação de contagem por tabela, ensaio em cópia do banco e janela em sábado.
- Na API, o header `X-Clinica` deixou de existir: o tenant passou a ser identificado pelo dono do token (commit `9356b121db7b7a40b395f9a8108f1ccced9e6bb0`, 2022-07-12; ver [ADR-008](ADR-008-autenticacao-da-api-com-sanctum.md)); o login continua recebendo o slug da clínica (`app/Http/Controllers/Api/V1/AuthController.php` no HEAD).
- A reescrita do `lembretes:enfileirar` para o schema único passou a comparar o horário com o `now()` do Postgres, em UTC, e os lembretes saíram cerca de 3 horas adiantados até o hotfix de 2022-11-08 (Slack `#geral`: "isso veio na reescrita do comando na unificação, em junho?" / "veio."; commit `81c9949`, "fix: lembretes saindo 3h adiantados").

## Evidências

- Rastro `contexto/atas/2022-05-20-reuniao-tenancy.md` (2022-05-20): as quatro opções, a escolha da (d), a condição da criptografia, os riscos e a ressalva sobre a economia de RDS.
- Arquivo `docs/postmortems/2022-04-12-deploy-travado.md` (commit `a3612e0b662771e0880f23e6272387591b1ef243`, 2022-04-14): o incidente que motivou a avaliação e a ação "Avaliar o modelo de multi-tenancy".
- Rastro `contexto/slack/arquitetura.md` (2022-04-12 e 2022-06-27): o incidente em tempo real e a conclusão da janela de migração.
- Commit `396964c118618412a1348f5e32f91c7936a3d59d` (2022-06-07): "feat: escopo global de tenant nos models" — `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`.
- Commit `e75b0d0be105ca7bb80710b31dff58e9f4a14d43` (2022-06-08): "feat: middleware IdentificarTenant" — `app/Http/Middleware/IdentificarTenant.php`.
- Commit `08fab1a32bdad056719035be7f9ff32346cc3092` (2022-06-09): "feat: tabelas da clínica no schema public com tenant_id" — a migration `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`.
- Commit `f60eb60863b5805ba133ad1a2eb58d95ac4f8961` (2022-06-14): "chore: comando para copiar os dados dos schemas" — `app/Console/Commands/UnificarSchemas.php`.
- Commit `f61f6057e15d1fc064616766bfdc744c7a7e3e86` (2022-06-21): "test: isolamento entre clínicas" — `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- Commit `827b1b71a4f067c7df7db0d2d6683b90d9a07422` (2022-06-28): "refactor: remove schema por clínica" — remove `app/Http/Middleware/DefinirSchemaTenant.php` e `app/Console/Commands/TenantsMigrate.php`; a migration `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php` remove a coluna `schema` de `tenants`; reescreve `app/Console/Commands/EnfileirarLembretes.php` e tira o `tenantId` de `app/Jobs/EnviarLembreteAgendamento.php`.
- Rastro `contexto/slack/geral.md` (2022-11-08) e commit `81c9949` (2022-11-08): os lembretes adiantados pela reescrita do `lembretes:enfileirar` e o hotfix, que passa a calcular o horário atual em PHP, no fuso de cada clínica.
- Arquivos no HEAD: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`, `config/database.php` (`search_path` fixo em `public`).

## Needs Input

- A discussão sobre o RLS registra que a ideia "pode ser revisitada se o time ganhar experiência"; não há registro nas fontes de qualquer reavaliação posterior.
- A escolha da opção (d) registra quem a propôs ("Proposta do Rafael e do Marcos"), mas não a origem da ideia (padrão de mercado, biblioteca, experiência anterior).
- Por que o job de lembrete deixou de carregar o tenant no payload, ao contrário do que a ata previa (commit `827b1b71a4f067c7df7db0d2d6683b90d9a07422`): nenhuma fonte registra a mudança de plano nem se a execução sem filtro de tenant no worker e nos comandos foi uma escolha.
