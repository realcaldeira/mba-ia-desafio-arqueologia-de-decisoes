# ADR-005: Interface de canal para lembretes e SMS via Twilio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relates to:** [ADR-004](ADR-004-fila-redis-e-worker-para-lembretes.md) — a interface foi criada dentro do job da fila
- **Amended by:** [ADR-012](ADR-012-whatsapp-como-canal-principal-de-lembretes.md) — em 2023 a configuração de um canal único deu lugar à cadeia WhatsApp → SMS

## Contexto e Problema

Em março de 2020 a Helena trouxe o retorno de seis clínicas: paciente não lê e-mail. A Odonto Vila Mariana mediu 22% de faltas em fevereiro. As clínicas pediam SMS (e WhatsApp, que na época era burocrático para uso oficial). Manter só o e-mail não resolveria as faltas.

## Opções Consideradas

- **Continuar só no e-mail, melhorando texto/horário (ex.: 24h antes e de novo 2h antes)** — rejeitada pela Helena: o paciente não abre o e-mail; não é questão de horário.
- **WhatsApp oficial** — adiada: burocrático na época ("e um dia vai ter WhatsApp, deixa preparado").
- **SMS com provedor externo** — escolhida. Provedor: Twilio ("olhei o Twilio, API simples e tem número brasileiro").

## Decisão

- Criar a interface `CanalLembrete` com `enviar($paciente, $mensagem)`; o e-mail vira apenas uma implementação dela (`EmailCanal`) e o SMS via Twilio é outra (`SmsTwilio`). Quando o WhatsApp viesse, seria só mais uma implementação.
- Por enquanto, um canal para todo mundo, configurado por variável de ambiente (sem escolha por clínica).

## Consequências

### Positivas

- Trocar ou adicionar canal de lembrete não mexe no job nem no fluxo de enfileiramento — em 2023 o WhatsApp entrou "como mais uma implementação do CanalLembrete" e "quase não mexemos no job" (Slack 2023-09-12, ver [ADR-012](ADR-012-whatsapp-como-canal-principal-de-lembretes.md)).
- SMS entrou em produção primeiro nas três clínicas parceiras (2020-03-16) e depois no restante.

### Negativas

- Custo por mensagem de SMS (alguns centavos por envio).
- Dependência de provedor externo (Twilio) para um fluxo crítico da operação das clínicas.

## Evidências

- Rastro `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16): discussão e escolha do SMS/Twilio e da interface `CanalLembrete`.
- Commit `850b301b9730bc3157ab30506e9cbb5809d42bc2` (2020-03-10): "interface de canal pros lembretes" — cria `app/Lembretes/CanalLembrete.php` e `app/Lembretes/Canais/EmailCanal.php`, removendo `app/Mail/LembreteConsulta.php`.
- Commit `8aad430050f5c92105c156df9f0f32b597241d66` (2020-03-12): "canal de sms (twilio)" — cria `app/Lembretes/Canais/SmsTwilio.php` e `config/lembretes.php`.
- Commit `ecca671ee90ae556433cf8878f91fc705bf215a5` (2020-03-16): "config dos lembretes no env" — o canal escolhido no `.env.example`.
- Arquivos no HEAD: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`.
- Arquivo `app/Lembretes/Canais/EmailCanal.php` — existiu até a remoção no commit `5b4aca3d6165cd03e1c2420f945091cd2bd2686f` (2023-12-05).

## Needs Input

- Nada relevante: as opções e os motivos estão na conversa do Slack de 2020-03-10.
