# ADR-011: Sessões no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relates to:** [ADR-009](ADR-009-migracao-da-vps-para-aws.md) — a segunda instância (da migração para a AWS) expôs o problema do disco local; e [ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md) — decidida na mesma conversa, pelo mesmo motivo (estado no disco local × duas instâncias)

## Contexto e Problema

No mesmo dia em que a segunda instância entrou no balanceador (2021-08-10, ver [ADR-009](ADR-009-migracao-da-vps-para-aws.md) e [ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md)), usuários do painel foram deslogados "do nada". A causa identificada pela Juliana: a sessão ficava em arquivo (`storage/framework/sessions`), no disco local da instância. Com duas instâncias, a requisição seguinte podia cair na outra e a sessão não existia lá. A segunda instância foi temporariamente removida até resolver.

## Opções Consideradas

Não registradas nas fontes: a decisão aparece pronta na conversa ("sessão é só `SESSION_DRIVER=redis`"). Alternativas como sessões no banco ou sessão fixa por instância não são mencionadas em nenhum rastro.

## Decisão

Sessões passam a viver no Redis, usando a conexão do ElastiCache que já existia para a fila: `SESSION_DRIVER=redis`. Cache também em Redis.

## Consequências

### Positivas

- Sessão compartilhada entre instâncias: as duas instâncias voltaram ao balanceador em 2021-08-18 sem reclamações de logout.
- Um só Redis para fila, cache e sessões, sem serviço novo.

### Negativas

- Sessões (e a fila) passam a depender da disponibilidade do Redis.
- `SESSION_LIFETIME` de 120 minutos no HEAD (`.env.example`): a sessão do painel expira depois de 120 minutos sem uso (`config/session.php`).

## Evidências

- Rastro `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-18): diagnóstico das deslogadas e as mensagens "a sessão vai pro Redis, que a gente já tem no ElastiCache" e "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe".
- Commit `4e96d46f731cf5273a2774d0e6f9f52b987d6af6` (2021-08-17): "feat: sessões no redis" — `config/session.php`, `config/cache.php` e `.env.example`.
- Arquivos no HEAD: `config/session.php` (driver por variável de ambiente), `.env.example` (`SESSION_DRIVER=redis`), `docker-compose.yml` (serviço `redis`).

## Needs Input

- As alternativas consideradas (por exemplo, sessão presa à instância/sticky sessions, sessão no banco) não estão nas fontes.
