# DDR-0008 — Caminho híbrido: o agente com o projeto como conhecimento

- **Status:** aceita
- **Data:** 2026-12-15
- **Pessoas envolvidas:** Camille Monteiro, Lucas Sampaio, Danilo Campos (mentor)
- **Origem:** [OQ-016](../open-questions.md); [1ª mentoria](../rituals/2026-12-15-mentoring.md) (issue [#21](https://github.com/camimonteiro/trama/issues/21)); [conceito inicial](../analysis/2026-12-15-initial-concept.md) ([#16](https://github.com/camimonteiro/trama/issues/16))
- **Complementa:** [DDR-0005](DDR-0005-mvp-scope-prototype-copilot.md)

## Contexto
Na [weekly de 07/12](../rituals/2026-12-07-weekly.md), a dupla divergiu sobre a direção do produto:
- **Conceito 1:** um agente que se conecta às ferramentas do time, sem guardar dados.
- **Conceito 2:** uma plataforma de projeto com contexto próprio, tarefas e roadmap, onde o agente trabalha.

Na [weekly de 14/12](../rituals/2026-12-14-weekly.md), a dúvida ficou mais precisa: quanto de gestão de projetos entra no MVP. Os dois conceitos e um caminho intermediário foram levados à 1ª mentoria, com o mapa da estratégia de cada um ([rascunho da estratégia](../analysis/2026-12-15-initial-strategy-draft.md)).

## Decisão
O Trama segue um **caminho híbrido**: o agente especialista em design com o **mínimo de estrutura de projeto**, entendido como **conhecimento**, não como tarefas.
- **O projeto no MVP:**
  - criar projetos e dar contexto a eles;
  - talvez subir arquivos leves;
  - funciona também como repositório de conhecimento do time.
- **Conexões:** o produto se conecta ao que o time já usa (por exemplo, Slack e Amplitude) em vez de substituí-lo.
- **O que o agente faz com esse contexto:**
  1. ajuda a **construir** interfaces;
  2. **avalia** interfaces: aponta problemas, caminhos possíveis e por que algo é um problema;
  3. gera um **documento compartilhável** sobre as decisões de design, para o time e os stakeholders.
- **Fora do MVP:** tarefas, roadmap e gestão de projetos completa, como Jira ou Asana. A visão de tarefas fica para uma expansão futura.

## Alternativas consideradas
| Opção | Prós | Contras |
|---|---|---|
| Conceito 1: agente integrado, sem guardar dados | Menor esforço e custo; foco no diferencial | O valor depende sempre de outras ferramentas; sem projeto, falta o que norteia o trabalho |
| Conceito 2: plataforma de projeto com tarefas e roadmap | A pessoa começa no produto; o conhecimento circula | Concorre com Jira e Asana; custo de nuvem; escopo grande para o prazo |
| Caminho intermediário: agente + gestão dos artefatos gerados | Valor desde o primeiro uso | Podia ficar no meio, sem o papel de norte que o projeto tem |
| **Híbrido: agente + projeto como conhecimento (escolhida)** | Leva a visão de projeto que o mentor considera fundamental, sem entrar em gestão de tarefas; conecta o que já existe | O que é "o mínimo" de projeto ainda precisa ser desenhado; guardar contexto e arquivos tem custo e exige cuidado com LGPD (S-11) |

## Embasamento
- **Fato (1ª mentoria, 15/12):**
  - o mentor vê sentido num hub de conhecimento que centralize o que hoje está espalhado em várias ferramentas;
  - para ele, a visão de projeto é fundamental, porque o projeto norteia o produto;
  - o fluxo sugerido é: dados do projeto + design bible → interface → o agente aponta melhorias com base nas decisões tomadas.
- **Fato (acordo da dupla, mesma reunião):** "projeto" no MVP é conhecimento, não tarefas; tarefas ficam para depois.
- **Fonte secundária:** o [benchmark](../analysis/2026-12-14-competitive-benchmark.md) aponta o projeto como unidade de contexto (implicação 1) e a integração antes da substituição (implicação 7).
- **Hipóteses, não validadas:** S-15, S-17, S-19, S-21 e S-22 no [mapa de suposições](../analysis/2026-11-17-assumption-map.md). A pesquisa de conceito de janeiro vai testá-las.

## Consequências
- A [OQ-016](../open-questions.md) fecha. O refinamento do conceito ([#36](https://github.com/camimonteiro/trama/issues/36)) e o protótipo da pesquisa de janeiro ([#37](https://github.com/camimonteiro/trama/issues/37)) partem deste caminho.
- O escopo do MVP passa a incluir, além dos protótipos com versões do [DDR-0005](DDR-0005-mvp-scope-prototype-copilot.md):
  - o projeto como contexto;
  - a avaliação de interfaces;
  - o documento compartilhável de decisões.

  O resto do DDR-0005 continua valendo: sem código de produção, sem handoff, sem gestão de tarefas.
- Os mapas da estratégia precisam ser refeitos para o caminho híbrido, com o risco que pesa mais definido.
- Guardar contexto e arquivos leves reabre custo de armazenamento e privacidade (S-11), mesmo em escala menor que no conceito 2.
- Tarefas e roadmap podem voltar num novo DDR, depois do MVP.
