# ADR-003: Lembretes de consulta por e-mail, síncronos, via cron

- **Status:** Superseded
- **Data:** 2019-06-04
- **Superseded by:** [ADR-004](ADR-004-fila-redis-e-worker-para-lembretes.md) — em 2020 o envio saiu do comando síncrono e foi para uma fila com worker

## Contexto e Problema

O lembrete de atendimento por e-mail fazia parte do escopo do MVP combinado com as clínicas parceiras. Na ata do kickoff (2019-04-02) ficou definido que os lembretes rodariam por um comando agendado no cron. O sistema nasceu com três clínicas: qualquer solução simples resolveria o problema por um bom tempo.

## Opções Consideradas

As fontes não registram alternativas consideradas. O canal (e-mail) veio do escopo do MVP, e o mecanismo (comando no cron com envio síncrono) foi definido na ata do kickoff sem discussão registrada de outras opções (ver Needs Input).

## Decisão

Envio síncrono de lembretes por e-mail:

- o comando `php artisan lembretes:enviar` roda a cada 10 minutos pelo schedule do Laravel (`app/Console/Kernel.php`); o cron do servidor chama o `schedule:run` a cada minuto;
- o comando percorre todas as clínicas, busca os agendamentos das próximas 24 horas ainda sem lembrete, envia o e-mail na hora (SMTP do provedor da VPS, configurado por variável de ambiente — ver `.env.example`) e grava `lembrete_enviado_em`.

## Consequências

### Positivas

- Simples e sem infraestrutura extra: com 3 clínicas, o comando rodava em cerca de 20 segundos (Slack 2020-02-11).

### Negativas

- Envio síncrono, uma conexão SMTP por e-mail: o tempo de execução cresceu com o número de clínicas e com a lentidão do SMTP da VPS à tarde.
- Sem trava contra execuções sobrepostas: quando o comando passou de 10 minutos (14 min em 2020-02), a execução seguinte começava antes da anterior terminar e os pacientes recebiam lembretes duplicados — o gatilho da [ADR-004](ADR-004-fila-redis-e-worker-para-lembretes.md).

## Evidências

- Rastro `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02): "Lembretes: comando agendado no cron" e o lembrete por e-mail no escopo do MVP.
- Commit `2187466d07265a1f018c23af82235832e0d99297` (2019-06-04): "lembrete de consulta por email" — cria `app/Console/Commands/EnviarLembretes.php`, `app/Mail/LembreteConsulta.php` e a migration `database/migrations/tenant/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php` (movida para `database/migrations/` no commit `08fab1a32bdad056719035be7f9ff32346cc3092`, 2022-06-09).
- Arquivo `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php` (existe no HEAD): a coluna `lembrete_enviado_em` continua sendo o controle de envio.
- Arquivos `app/Console/Commands/EnviarLembretes.php` (existiu até ser substituído no commit `d79772dcc23b7b2158cfb6e051cba7285b812311`, 2020-02-17) e `app/Mail/LembreteConsulta.php` (existiu até o commit `850b301b9730bc3157ab30506e9cbb5809d42bc2`, 2020-03-10).
- Rastro `contexto/slack/arquitetura.md` (2019-06-03): "lembrete por e-mail pronto. comando `lembretes:enviar` no cron a cada 10 min".
- Arquivo `docs/ARQUITETURA.md`: seção "Lembretes" descreve o mecanismo vigente na época.

## Needs Input

- As fontes não registram alternativas consideradas para o mecanismo de envio (por exemplo, fila desde o início) nem para o canal e-mail além do escopo do MVP.
