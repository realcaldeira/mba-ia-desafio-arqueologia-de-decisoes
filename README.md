<p align="center">
  <img src="docs/c4/banner-horalis.jpg" alt="Arqueologia de Decisões — Horalis (2019–2025)" width="100%" />
</p>

<h1 align="center">Arqueologia de Decisões — Horalis (2019–2025)</h1>

<p align="center">
  <strong>Reconstrução baseada em evidências das decisões arquiteturais (ADRs), HLD e diagramas C4 (níveis 1–3) do SaaS de agendamento para clínicas Horalis.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-8.2-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP 8.2" />
  <img src="https://img.shields.io/badge/Laravel-10-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel 10" />
  <img src="https://img.shields.io/badge/PostgreSQL-AWS%20RDS-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL RDS" />
  <img src="https://img.shields.io/badge/Redis-ElastiCache-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis ElastiCache" />
  <img src="https://img.shields.io/badge/Amazon%20S3-Anexos-569A31?style=flat-square&logo=amazons3&logoColor=white" alt="Amazon S3" />
  <img src="https://img.shields.io/badge/ADRs-14%20MADR-F59E0B?style=flat-square" alt="14 ADRs MADR" />
  <img src="https://img.shields.io/badge/C4%20Model-N%C3%ADveis%201%E2%80%933-0EA5E9?style=flat-square" alt="C4 Model Níveis 1-3" />
</p>

<p align="center">
  <a href="#visão-geral-e-escopo">Visão geral</a> •
  <a href="#linha-do-tempo-arquitetural-20192025">Linha do tempo</a> •
  <a href="#arquitetura-atual-diagramas-c4">Diagramas C4</a> •
  <a href="#ferramentas-de-ia-usadas-e-o-papel-de-cada-uma">Ferramentas</a> •
  <a href="#como-organizei-o-trabalho">Processo</a> •
  <a href="#prompts-que-escrevi-para-conduzir-a-ia">Prompts</a> •
  <a href="#erros-da-ia-que-peguei--e-a-evidência-que-denunciou-cada-um">Erros capturados</a> •
  <a href="#onde-está-cada-parte-ordem-de-leitura-sugerida">Ordem de leitura</a>
</p>

---

## Visão geral e escopo

Este fork reconstrói as decisões arquiteturais da **Horalis** (2019–2025) a partir do código, do histórico completo do git e dos rastros incompletos em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`, produzindo também o retrato fiel da arquitetura de hoje.

> [!IMPORTANT]
> Tudo o que está em `docs/adrs/`, `docs/HLD.md` e `docs/c4/` foi escrito **depois** do último commit do repositório base (`683762f`). O código-fonte, a configuração, os testes e os rastros originais não foram tocados, e o histórico do repositório base permanece intacto.

| Métrica da entrega | Resultado |
|---|---|
| **Commits analisados** | 163 commits do repositório base (161 de 2019-04 a 2025-11 + 2 de 2026 com rastros e enunciado) |
| **ADRs reconstruídas** | **14 ADRs** em formato MADR (`ADR-001` a `ADR-014`: 12 `Accepted`, 2 `Superseded`) |
| **Candidatos descartados** | **7 candidatos** avaliados e rejeitados pela regra dos **3 Es** (Estrutural, Evidente, Estável) |
| **Retrato atual (HEAD)** | [`docs/HLD.md`](docs/HLD.md) + 3 níveis C4 validados com PlantUML (`docs/c4/horalis-c1..c3.puml`) |
| **Enunciado original** | <https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes> |

---

## Linha do tempo arquitetural (2019–2025)

A reconstrução cruzou atas, e-mails, Slack, postmortem e commits para separar decisões vigentes, decisões substituídas (`Superseded`), emendas (`Amended`) e descartes operacionais:

<p align="center">
  <img src="docs/c4/horalis-timeline-2019-2025.svg" alt="Linha do tempo evolutiva das 14 ADRs da Horalis (2019–2025)" width="100%" />
</p>

---

## Arquitetura atual (Diagramas C4)

Os diagramas abaixo retratam exclusivamente o **estado atual do HEAD** (monólito Laravel 10 + Blade + API REST v1 com Sanctum, PostgreSQL em schema único com `tenant_id` no AWS RDS, Redis no ElastiCache, anexos no Amazon S3, lembretes via WhatsApp Cloud API com fallback Twilio SMS e monitoramento no Sentry — **sem** e-mail/SMTP e **sem** GraphQL). Os fontes oficiais em PlantUML estão em [`docs/c4/`](docs/c4/).

### C4 Nível 1 — Contexto ([`horalis-c1.puml`](docs/c4/horalis-c1.puml))

<p align="center">
  <img src="docs/c4/horalis-c1.svg" alt="Diagrama C4 Nível 1 — Contexto do Horalis" width="100%" />
</p>

### C4 Nível 2 — Containers na AWS ([`horalis-c2.puml`](docs/c4/horalis-c2.puml))

<p align="center">
  <img src="docs/c4/horalis-c2.svg" alt="Diagrama C4 Nível 2 — Containers do Horalis na AWS" width="100%" />
</p>

<details>
<summary><strong>Ver C4 Nível 3 — Componentes internos da aplicação Laravel (16 componentes)</strong> · fonte em <code>docs/c4/horalis-c3.puml</code></summary>

<br />

<p align="center">
  <img src="docs/c4/horalis-c3.svg" alt="Diagrama C4 Nível 3 — Componentes da aplicação Horalis" width="100%" />
</p>

</details>

---

## Ferramentas de IA usadas e o papel de cada uma

| Ferramenta | Papel |
|---|---|
| **OpenCode** (agente de IA de código, modelo DeepSeek V4 Pro) | Conduziu todo o trabalho: leu os rastros e o código, mapeou o `git log` contra as decisões, redigiu as ADRs, o índice, o HLD, os três diagramas C4 e este README. |
| **Terminal (git)** | Não é IA, mas foi o *freio* da IA: cada hash e caminho citado numa ADR foi verificado com `git cat-file -e <hash>` e `git log --oneline -- <caminho>` antes de entrar no texto. Nenhuma citação entrou sem passar por isso. |
| **PlantUML (`java -jar plantuml.jar -checkonly`)** | Validou a sintaxe dos três diagramas C4 com o mesmo comando que o avaliador usa, desde o primeiro nível (a dica do enunciado: não deixar a compilação para o fim). |
| **Plugins do professor** (gerador de ADRs e de C4) | **Não usei.** O próprio enunciado alerta que o gerador de ADRs entrega status traduzidos, datas noutro formato e sem citações de commit, e que o gerador de C4 parte de um FDD que este repositório não tem. Escrevi as ADRs e os diagramas diretamente, no formato exigido. |

---

## Como organizei o trabalho

1. **Rastros primeiro** — comecei pelo `contexto/LEIA-ME.md` (como ele próprio pede) e li todos os rastros: as duas atas, o e-mail da DPO e os dois canais do Slack. Anotei cada decisão, data, autor e motivo aparente.
2. **Depois o documento de 2019 e o postmortem** — `docs/ARQUITETURA.md` (o retrato de 2019) e `docs/postmortems/2022-04-12-deploy-travado.md` (o incidente que derrubou o modelo de schema por clínica).
3. **Histórico completo do git** — os 163 commits do repositório base (161 de 2019-04 a 2025-11, mais os 2 de 2026 que trazem `contexto/` e o enunciado), em ordem cronológica, com autor, data e arquivos tocados (`git log --format=...` + `git show --stat`). Montei a linha do tempo real e para cada decisão candidata anotei o primeiro registro (discussão ou commit) e o último commit que a implementa.
4. **Código no HEAD** — rotas, `composer.json`, `config/`, models, commands, jobs, migrations e `docker-compose.yml`, para separar o que existe hoje do que deixou de existir. Aqui caíram as primeiras armadilhas (ver [Erros capturados](#erros-da-ia-que-peguei--e-a-evidência-que-denunciou-cada-um)).
5. **Tabela de candidatas** — cruzei rastros × histórico × código e separei: (a) decisões estruturais que virariam ADR; (b) candidatas que não pediam ADR, analisadas pela regra dos 3 Es.
6. **Escrita das ADRs** — em ordem cronológica, no formato MADR com títulos em português, cada uma com contexto, opções, decisão, consequências, evidências (hash + caminho + rastro) e `Needs Input` onde as fontes não respondem. Onde as fontes divergiam (a unificação do banco), a ADR registra a divergência e a fonte adotada.
7. **Índice (`docs/adrs/README.md`)** — linha do tempo, grafo Mermaid das relações e a lista dos candidatos descartados com a justificativa pelos 3 Es.
8. **HLD (`docs/HLD.md`)** — retrato do HEAD, seção por seção, com links para as ADRs vigentes.
9. **C4 (`docs/c4/`)** — C1 → C2 → C3, com `-checkonly` rodando já no primeiro nível.
10. **Validação final** — os comandos do avaliador: `git cat-file -e` para todo hash citado, `git log --oneline --` para todo caminho citado, `git merge-base --is-ancestor` e o `git diff --stat` que garante que nada fora de `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e `README.md` mudou.
11. **Revisão contra os critérios de aceite** — reli cada ADR contra as fontes e contra a regra de uma decisão por ADR. As duas ADRs que juntavam decisões (SMS + interface de canais; versão da API + Sanctum) viraram quatro, e as seguintes foram renumeradas. Corrigi trechos que davam como resolvido o que a fonte registra de outro jeito: o `withoutOverlapping`, que "entra junto" com a fila, e a conversão dos dados legados, que a ata de 2022-05-20 registra como pendente. Também passei a registrar como **Needs Input** o que a implementação fez diferente da decisão ou sem rastro (o job de lembrete sem o tenant no payload, a configuração de proxy desfeita no upgrade de 2023, a saída do e-mail), e alinhei o C4 ao HLD (paciente no C1 e no C2, S3 como container, nada de tecnologia sem fonte).

---

## Prompts que escrevi para conduzir a IA

Estes são os prompts de trabalho que usei nas etapas centrais (adaptados do fluxo acima):

### 1. Levantamento de decisões a partir do histórico

```text
Leia o git log completo deste repositório (sem truncar: são 161 commits de 2019-04 a 2025-11)
e produza uma tabela de DECISÕES candidatas. Para cada uma, preencha:

- título da decisão;
- primeiro registro nas fontes (data + commit OU rastro, o que vier antes);
- commits que a implementam (hash curto + data + mensagem);
- últimos commits que mexem nela (implementação/fix);
- arquivos que evidenciam (caminhos que existem no HEAD ou que existiram em algum commit da main);
- rastros que a mencionam (ata, e-mail, Slack, ARQUITETURA.md, postmortem) com a data da mensagem.

Regra: nada entra na tabela sem hash e/ou rastro. Se uma decisão não tiver discussão
registrada, marque "motivo: não registrado" em vez de inventar um.
```

### 2. Verificação de evidências de cada ADR antes de aceitar o rascunho

```text
Para cada ADR escrita, confira no repositório, antes de me entregar:

1. todo hash citado existe? (git cat-file -e <hash> termina sem erro)
2. todo caminho citado existe no HEAD ou em algum commit da main?
   (git log main --oneline -- <caminho> não pode voltar vazio)
3. a data da ADR coincide com a data de um commit OU de um rastro citado nela?
4. o que a ADR afirma como "estado atual" existe no HEAD? (não confie no docs/ARQUITETURA.md,
   que é de 2019)
5. toda afirmação de motivo tem fonte? Se não tem, vira Needs Input — não vira frase afirmativa.
```

### 3. Checagem do retrato atual contra o HEAD (para HLD e C4)

```text
Monte a lista do que existe HOJE no HEAD (rotas, composer.json, config, migrations,
docker-compose.yml, commands, jobs) e a lista do que existia ANTES e saiu (use o git log
com --diff-filter=D e os commits de remoção). O HLD e os diagramas C4 só podem descrever
a primeira lista; qualquer menção à segunda entra como história, com link para a ADR.
```

---

## Erros da IA que peguei — e a evidência que denunciou cada um

> [!WARNING]
> A IA preenche lacunas com o que soa razoável; o trabalho foi encontrar cada uma dessas lacunas contra o código e o git. Os quatro erros abaixo aconteceram de verdade durante este trabalho, foram pegos por evidência e corrigidos.

### 1. Tratei o `docs/ARQUITETURA.md` (2019) como vigente

O primeiro rascunho do HLD e do C2 incluía envio de e-mail (SMTP) como parte atual do sistema, porque o documento de 2019 descreve os lembretes por e-mail.

- **Evidência que denunciou:** o commit `5b4aca3` (2023-12-05, "remove canal de e-mail dos lembretes") apaga `app/Lembretes/Canais/EmailCanal.php`; o `config/lembretes.php` do HEAD tem canais apenas `whatsapp` e `sms`; um `grep -r "Mail::" app/` no HEAD não acha uso; e o `docker-compose.yml` atual não tem mailhog (removido no commit `9ca4b39`, 2024-06-11).
- **Correção:** HLD e C4 sem SMTP/mailhog; e-mail aparece só como história nas ADRs 001, 003, 005, 006 e 014.

### 2. Tomei a fala da Helena (2023) como motivo da unificação do banco

O rascunho da ADR-013 usava a mensagem do Slack de 2023-10-17 ("a unificação do banco foi pra economizar no RDS") como o porquê da decisão.

- **Evidência que denunciou:** a ata de 2022-05-20 registra explicitamente que a economia **não** foi o motivo — *"Não foi motivo da escolha; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy"*.
- **Correção:** a ADR-013 registra a divergência entre as duas fontes e adota a ata (documento contemporâneo, redigido na reunião por um participante), citando também o aviso do `contexto/LEIA-ME.md` de que *"as pessoas falam de memória"*.

### 3. Datei a decisão do monólito pelo commit inicial (2019-04-01)

O rascunho da ADR-001 usava `2019-04-01`, a data do commit "remove frontend do skeleton, vamos de blade puro".

- **Evidência que denunciou:** a ata do kickoff técnico é de **2019-04-02** e é o registro da decisão com os motivos e a alternativa rejeitada; os commits de 01/04 são a preparação do projeto, anteriores ao registro formal.
- **Correção:** ADR-001 datada em `2019-04-02` (a ata), com os dois commits de 01/04 citados como evidência.

### 4. Assumi que a API do app era GraphQL, seguindo o plano de 2019

O `docs/ARQUITETURA.md` planejava "App do paciente em React Native, consumindo uma API GraphQL"; um rascunho inicial levou o plano ao pé da letra.

- **Evidência que denunciou:** `routes/api.php` no HEAD é REST com prefixo `v1`; o Slack de 2021-02-17 registra a decisão "REST, /api/v1, Sanctum" — sem nenhuma menção a GraphQL.
- **Correção:** a ADR-007 registra a escolha REST com as opções discutidas em 2021 e marca como **Needs Input** o abandono do GraphQL (nenhuma fonte explica quando nem por quê).

---

## Onde está cada parte (ordem de leitura sugerida)

| Ordem | Artefato | O que contém |
|---|---|---|
| **1** | [`docs/adrs/README.md`](docs/adrs/README.md) | **Comece por aqui:** índice cronológico das 14 ADRs, grafo de relações em Mermaid e os 7 candidatos descartados pela regra dos 3 Es. |
| **2** | [`docs/adrs/` (ADR-001 a ADR-014)](docs/adrs/) | As 14 decisões em ordem cronológica no formato MADR, com status, data, relações, evidências (hash + caminho + rastro), divergências registradas e marcações **Needs Input**. |
| **3** | [`docs/HLD.md`](docs/HLD.md) | Retrato completo do sistema como está no HEAD (objetivo, arquitetura, componentes, fluxos, dados, APIs, escalabilidade, segurança, observabilidade e riscos), linkando as ADRs vigentes. |
| **4** | [`docs/c4/`](docs/c4/) | Diagramas C4 níveis 1 (contexto), 2 (containers) e 3 (componentes da aplicação) em PlantUML (`*.puml`) e suas visualizações em SVG. |

> [!NOTE]
> **Convenções:** tudo o que uma ADR afirma sobre motivos tem fonte citada; o que as fontes não respondem está marcado como **Needs Input** dentro da própria ADR; o que mudou desde 2019 está registrado como história (status `Superseded` ou nota), nunca como estado atual.
