# ADR-002: Isolamento das clínicas por schema no PostgreSQL

- **Status:** Superseded
- **Data:** 2019-04-02
- **Superseded by:** [ADR-013](ADR-013-tenancy-unificado-com-tenant-id.md) — a partir de 2022, os dados passaram a viver num schema único com `tenant_id`

## Contexto e Problema

O sistema guardaria dados de saúde de pacientes — dados sensíveis pela LGPD. No kickoff técnico de 2019-04-02, Helena trouxe a orientação do advogado da empresa: os dados de cada clínica deveriam ficar isolados uns dos outros "da forma mais forte que for viável", para que um erro de programação (uma consulta esquecendo o filtro da clínica) não expusesse pacientes de uma clínica para outra.

## Opções Consideradas

- **Um schema por clínica no mesmo banco** — escolhida. Cada clínica ganha o próprio schema (`clinica_<slug>`) com as mesmas tabelas; a aplicação identifica a clínica pelo usuário logado e aponta para o schema certo em cada requisição. Com schemas separados, uma consulta esquecida não enxerga dados de outra clínica.
- **Banco único com uma coluna `clinica_id` em cada tabela, filtrando por ela nas consultas** — rejeitada pelo risco de vazamento entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica.

## Decisão

Isolamento forte por schema no PostgreSQL:

- o schema `public` guarda só o que é comum a todas as clínicas (tabelas `tenants` e `users`);
- cada clínica tem um schema `clinica_<slug>` com as tabelas do dia a dia (profissionais, serviços, disponibilidades, bloqueios, pacientes, agendamentos e anexos);
- o middleware `DefinirSchemaTenant` troca o `search_path` da conexão para `clinica_<slug>, public`;
- as migrations das tabelas da clínica ficam em `database/migrations/tenant` e rodam em todos os schemas com `php artisan tenants:migrate`;
- clínica nova: `php artisan tenants:criar` cria o registro, o schema e o usuário admin.

## Consequências

### Positivas

- Isolamento físico entre clínicas: uma consulta sem filtro não alcança dados de outra clínica, como pedia a orientação do advogado. Em 2022 a DPO escreveu que a separação dava essa proteção "de graça" (e-mail de 2022-05-03).

### Negativas

- Migrations precisam rodar em todos os schemas, um a um: o tempo total cresce com o número de clínicas. Com 380 clínicas, a migration do convênio levou 5h30 e deixou o sistema em estado misto (incidente de 2022-04-12, ver `docs/postmortems/2022-04-12-deploy-travado.md`).
- Tabelas novas trouxeram a pergunta de em qual schema ficariam: foi um dos motivos para rejeitar o driver `database` da fila ("e ainda tem a dúvida de em qual schema essa tabela ficaria", Slack 2020-02-12) e uma pergunta na API do app ("a tabela personal_access_tokens fica em qual schema?", Slack 2021-02-18).
- O modelo foi desfeito em 2022 (ver [ADR-013](ADR-013-tenancy-unificado-com-tenant-id.md)).

## Evidências

- Rastro `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02): item 3 da pauta, "Dados das clínicas e LGPD", com a decisão e a alternativa rejeitada.
- Commit `3b304c1a01f4dba5675b32b48d00447244bb0ad6` (2019-05-06): "wip tenancy" — cria `app/Models/Tenant.php` e a migration `database/migrations/2019_05_06_140000_create_tenants_table.php`.
- Commit `7a4da6ad5a62eb8a38caf923518d32ca734cfd84` (2019-05-08): "schema por clinica: migrations da clinica separadas e search_path no middleware" — cria `app/Http/Middleware/DefinirSchemaTenant.php` e move as migrations para `database/migrations/tenant/`.
- Commit `797ec444b306458bb6173a1cbd97143ba98c6a5b` (2019-05-10): cria `app/Console/Commands/TenantsMigrate.php`.
- Commit `47031f49b5fb8c2cf8b915da8a0f3ad6a994fb21` (2019-05-17): cria `app/Console/Commands/CriarTenant.php`.
- Arquivos `app/Http/Middleware/DefinirSchemaTenant.php` e `app/Console/Commands/TenantsMigrate.php` — existiram na main de 2019-05 até a remoção no commit `827b1b71a4f067c7df7db0d2d6683b90d9a07422` (2022-06-28).
- Arquivo `docs/ARQUITETURA.md`: seção "Banco de dados e clínicas" documenta o modelo na época em que vigia.

## Needs Input

- Nada relevante: o motivo e a alternativa rejeitada estão na ata do kickoff.
