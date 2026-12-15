# DDR-0006 — A AI é copiloto: embasa e questiona, o designer decide

- **Status:** aceita
- **Data:** 2026-12-07
- **Pessoas envolvidas:** Camille Monteiro, Lucas Sampaio
- **Origem:** [weekly de 2026-12-07](../rituals/2026-12-07-weekly.md), na discussão das suposições S-10 e S-12 do [mapa](../analysis/2026-11-17-assumption-map.md)

## Contexto
O [DDR-0005](DDR-0005-mvp-scope-prototype-copilot.md) definiu o MVP como um "copiloto de design", mas não disse até onde vai a autonomia da AI. Na weekly, o Lucas apontou que o maior risco do projeto é a qualidade do embasamento (S-10 e S-12): as fontes públicas e um modelo de mercado podem não bastar. O desk research mostra que ferramentas de avaliação por AI acertam de 20% a 70% quando julgam qualidade (F8) e que só 32% dos designers dizem confiar na saída da AI (F4).

## Decisão
O Trama é um **copiloto**, não um tomador de decisão:
- a AI **traz embasamento, sugere caminhos e levanta questionamentos** (dados, métricas, heurísticas, design system);
- **quem decide é o designer**, e é ele quem conduz a prototipação;
- o agente **funciona com ou sem contexto** e acerta mais quanto mais informação recebe. Quando falta informação, ele **diz o que falta** e o que conseguiria fazer com ela. Sem design system, por exemplo, trabalha com wireframes mais livres; com design system, segue as guidelines.

## Alternativas consideradas
| Opção | Prós | Contras |
|---|---|---|
| **Copiloto: AI embasa e questiona, designer decide (escolhida)** | Reduz o impacto de erros do modelo; combina com a confiança baixa na AI (F4); mantém o designer no centro | O valor depende de o designer usar o embasamento |
| AI decide e gera a solução de forma autônoma | Mais rápido | Precisão baixa ao julgar qualidade (F8); compete com geradores de protótipo; substitui o designer, o que a dupla não quer |
| Só exibir dados, sem sugerir | Menor risco de erro | Vira painel de analytics, sem o diferencial de embasamento |

## Embasamento
- **Fato (acordo da dupla na weekly de 2026-12-07):** a ferramenta não substitui o designer e não decide de forma autônoma. Ela dá um direcional e levanta questionamentos. Também ficou combinado o comportamento com pouca ou muita informação.
- **Fontes secundárias:** F4 (confiança baixa na AI) e F8 (precisão baixa ao julgar qualidade, melhor ao detectar padrões) do [desk research](../analysis/2026-11-17-desk-research-data-informed-design.md). A implicação 4 do [benchmark](../analysis/2026-12-14-competitive-benchmark.md) vai na mesma linha: distinguir evidência, interpretação e sugestão.
- **Hipótese, não decidido:** a qualidade vem de uma curadoria própria de embasamento (a "design bible"). Como construí-la (fine-tuning ou contexto/RAG) estava na [OQ-017](../open-questions.md); em 15/12 ficou decidido contexto e skills, sem treinar modelo ([ADR-0018](ADR-0018-design-bible-context-and-skills.md)).

## Consequências
- As respostas do agente precisam separar evidência, interpretação e sugestão, e mostrar a origem. Isso conversa com a [H-03](../vision/brief.md).
- A interface precisa deixar o designer aceitar, recusar ou ajustar sugestões. Isso vale para o protótipo da pesquisa conceitual ([#37](https://github.com/camimonteiro/trama/issues/37)).
- Os evals (`ai/evals/`) devem medir também se o agente reconhece quando falta contexto.
