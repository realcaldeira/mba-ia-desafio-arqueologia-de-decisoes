# ADR-009: Migração da infraestrutura da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-05-11
- **Relates to:** [ADR-010](ADR-010-anexos-no-s3-com-url-temporaria.md) e [ADR-011](ADR-011-sessoes-no-redis.md) — o estado no disco local passou a quebrar quando a AWS trouxe múltiplas instâncias

## Contexto e Problema

Desde 2019 a produção rodava numa única VPS contratada pelo Rafael: nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor, com deploy por `scripts/deploy.sh` (ver `docs/ARQUITETURA.md`). Em algum momento entre 2021-05 e 2021-06 o sistema migrou para a AWS: o anúncio no Slack (2021-06-07) registra RDS, ElastiCache, aplicação e worker rodando lá, com a VPS desligando em 30/06.

## Opções Consideradas

Não registradas nas fontes. Nenhum rastro discute por que migrar, por que a AWS, nem alternativas (continuar na VPS, outros provedores). A única menção anterior à AWS é de 2020, quando o SQS foi descartado justamente porque o time ainda não estava lá (Slack 2020-02-12).

## Decisão

Infraestrutura em AWS, registrada em partes nas fontes:

- PostgreSQL gerenciado (RDS) e Redis gerenciado (ElastiCache) — anunciados no Slack 2021-06-07;
- aplicação atrás de um balanceador de carga: o commit `69b2887b6af87ae28086a233c1d35914f7a477fa` ("configuração para rodar atrás do load balancer") passa a confiar em qualquer proxy (`$proxies = '*'` em `app/Http/Middleware/TrustProxies.php`) e manda o log para `stderr`; a segunda instância entrou em 2021-08 (Slack 2021-08-10). A configuração de proxy foi desfeita depois, no upgrade de 2023 (ver Needs Input);
- worker em contêiner próprio e scheduler em contêiner próprio (`docker-compose.yml`, commit `d93c79ba68e899bda630e253308c6f2448b2a726`, 2021-06-15);
- rota de health check (`routes/web.php`, commit `3f8c39d61acd6ac387c10c0d28264dcbf4065c29`, 2021-06-22);
- deploy pela pipeline (descrita no postmortem de 2022); o script de deploy da VPS foi removido (commit `cad4e262aea79e3908d6ed40c086e6c8707fd116`, 2021-06-08).

## Consequências

### Positivas

- Serviços gerenciados (RDS, ElastiCache) e capacidade de rodar múltiplas instâncias da aplicação atrás do balanceador.
- Rota `/health` para checar se a instância responde (commit `3f8c39d61acd6ac387c10c0d28264dcbf4065c29`); as fontes não dizem qual componente da AWS a consulta.
- A fila de lembretes passou a viver no ElastiCache, o mesmo Redis que depois absorveu as sessões (ver [ADR-011](ADR-011-sessoes-no-redis.md)).

### Negativas

- Estado no disco local (anexos e sessões) passou a quebrar com mais de uma instância — custo que apareceu em 2021-08 e motivou as ADRs [010](ADR-010-anexos-no-s3-com-url-temporaria.md) e [011](ADR-011-sessoes-no-redis.md).
- O banco virou uma instância de RDS ("uma instância", postmortem de 2022, seção "Contexto da infraestrutura"); manutenção do RDS passa a ser janela de indisponibilidade ("uns 10 min de indisponibilidade", Slack 2024-02-07).

## Evidências

- Rastro `contexto/slack/arquitetura.md` (2021-06-07): "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30".
- Commit `69b2887b6af87ae28086a233c1d35914f7a477fa` (2021-05-11): "chore: configuração para rodar atrás do load balancer" — `app/Http/Middleware/TrustProxies.php` e log em `stderr`.
- Commit `cad4e262aea79e3908d6ed40c086e6c8707fd116` (2021-06-08): "chore: remove script de deploy da vps" — remove `scripts/deploy.sh`.
- Commit `d93c79ba68e899bda630e253308c6f2448b2a726` (2021-06-15): "feat(infra): scheduler em contêiner próprio" — serviço `scheduler` no `docker-compose.yml`.
- Commit `3f8c39d61acd6ac387c10c0d28264dcbf4065c29` (2021-06-22): "feat: rota de health check" — rota `/health` em `routes/web.php`.
- Commit `40d1dc920a67d06ba275319ba5a08b52ea31e078` (2023-07-11): "chore: upgrade para laravel 10 e php 8.2" — volta `app/Http/Middleware/TrustProxies.php` para `protected $proxies;`, sem proxy confiável.
- Arquivos no HEAD: `docker-compose.yml` (serviços `app`, `worker`, `scheduler`, `redis`), `routes/web.php` (rota `/health`), `app/Http/Middleware/TrustProxies.php` (registrado em `app/Http/Kernel.php`, mas sem proxies confiáveis).
- Arquivo `docs/postmortems/2022-04-12-deploy-travado.md`: descreve a infra na AWS na época do incidente (RDS, ElastiCache, duas instâncias atrás do balanceador, worker, pipeline).
- Arquivo `scripts/deploy.sh` — existiu até a remoção no commit `cad4e262aea79e3908d6ed40c086e6c8707fd116`.

## Needs Input

- O motivo da migração e as alternativas consideradas não estão em nenhuma fonte: o Slack só anuncia o resultado. Faltaria a discussão (call/DM) de por que sair da VPS, por que a AWS e por que esses serviços.
- O commit `40d1dc920a67d06ba275319ba5a08b52ea31e078` (upgrade para o Laravel 10, 2023-07-11) desfez o `$proxies = '*'` de 2021. Nenhuma fonte diz se isso foi intencional nem se a produção passou a declarar os proxies confiáveis de outro jeito (não há em `config/` nem no `.env.example` nenhuma configuração de proxies confiáveis).
- O scheduler em contêiner próprio (commit `d93c79ba68e899bda630e253308c6f2448b2a726`) não tem rastro: as fontes não dizem por que ele saiu do cron do servidor nem quando entrou em produção.
