# ADR-006: Interface `CanalLembrete` para os canais de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relates to:** [ADR-004](ADR-004-fila-redis-e-worker-para-lembretes.md) — a interface foi criada dentro do job de lembrete da fila; e [ADR-005](ADR-005-sms-via-twilio-para-os-lembretes.md) — decidida na mesma conversa, para receber o SMS
- **Amended by:** [ADR-014](ADR-014-whatsapp-como-canal-principal-de-lembretes.md) — em 2023 o canal único escolhido no `.env` deu lugar a uma cadeia de canais com fallback (WhatsApp → SMS)

## Contexto e Problema

Na conversa de 2020-03-10 que levou o SMS para os lembretes (ver [ADR-005](ADR-005-sms-via-twilio-para-os-lembretes.md)), a Helena pediu: "e um dia vai ter WhatsApp, deixa preparado". Até ali o job `EnviarLembreteAgendamento` (ver [ADR-004](ADR-004-fila-redis-e-worker-para-lembretes.md)) mandava o e-mail diretamente, pela classe `app/Mail/LembreteConsulta.php`. Era preciso decidir como o job falaria com o SMS sem fechar a porta para outros canais.

## Opções Consideradas

- **O job chama o Twilio diretamente** — rejeitada. Rafael: "ok. então o job não chama o Twilio direto".
- **Uma interface de canal com uma implementação por canal** — escolhida. Rafael: "cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela" e "o SMS é outra implementação. quando vier whatsapp é só mais uma".
- **Canal escolhido por clínica, nas configurações** — levantada pela Juliana ("e quem escolhe o canal? a clínica nas configurações?") e não adotada naquele momento. Rafael: "por enquanto simples: um canal pra todo mundo, configurado no .env".

## Decisão

- Interface `app/Lembretes/CanalLembrete.php`; o job recebe um `CanalLembrete` e não conhece o canal concreto. O `AppServiceProvider` resolve a implementação.
- O e-mail vira a implementação `EmailCanal`; o SMS da [ADR-005](ADR-005-sms-via-twilio-para-os-lembretes.md) vira `SmsTwilio`.
- Um canal para todas as clínicas, escolhido por variável de ambiente (`LEMBRETES_CANAL`), sem escolha por clínica.

## Consequências

### Positivas

- Novos canais entraram sem mudar o job: o canal `log` para desenvolvimento (commit `8e6ba6a`, 2020-07-08) e, em 2023, o WhatsApp, que "entrou como mais uma implementação do `CanalLembrete`" e "quase não mexemos no job". A Juliana resumiu: "a interface de 2020 se pagou" (Slack 2023-09-12, ver [ADR-014](ADR-014-whatsapp-como-canal-principal-de-lembretes.md)).

### Negativas

- Um único canal para todos os pacientes de todas as clínicas: sem escolha por clínica e sem fallback entre canais até 2023 ([ADR-014](ADR-014-whatsapp-como-canal-principal-de-lembretes.md)).

## Evidências

- Rastro `contexto/slack/arquitetura.md` (2020-03-10, 10:24 a 10:30): a interface, a pergunta sobre quem escolhe o canal e a resposta "um canal pra todo mundo, configurado no .env".
- Commit `850b301b9730bc3157ab30506e9cbb5809d42bc2` (2020-03-10): "interface de canal pros lembretes" — cria `app/Lembretes/CanalLembrete.php` e `app/Lembretes/Canais/EmailCanal.php`, altera `app/Jobs/EnviarLembreteAgendamento.php` e `app/Providers/AppServiceProvider.php` e remove `app/Mail/LembreteConsulta.php`.
- Commit `8aad430050f5c92105c156df9f0f32b597241d66` (2020-03-12): o `AppServiceProvider` passa a escolher a implementação por `config('lembretes.canal')`.
- Commit `ecca671ee90ae556433cf8878f91fc705bf215a5` (2020-03-16): `LEMBRETES_CANAL` no `.env.example`.
- Commit `8e6ba6a` (2020-07-08): "canal log pros lembretes em dev" — cria `app/Lembretes/Canais/LogCanal.php`.
- Arquivos no HEAD: `app/Lembretes/CanalLembrete.php`, `app/Providers/AppServiceProvider.php` (resolve a interface), `app/Jobs/EnviarLembreteAgendamento.php` (recebe o `CanalLembrete`), `app/Lembretes/Canais/LogCanal.php`.
- Arquivo `app/Lembretes/Canais/EmailCanal.php` — existiu até a remoção no commit `5b4aca3d6165cd03e1c2420f945091cd2bd2686f` (2023-12-05).

## Needs Input

- Nada relevante sobre esta decisão: as alternativas e os motivos estão na conversa do Slack de 2020-03-10.
