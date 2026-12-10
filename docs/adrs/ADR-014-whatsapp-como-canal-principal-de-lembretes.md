# ADR-014: WhatsApp (Cloud API da Meta) como canal principal de lembretes, com SMS de fallback

- **Status:** Accepted
- **Data:** 2023-09-12
- **Amends:** [ADR-005](ADR-005-sms-via-twilio-para-os-lembretes.md) — o SMS deixou de ser o canal de todos os pacientes e passou a fallback
- **Amends:** [ADR-006](ADR-006-interface-de-canais-para-os-lembretes.md) — o canal único escolhido no `.env` deu lugar a uma cadeia de canais com fallback (`CanalComFallback`)

## Contexto e Problema

O WhatsApp era um pedido antigo: a Helena pedia desde 2020 ("eu peço isso desde 2020 kkkkk") e em 2020 o time já havia deixado a arquitetura de canais preparada para isso (ver [ADR-006](ADR-006-interface-de-canais-para-os-lembretes.md)); desde então o canal de todos era o SMS (ver [ADR-005](ADR-005-sms-via-twilio-para-os-lembretes.md)). Um piloto em 40 clínicas, em julho e agosto de 2023, mediu faltas caindo de 18% para 11%. Em 2023-09-12 foi anunciado que o WhatsApp passaria a ser o canal principal dos lembretes em todas as clínicas, com o SMS de fallback.

## Opções Consideradas

- **Continuar só no SMS** — rejeitada: o SMS é o cenário de 18% de faltas no piloto, é caro por mensagem e o paciente lê muito menos que o WhatsApp.
- **Usar um BSP (Business Solution Provider) para o WhatsApp** — rejeitada. Dois BSPs foram avaliados: cobram por mensagem em cima do que a Meta já cobra e seriam mais um intermediário guardando dados de paciente.
- **Cloud API da Meta direta** — escolhida. Template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete.

## Decisão

- WhatsApp como canal principal dos lembretes em todas as clínicas; SMS fica como fallback.
- O WhatsApp só vai para paciente com `aceita_whatsapp` marcado; sem aceite, ou se a mensagem falhar, sai SMS como antes.
- Implementado como mais uma implementação do `CanalLembrete`, com uma cadeia (`CanalComFallback`) que tenta o WhatsApp e cai para o SMS — "quase não mexemos no job" (Slack 2023-09-12).

## Consequências

### Positivas

- No piloto, faltas caíram de 18% para 11% (Slack 2023-09-12); divulgação pública do resultado trouxe novas clínicas pedindo demo (Slack 2023-09-13).
- A interface de canais de 2020 absorveu a mudança com pouco código novo — "a interface de 2020 se pagou" (Slack 2023-09-12).

### Negativas

- Dependência da Meta (Cloud API): template aprovado, token e um número de envio único para todas as clínicas (`WHATSAPP_PHONE_NUMBER_ID`), configurados por variáveis de ambiente (`WHATSAPP_*` no `.env.example`, bloco `whatsapp` de `config/lembretes.php`).
- O e-mail deixou de ser uma opção de canal. Neste mesmo commit (`16d93d2f5ca9cd398f70e06a17c8811a35c29fab`), o `AppServiceProvider` deixa de instanciar o `EmailCanal` (até ali usado quando `LEMBRETES_CANAL` não era `sms`) e a `FabricaDeCanais` só monta `whatsapp` e `sms`; o arquivo `app/Lembretes/Canais/EmailCanal.php` foi apagado em 2023-12-05 (commit `5b4aca3d6165cd03e1c2420f945091cd2bd2686f`). O motivo não está nas fontes (ver Needs Input).
- Os dois canais da cadeia exigem telefone (`aceita()` de `app/Lembretes/Canais/WhatsAppCloud.php` e de `app/Lembretes/Canais/SmsTwilio.php`), e `telefone` é opcional no cadastro do paciente (`database/migrations/2019_04_16_095000_create_pacientes_table.php`). Paciente sem telefone não tem canal: o `CanalComFallback` lança `FalhaNoEnvioDoLembrete` e o job falha depois das tentativas, sem lembrete.
- O opt-in `aceita_whatsapp` só existe no cadastro do painel; no app do paciente "entra na próxima versão" (Slack 2023-09-12) — as fontes não registram se isso chegou a acontecer.

## Evidências

- Rastro `contexto/slack/geral.md` (2023-09-12 e 2023-09-13): anúncio do WhatsApp como canal principal, os números do piloto (18% → 11%), a pergunta sobre BSP e a resposta sobre a escolha da Cloud API direta.
- Commit `174d1ba2171ab50deb1b0486cb7c47b5e2623919` (2023-09-05): "feat: canal de whatsapp pela cloud api" — cria `app/Lembretes/Canais/WhatsAppCloud.php`.
- Commit `e1dc55ffc4ed867224f84cf2c1d29d423871706f` (2023-09-06): "feat: opt-in de whatsapp no cadastro do paciente" — a migration `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Commit `16d93d2f5ca9cd398f70e06a17c8811a35c29fab` (2023-09-12): "feat: whatsapp como canal principal com fallback para sms" — cria `app/Lembretes/CanalComFallback.php` e `app/Lembretes/FabricaDeCanais.php`.
- Commit `0e38e8f2ddfe90b42f1230dd6fed3175a4699a93` (2023-09-19): "test: fallback dos canais de lembrete" — `tests/Feature/Lembretes/EnviarLembreteTest.php` e `tests/Unit/CanalComFallbackTest.php`.
- Commit `5b4aca3d6165cd03e1c2420f945091cd2bd2686f` (2023-12-05): "chore: remove canal de e-mail dos lembretes".
- Arquivos no HEAD: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php` (canais `whatsapp` e `sms`), `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.

## Needs Input

- As fontes não registram como o piloto (40 clínicas, julho–agosto de 2023) foi decidido nem seus critérios de sucesso: só o resultado. Faltaria a discussão que levou ao piloto.
- A nota "no app entra na próxima versão" (opt-in) não tem confirmação nas fontes de que aconteceu.
- Por que o canal de e-mail foi abandonado: o commit `16d93d2f5ca9cd398f70e06a17c8811a35c29fab` o tirou da cadeia e o `5b4aca3d6165cd03e1c2420f945091cd2bd2686f` (2023-12-05, "remove canal de e-mail dos lembretes") apagou a classe, mas nenhum rastro registra a decisão, as alternativas nem o que se decidiu para o paciente sem telefone.
