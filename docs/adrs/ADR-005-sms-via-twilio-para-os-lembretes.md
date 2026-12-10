# ADR-005: SMS via Twilio como canal dos lembretes

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relates to:** [ADR-006](ADR-006-interface-de-canais-para-os-lembretes.md) — decidida na mesma conversa; o SMS foi a primeira implementação nova da interface de canais
- **Amended by:** [ADR-014](ADR-014-whatsapp-como-canal-principal-de-lembretes.md) — em 2023 o SMS deixou de ser o canal de todos os pacientes e passou a fallback do WhatsApp

## Contexto e Problema

Até março de 2020 os lembretes saíam só por e-mail (ver [ADR-003](ADR-003-lembretes-por-email-sincronos-via-cron.md) e [ADR-004](ADR-004-fila-redis-e-worker-para-lembretes.md)). Em 2020-03-10 a Helena levou ao canal `#arquitetura` o retorno das clínicas: "conversei com 6 clínicas essa semana e todas falam a mesma coisa: paciente não lê e-mail". A Odonto Vila Mariana mediu as faltas: "faltas subiram pra 22% em fevereiro". Perguntada sobre o que as clínicas pediam, respondeu: "SMS. e muitas pedem WhatsApp, mas sei que isso é mais complicado".

## Opções Consideradas

- **Continuar só no e-mail, melhorando texto e horário** — proposta do Marcos ("tipo mandar 24h antes e de novo 2h antes"). Rejeitada. Helena: "o paciente não abre o e-mail, não é questão de horário"; Rafael: "ficar só no e-mail não resolve as faltas".
- **WhatsApp oficial** — não adotado naquele momento. Juliana: "whatsapp oficial hoje é bem burocrático. sms dá pra fazer rápido". A Helena pediu que o sistema ficasse preparado para ele, o que levou à [ADR-006](ADR-006-interface-de-canais-para-os-lembretes.md).
- **SMS por um provedor externo** — escolhida. Rafael: "vamos de SMS" e "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro".

## Decisão

- Os lembretes passam a sair por SMS, pela API do Twilio (canal `SmsTwilio`).
- As credenciais do Twilio ficam em variáveis de ambiente (`TWILIO_SID`, `TWILIO_TOKEN`, `TWILIO_FROM`); Slack 2020-03-11: "credenciais no .env de produção".
- Entrada gradual: "SMS em produção nas 3 parceiras primeiro. o resto na semana que vem se não aparecer problema" (Slack 2020-03-16).

## Consequências

### Positivas

- Atende o pedido das clínicas ouvidas pela Helena, que pediam SMS (Slack 2020-03-10).
- Entrou em produção seis dias depois da decisão, nas três clínicas parceiras (Slack 2020-03-16).

### Negativas

- Custo por mensagem: "uns centavos" por SMS (Slack 2020-03-11).
- Dependência de um provedor externo para o lembrete. Em 2024-03 a instabilidade do Twilio ("Twilio estourando timeout direto") deixou jobs de lembrete presos e alguns repetidos, o que levou ao ajuste de timeout e tentativas do commit `83763e2beb4958222488dd3b5d155b52557f7e02` (Slack 2024-03-12).
- Paciente sem telefone cadastrado não recebe o SMS: a primeira versão do `SmsTwilio` (commit `8aad430050f5c92105c156df9f0f32b597241d66`) simplesmente não envia quando o paciente não tem `telefone`.
- No piloto de 2023, o SMS foi o cenário de 18% de faltas e passou a fallback do WhatsApp (ver [ADR-014](ADR-014-whatsapp-como-canal-principal-de-lembretes.md)).

## Evidências

- Rastro `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16): o pedido das clínicas, as opções, a escolha do SMS e do Twilio, a criação da conta e a entrada em produção.
- Commit `8aad430050f5c92105c156df9f0f32b597241d66` (2020-03-12): "canal de sms (twilio)" — cria `app/Lembretes/Canais/SmsTwilio.php` e `config/lembretes.php`.
- Commit `ecca671ee90ae556433cf8878f91fc705bf215a5` (2020-03-16): "config dos lembretes no env" — `LEMBRETES_CANAL=sms` e as variáveis `TWILIO_*` no `.env.example`; o padrão do canal em `config/lembretes.php` passa de `email` para `sms`.
- Commit `4c4d6a8` (2020-05-06): "testes dos canais de lembrete" — cria `tests/Unit/SmsTwilioTest.php`.
- Commit `13eb367` (2020-09-09): "corrige telefone sem ddd no sms" — cria `app/Lembretes/Telefone.php`.
- Arquivos no HEAD: `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Telefone.php`, `config/lembretes.php` (bloco `sms`), `.env.example` (variáveis `TWILIO_*`).

## Needs Input

- O Twilio foi o único provedor citado ("olhei o Twilio"). As fontes não registram comparação com outros provedores de SMS nem o custo estimado: a planilha de custo que o Marcos ia mandar ("te mando a planilha", Slack 2020-03-11) não está no material.
