# ADR-0018 — Design bible por contexto e skills, sem treinar modelo

- **Status:** aceita
- **Data:** 2026-12-15
- **Pessoas envolvidas:** Camille Monteiro, Lucas Sampaio, Danilo Campos (mentor)
- **Origem:** [OQ-017](../open-questions.md); [1ª mentoria](../rituals/2026-12-15-mentoring.md)

## Contexto
A "design bible" é a curadoria de embasamento (heurísticas, diretrizes, pesquisas) que faz o agente "já nascer formado em design" ([conceito inicial](../analysis/2026-12-15-initial-concept.md); [glossário](../glossary.md)). Na [weekly de 07/12](../rituals/2026-12-07-weekly.md), a Camille propôs "treinar" o agente sobre essa curadoria. Isso contradiz a S-12 e o [ADR-0003](ADR-0003-ai-agnostic-strategy.md), que supõem um modelo de mercado sem treinamento próprio. A pergunta foi levada à 1ª mentoria.

## Decisão
A design bible é entregue ao agente **como contexto e skills** sobre um modelo de mercado. **Não** vamos treinar nem fazer fine-tuning de modelo.
- **Curadoria:** o trabalho principal é escolher os materiais que o agente precisa ver.
- **Skills específicas:** o agente ganha skills para lidar com esse contexto, incluindo skills de design system.
- **Skills do time:** o produto deve facilitar que o próprio time crie skills de design a partir do seu design system.

## Alternativas consideradas
| Opção | Prós | Contras |
|---|---|---|
| Fine-tuning de um modelo sobre a curadoria | O conhecimento fica "dentro" do modelo | Custo, dados de treino e manutenção fora do alcance da dupla; prende o produto a um modelo, contra o [ADR-0003](ADR-0003-ai-agnostic-strategy.md); envelhece a cada modelo novo |
| **Contexto e skills sobre um modelo de mercado (escolhida)** | Acompanha a evolução dos modelos; troca de provedor sem refazer nada; a curadoria fica legível e editável | A qualidade depende da curadoria e da seleção do que entra no contexto; ainda não sabemos medir essa qualidade |

## Embasamento
- **Fato (1ª mentoria, 15/12):** para o mentor, dar contexto basta. Com modelos cada vez mais avançados, colocar conhecimentos e skills no contexto resolve, sem treinar um modelo.
- **Decisão anterior:** o [ADR-0003](ADR-0003-ai-agnostic-strategy.md) mantém o produto agnóstico de provedor, com chamadas pela interface `AIProvider`.
- **Alerta (fonte secundária):** a precisão da AI cai quando ela julga a qualidade de interfaces, com 20% a 70% de acerto (F8 no [desk research](../analysis/2026-11-17-desk-research-data-informed-design.md)). Por isso a S-12 continua de risco alto. A opinião do mentor é evidência de especialista, não um teste.

## Consequências
- A [OQ-017](../open-questions.md) fecha. O que fica em aberto vira a [OQ-020](../open-questions.md):
  - como medir se a curadoria é boa;
  - quais conceitos, tipos de dados e skills entram nela;
  - como a AI entende esses dados e como fala sobre eles.
- Os evals em `ai/evals/` passam a ser o lugar natural para medir a curadoria, comparando o agente com e sem ela.
- A curadoria vira trabalho contínuo do time, e o formato aberto de skills (SKILL.md), que o projeto já usa, é candidato natural para as skills do produto. Isso ainda é hipótese.
