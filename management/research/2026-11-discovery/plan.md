# Plano de pesquisa — Discovery e pesquisa conceitual

- **Autoria:** Lucas Sampaio ([issue #7](https://github.com/camimonteiro/trama/issues/7))
- **Fonte:** board "Design Plan" no FigJam ([link](https://www.figma.com/board/H3yLVSmrjKlMDxO1DOYMgW/Projeto?node-id=47-26)). Primeira leitura em 2026-11-17; atualizado em 2026-11-24 com o board revisto depois das weeklies de 17/11 e 24/11.
- **Registro no repositório:** Camille Monteiro, com apoio de agente de AI
- **Cronograma:** [ADR-0017](../../decisions/ADR-0017-revised-project-schedule.md) (substitui o ADR-0010)

> Este arquivo transcreve o board, sem acrescentar nada. Campo vazio no board aparece aqui como `[A DEFINIR]`. Quando o board mudar, este arquivo precisa ser atualizado.

## O que mudou em 24/11
- **Sem pesquisa exploratória com entrevistas.** O discovery passa a ser desk research, ideação e prototipação rápida ([DDR-0004](../../decisions/DDR-0004-lean-discovery-desk-research-prototyping.md)). Saíram do board o "Plano de pesquisa (Exploratória)" (objetivo, amostra, hipóteses) e as entrevistas com os perfis A e B em dezembro.
- **Concept design vem antes da pesquisa.** Ele sobe para 30/11–04/12, e a 1ª mentoria apresenta esse conceito.
- **A pesquisa com pessoas usuárias vira pesquisa conceitual**, em janeiro, testando um protótipo.
- **Novas fases:** Discovery, Research e Definition, seguidas do refinamento do MVP. Elas substituem Discovery, Concept e Strategy.

## Pergunta de pesquisa
Quais perguntas precisamos responder para definir problema e público, e com quais métodos? (issue #7)

Resposta deste plano: primeiro desk research e contexto (público, necessidades, concorrentes), depois um conceito testado com pessoas usuárias numa pesquisa conceitual.

## Cronograma
| Semana | Datas | Fase | Etapa | O que acontece |
|---|---|---|---|---|
| 0 | 16–20/11/2026 | Discovery | — | Desk research ([#8](https://github.com/camimonteiro/trama/issues/8), concluído) |
| 1 | 23–27/11 | Discovery | Contexto | Público, Necessidades, Concorrentes, Desk Research |
| 2 | 30/11–04/12 | Discovery | Concept design | Proposta de valor, Monetização, Jornadas, Identidade |
| 3–4 | 07–18/12 | Discovery | Mentoria + Refinamento pós-mentoria | 1ª mentoria no início da semana de 07/12 |
| 5–6 | 21/12–01/01/2027 | — | Recesso | — |
| 7–8 | 04–17/01 | Research | Preparação da pesquisa e protótipo ([ADR-0019](../../decisions/ADR-0019-january-research-schedule.md)) | Research assets, protótipo |
| 9 | 18–22/01 | Research | Pesquisa conceitual ([ADR-0019](../../decisions/ADR-0019-january-research-schedule.md)) | Entrevistas (meta: 6) |
| 10 | 25–29/01 | Research | Análise | Principais insights |
| 11–12 | 01–12/02 | Definition | Mentoria + Revisão conceitual | 2ª mentoria no início da semana de 01/02 |
| 13–14 | 15–26/02 | Definition | Desenho da estratégia + MVP | MVP, Distribuição, Métricas de sucesso, Evolução |
| 15–17 | 01–19/03 | — | Mentoria + Refinamento (MVP) | 3ª mentoria no início da semana de 01/03 |

Notas de leitura do board:
- a numeração das semanas no board pula a 2 (a semana de 30/11 aparece como "3"). Aqui a numeração é contínua;
- os blocos Research e Definition aparecem com o ano "2026", mas as datas são de 2027;
- o board termina em 19/03. A entrega final (22/03 → 24/04) está no [roadmap](../../roadmap.md).

## Discovery (16/11 → 18/12/2026)

### Contexto (23–27/11)
| Bloco | Pergunta do board | Conteúdo no board | Card |
|---|---|---|---|
| Público | Para quem estamos projetando? | "Usuários"; "Tamanho do público (Brasil x mundo)" | [#18](https://github.com/camimonteiro/trama/issues/18) |
| Necessidades | Que problema estamos resolvendo? | [A DEFINIR] | [#18](https://github.com/camimonteiro/trama/issues/18) |
| Concorrentes | Que plataformas resolvem esse problema ou semelhante? | [A DEFINIR] | [#9](https://github.com/camimonteiro/trama/issues/9) |
| Desk Research | O que sabemos sobre o tópico? | "IA interfaces"; "Heurísticas de UX e IA"; "Ciclos de pesquisa e uso de dados quali e quanti" | [#8](https://github.com/camimonteiro/trama/issues/8) (concluído, [análise](../../analysis/2026-11-17-desk-research-data-informed-design.md)), [#10](https://github.com/camimonteiro/trama/issues/10) |

As hipóteses saem do mapa de suposições ([#6](https://github.com/camimonteiro/trama/issues/6), PR [#32](https://github.com/camimonteiro/trama/pull/32)).

### Concept design (30/11–04/12)
Card: [#16](https://github.com/camimonteiro/trama/issues/16).

| Bloco | Pergunta do board | Conteúdo no board |
|---|---|---|
| Proposta de valor | O que nosso app tem que ninguém mais tem? | "Experiência"; "Dados proprietários" |
| Monetização | O que traz monetização para o projeto? | [A DEFINIR] |
| Jornadas | Quais são as jornadas / JTBD chaves? | [A DEFINIR] |
| Identidade | Qual será o nome/identidade do projeto? | [A DEFINIR] (hoje: [DDR-0001](../../decisions/DDR-0001-temporary-name.md), nome temporário) |

### 1ª mentoria e refinamento (07–18/12)
- 1ª mentoria: apresentar o conceito inicial ao Danilo ([#21](https://github.com/camimonteiro/trama/issues/21)). O board não detalha a pauta.
- Refinamento pós-mentoria até 18/12 ([#36](https://github.com/camimonteiro/trama/issues/36)).

## Research (04/01 → 29/01/2027)

### Preparação da pesquisa (04–17/01, [ADR-0019](../../decisions/ADR-0019-january-research-schedule.md))
**Research assets** (do que precisamos?):
| Asset | Card |
|---|---|
| Metodologia | [#11](https://github.com/camimonteiro/trama/issues/11) |
| Roteiro | [#11](https://github.com/camimonteiro/trama/issues/11) |
| Agendas | [#12](https://github.com/camimonteiro/trama/issues/12) (recrutamento) |
| Tags para análise | [#11](https://github.com/camimonteiro/trama/issues/11) |
| Protótipo | [#37](https://github.com/camimonteiro/trama/issues/37) |

### Pesquisa conceitual (18–22/01, [ADR-0019](../../decisions/ADR-0019-january-research-schedule.md))
"Usuários — Meta: 6. Quem vamos entrevistar?" O board tem 6 vagas. O perfil das pessoas é [A DEFINIR] e depende do público definido no Contexto. Card: [#20](https://github.com/camimonteiro/trama/issues/20).

### Análise (25–29/01)
"Principais insights: o que encontramos com a pesquisa?" [A DEFINIR]. Card: [#15](https://github.com/camimonteiro/trama/issues/15). A síntese fica em `synthesis.md`, nesta pasta.

## Definition (01/02 → 26/02/2027)
- **2ª mentoria e revisão conceitual (01–12/02):** [#38](https://github.com/camimonteiro/trama/issues/38), [#39](https://github.com/camimonteiro/trama/issues/39). O formato da ferramenta ([#1](https://github.com/camimonteiro/trama/issues/1), [OQ-010](../../open-questions.md)) fecha aqui.
- **Desenho da estratégia + MVP (15–26/02):** [#19](https://github.com/camimonteiro/trama/issues/19).

| Bloco | Pergunta do board | Conteúdo no board |
|---|---|---|
| MVP | O que fica na primeira versão? | [A DEFINIR] |
| Distribuição | Qual será nossa estratégia de distribuição? | "Early adopters"; "Marketing" |
| Métricas de sucesso | O que acreditamos que é mais importante para o projeto? | [A DEFINIR] |
| Evolução | Como o produto evolui? | "Dados coletados dos usuários." |

## MVP (01/03 → 19/03/2027)
3ª mentoria ([#40](https://github.com/camimonteiro/trama/issues/40)) e refinamento do MVP ([#41](https://github.com/camimonteiro/trama/issues/41)). O jeito de prototipar depende da [OQ-013](../../open-questions.md).

## Issues encerradas nesta revisão
| Issue | Motivo |
|---|---|
| [#13](https://github.com/camimonteiro/trama/issues/13) Entrevistas exploratórias | Sem pesquisa exploratória ([DDR-0004](../../decisions/DDR-0004-lean-discovery-desk-research-prototyping.md)); as entrevistas viram pesquisa conceitual (#20) |
| [#14](https://github.com/camimonteiro/trama/issues/14) Survey | Não está no board |
| [#17](https://github.com/camimonteiro/trama/issues/17) Jornada atual e árvore de oportunidades | As jornadas/JTBD entram no Concept design (#16); a árvore de oportunidades não está no board |
