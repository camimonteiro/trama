# Glossário

| Termo | Significado |
|---|---|
| ADR | Architecture/technical Decision Record — registro de decisão técnica |
| DDR | Design Decision Record — registro de decisão de design |
| OQ | Open Question — questão aberta em `open-questions.md` |
| Branch | Linha paralela de trabalho que não afeta a `main` até o merge |
| Commit | Um "salvamento" com descrição no histórico do git |
| PR (Pull Request) | Pedido para juntar uma branch à `main`, com review |
| Squash merge | Junta todos os commits do PR em um só na `main` |
| Ruleset | Regra do GitHub que protege uma branch (ex.: exige aprovação) |
| GitHub Actions | Automação que roda a cada evento (ex.: publicar o site) |
| GitHub Pages | Hospedagem estática do GitHub, onde o hub fica publicado |
| Agente de AI | Ferramenta de AI que lê e altera o repositório (Claude Code, Codex, Cursor…) |
| AGENTS.md | Arquivo de instruções lido por agentes de AI |
| Skill | Procedimento reutilizável para agentes, num `SKILL.md` |
| [Claude-only] | Marca de algo que só funciona no Claude Code |
| Design bible | Curadoria de embasamento (heurísticas, diretrizes, artigos) feita pela dupla para orientar o agente. Proposta na [weekly de 2026-12-07](rituals/2026-12-07-weekly.md). Entra no agente como contexto e skills, sem treinar modelo ([ADR-0018](decisions/ADR-0018-design-bible-context-and-skills.md)); critérios e conteúdo na [OQ-020](open-questions.md) |
| Builder | Pessoa que constrói produto acumulando papéis (design, gestão, engenharia, dados), por causa do achatamento dos cargos. Possível público ([OQ-018](open-questions.md)) |
