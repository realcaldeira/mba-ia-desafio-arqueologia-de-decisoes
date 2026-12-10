# ADR-001: Monólito Laravel com telas Blade (sem front-end separado)

- **Status:** Accepted
- **Data:** 2019-04-02
- **Relates to:** [ADR-007](ADR-007-api-rest-versionada-na-url-para-o-app-do-paciente.md) — a API do app do paciente nasceu dentro deste monólito

## Contexto e Problema

A Horalis nasceu como um MVP com prazo inegociável de três meses: as três clínicas parceiras começariam a pagar mensalidade em julho de 2019 e usariam o sistema em produção desde o começo daquele mês. O time inicial (Rafael e Juliana) precisava entregar agenda, cadastro de pacientes, marcação/cancelamento, lembretes por e-mail e um relatório mensal, com revisão semanal com as clínicas.

A decisão sobre como construir o sistema foi tomada no kickoff técnico de 2019-04-02, junto com a do banco (ver [ADR-002](ADR-002-isolamento-por-schema-de-clinica-no-postgres.md)).

## Opções Consideradas

- **Monólito em PHP com Laravel, telas renderizadas no servidor em Blade, sem front-end separado** — escolhida. Motivos registrados na ata: o time domina PHP/Laravel e já entregou projetos assim; o prazo de três meses não comporta aprender stack nova nem manter dois projetos (API + front); as telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica.
- **Back-end em Node com uma SPA em React** — rejeitada. Ninguém do time tinha experiência real com a combinação e a curva de aprendizado não cabia no prazo. Rafael registrou que faria sentido rever no futuro se houvesse app do paciente ou front mais rico.

## Decisão

Construir o Horalis como um monólito Laravel com as telas renderizadas no servidor em Blade. Sem front-end separado e sem build de JavaScript: cada tela é uma view Blade e o visual vem de um CSS simples em `public/css/painel.css`.

O projeto nasceu em Laravel 5.8 (hoje o mesmo monólito roda Laravel 10 — ver lista de não-decisões em [README](README.md)).

## Consequências

### Positivas

- MVP entregue no prazo: as três clínicas parceiras entraram em produção em julho de 2019 (rastro `contexto/slack/arquitetura.md`, 2019-07-01: "MVP no ar pras três parceiras").
- Um projeto só para desenvolver, testar e publicar, compatível com um time de duas pessoas.
- O documento `docs/ARQUITETURA.md` (2019) registrou a arquitetura para quem chegasse depois.

### Negativas

- A escolha serve a telas de formulário e listagem. A própria ata registra o limite: "Rafael comentou que pode fazer sentido rever no futuro se houver app ou front mais rico, mas não agora".
- Sem API: quando o app do paciente chegou, em 2021, foi preciso criar uma API dentro do monólito (Slack 2021-02-17: "hoje tudo é Blade, né?" / "a api mora no mesmo monolito, em routes/api.php" — ver [ADR-007](ADR-007-api-rest-versionada-na-url-para-o-app-do-paciente.md)).

## Evidências

- Rastro `contexto/atas/2019-04-02-kickoff-tecnico.md` (2019-04-02): item 2 da pauta, "Stack e forma de construir o sistema", com a decisão e os motivos.
- Commit `c5c258bd3a316b8e48b29a39dea2534a5dbe3a39` (2019-04-01): "projeto inicial (laravel 5.8)".
- Commit `92b00f0e34422d1bbdec3530c7f7677bfaa929cc` (2019-04-01): "remove frontend do skeleton, vamos de blade puro" — remove `package.json`, `webpack.mix.js`, `resources/js` e o componente Vue do skeleton do Laravel.
- Arquivo `composer.json` (existe no HEAD): `"laravel/framework": "^10.10"` — o mesmo monólito Laravel, em versão atual.
- Arquivo `docs/ARQUITETURA.md` (commit `fd9a48764f2cfbbe595057b5ff2eeb2d333c2450`, 2019-06-14): seção "Visão geral", descrevendo o monólito Laravel com Blade.

## Needs Input

- Os motivos e a alternativa rejeitada estão na ata do kickoff. Falta saber por que o plano do `docs/ARQUITETURA.md` de 2019 ("Separar a agenda num microsserviço em 2020, quando o número de clínicas justificar", seção "Próximos passos") não foi adiante: nenhuma fonte registra a desistência, e o monólito permanece até o HEAD.
