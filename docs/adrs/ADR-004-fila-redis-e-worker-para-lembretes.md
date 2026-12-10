# ADR-004: Fila Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Supersedes:** [ADR-003](ADR-003-lembretes-por-email-sincronos-via-cron.md) — o envio deixou de ser síncrono dentro do comando de cron
- **Relates to:** [ADR-006](ADR-006-interface-de-canais-para-os-lembretes.md) — a interface de canais nasceu dentro do job criado por esta decisão

## Contexto e Problema

Em fevereiro de 2020 a Clínica Movimento reclamou que pacientes recebiam o lembrete duas ou três vezes. A causa: o `lembretes:enviar` (envio síncrono, ver [ADR-003](ADR-003-lembretes-por-email-sincronos-via-cron.md)) levou 14 minutos numa execução; como o cron chamava a cada 10 minutos, a execução seguinte começava antes da anterior terminar e as duas pegavam os mesmos agendamentos. O SMTP da VPS ficava lento à tarde, agravando o problema.

## Opções Consideradas

- **Só `withoutOverlapping` no schedule, como paliativo** — descartado como solução sozinha. Juliana: "dá, mas aí a execução seguinte só pula e os lembretes atrasam. resolve a duplicação, não o tempo". Mas foi **adotado junto com a fila**: Rafael fechou com "então vamos tirar o envio de dentro do comando, e o withoutOverlapping entra junto" (Slack 2020-02-11 09:33), e o commit `d79772dcc23b7b2158cfb6e051cba7285b812311` acrescenta `->withoutOverlapping()` ao agendamento em `app/Console/Kernel.php`.
- **Driver `database` para a fila** — rejeitada pelo Rafael. O worker ficaria fazendo polling e lock na tabela `jobs` o tempo todo, pesando no Postgres da VPS (já apertado à tarde); além da dúvida de em qual schema a tabela ficaria.
- **SQS** — rejeitada: o time ainda não estava na AWS ("se um dia a gente for pra lá a gente revê").
- **Redis + worker dedicado** — escolhida. Container de Redis na VPS e worker em container separado, com supervisor reiniciando se cair.

## Decisão

Tirar o envio de dentro do comando e usar fila:

- container de Redis na VPS e worker dedicado em container separado (com supervisor);
- o comando vira `lembretes:enfileirar`: só seleciona o que tem que sair e despacha um job por lembrete;
- job `EnviarLembreteAgendamento` na fila `notificacoes`, separada da `default` porque teria outras coisas lá;
- o agendamento do `lembretes:enfileirar` no schedule ganha `withoutOverlapping`, para uma execução não começar antes de a anterior terminar;
- trava para não despachar o mesmo lembrete duas vezes: lock no cache por agendamento.

## Consequências

### Positivas

- O enfileiramento caiu de 14 minutos para cerca de 3 segundos (Slack 2020-02-17).
- Fim das duplicações: nenhuma reclamação desde o deploy de 2020-02-17 (Slack 2020-02-18).
- Fila separada (`notificacoes`) para lembretes; tabela de `failed_jobs` para inspecionar falhas.
- Os jobs no Redis puderam ser reprocessados no incidente de 2022 (postmortem 2022-04-12, seção "O que funcionou").

### Negativas

- Um serviço novo para operar na VPS (Redis) e um processo novo (worker com supervisor).
- A separação entre enfileirar e enviar exige a trava no cache para não duplicar despacho.

## Evidências

- Rastro `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18): o `withoutOverlapping` "entra junto" (2020-02-11), a discussão das opções de fila e o fechamento em "redis + worker dedicado" em 2020-02-12.
- Commit `e4cf1d529e4d30ee85d420fffeab644f8dae13a1` (2020-02-12): "redis e worker no docker-compose" — serviços `redis` e `worker` no `docker-compose.yml` e `scripts/supervisor/horalis-worker.conf`.
- Commit `2fb26b9ebbc342e65fed1f6393d6ac6b0b666f3d` (2020-02-13): "job de envio do lembrete" — cria `app/Jobs/EnviarLembreteAgendamento.php` e aponta a fila para Redis em `config/queue.php`.
- Commit `d79772dcc23b7b2158cfb6e051cba7285b812311` (2020-02-17): "lembretes:enviar vira lembretes:enfileirar" — cria `app/Console/Commands/EnfileirarLembretes.php`, remove o comando síncrono e troca o schedule para `->everyTenMinutes()->withoutOverlapping()` em `app/Console/Kernel.php`.
- Commit `62520257bc81ca9a0e1ce1ebe6a8859f8ea328b5` (2020-02-19): cria a migration `database/migrations/2019_08_19_000000_create_failed_jobs_table.php` (existe no HEAD).
- Commit `8142e75d0b2ee1555c2af49408d22b04ab9c85ae` (2020-02-27): "evita lembrete duplicado na fila" — o lock no cache por agendamento.
- Arquivos no HEAD: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php` (`withoutOverlapping` mantido), `docker-compose.yml` (serviços `worker` e `redis`), `config/queue.php` (conexão Redis).

## Needs Input

- Nada relevante: as opções, os critérios e os motivos estão na conversa do Slack de 2020-02-11/12.
