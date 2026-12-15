# Decisões

Registro curto e versionado das decisões do projeto, no formato ADR ([Michael Nygard](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions), [adr.github.io](https://adr.github.io)).

- **ADR** — Architecture/technical Decision Record: decisões técnicas e de processo.
- **DDR** — Design Decision Record: adaptação do ADR para decisões de design.

Numeração sequencial e independente por tipo. Arquivos: `ADR-0001-short-slug.md`. Uma decisão nunca é apagada: quando muda, a nova a **substitui** e a antiga recebe o status "substituída por".

Use o [`_template.md`](_template.md). Toda decisão costuma nascer de uma [questão aberta](../open-questions.md).

| ID | Título | Status |
|---|---|---|
| [ADR-0001](ADR-0001-product-stack.md) | Stack do produto: Vite + React + TypeScript | aceita |
| [ADR-0002](ADR-0002-hosting-github-pages.md) | Hospedagem no GitHub Pages via Actions | aceita |
| [ADR-0003](ADR-0003-ai-agnostic-strategy.md) | Estratégia agnóstica de AI | aceita |
| [ADR-0004](ADR-0004-git-workflow.md) | Fluxo git: branches, commits, PRs e proteção da main | aceita |
| [ADR-0005](ADR-0005-language-policy.md) | Política de idioma | aceita (títulos de PR: ver ADR-0009) |
| [ADR-0006](ADR-0006-project-management-github-projects.md) | Gestão no GitHub Projects | aceita |
| [ADR-0007](ADR-0007-public-repo-no-license.md) | Repositório público, sem licença por ora | aceita |
| [ADR-0008](ADR-0008-admin-merge-bypass.md) | Admin pode fazer merge de PR sem aprovação | aceita (uso restrito: ver ADR-0013) |
| [ADR-0009](ADR-0009-issue-and-pr-title-pattern.md) | Padrão de título de issues e PRs | aceita |
| [ADR-0010](ADR-0010-project-schedule.md) | Cronograma do projeto e marcos até a entrega de 24/04/2027 | substituída por [ADR-0017](ADR-0017-revised-project-schedule.md) |
| [ADR-0011](ADR-0011-claude-primary-agent-model-agnostic.md) | Claude como agente principal, projeto agnóstico de modelo | aceita |
| [ADR-0012](ADR-0012-async-communication-slack-threads.md) | Comunicação assíncrona em threads na DM do Slack | aceita |
| [ADR-0013](ADR-0013-admin-bypass-emergencies-only.md) | Bypass de admin só em emergências | aceita |
| [ADR-0014](ADR-0014-pr-review-local-testing.md) | Revisão de PR: teste local quando necessário | aceita |
| [ADR-0015](ADR-0015-github-desktop-git-client.md) | GitHub Desktop como cliente Git do time | aceita |
| [ADR-0016](ADR-0016-mandatory-pr-review-trial.md) | Review de PR obrigatória, em caráter de teste | aceita (em teste) |
| [ADR-0017](ADR-0017-revised-project-schedule.md) | Novo cronograma: Discovery, Research, Definition e MVP | aceita (Marco 2 ajustado pela ADR-0019) |
| [ADR-0018](ADR-0018-design-bible-context-and-skills.md) | Design bible por contexto e skills, sem treinar modelo | aceita |
| [ADR-0019](ADR-0019-january-research-schedule.md) | Cronograma de janeiro: duas semanas de preparação e prototipação | aceita |
| [DDR-0001](DDR-0001-temporary-name.md) | Nome temporário: Trama | aceita |
| [DDR-0002](DDR-0002-provisional-visual-identity.md) | Identidade visual provisória (terracota) | aceita |
| [DDR-0003](DDR-0003-decks-html-gsap.md) | Decks em HTML + GSAP em `site/decks/<name>/` | aceita |
| [DDR-0004](DDR-0004-lean-discovery-desk-research-prototyping.md) | Discovery enxuto: desk research e prototipação rápida | aceita |
| [DDR-0005](DDR-0005-mvp-scope-prototype-copilot.md) | Escopo do MVP: copiloto de design focado em protótipos | aceita |
| [DDR-0006](DDR-0006-ai-copilot-designer-decides.md) | A AI é copiloto: embasa e questiona, o designer decide | aceita |
| [DDR-0007](DDR-0007-primary-audience-builders.md) | Público primário: builders | aceita |
| [DDR-0008](DDR-0008-hybrid-path-project-as-knowledge.md) | Caminho híbrido: o agente com o projeto como conhecimento | aceita |
