# Brief

## Ideia (como foi descrita pelo time)
Uma ferramenta de AI para designers que conecta a criação de **craft** e de **interfaces** a **dados, métricas e embasamento de user experience e design**.

## Problema
> **Hipótese de 2026-12-14** ([#18](https://github.com/camimonteiro/trama/issues/18)). Sai do [mapa de suposições](../analysis/2026-11-17-assumption-map.md) e do [desk research](../analysis/2026-11-17-desk-research-data-informed-design.md). Ainda não foi validada com pessoas usuárias: isso é papel da pesquisa de conceito de janeiro ([#20](https://github.com/camimonteiro/trama/issues/20)).

Quem constrói produto digital toma decisões de interface sem o embasamento que gostaria de ter.
- **Falta tempo.** É a maior barreira para pesquisar, citada por 63% (F3).
- **Faltam dados ou eles não se conectam.** Muitos projetos não têm dados suficientes (S-16). Quando têm, eles ficam espalhados em ferramentas de pesquisa, analytics e gestão, desconectados do problema do projeto (S-17, S-21). Os analytics são feitos para marketing, não para UX (F2).
- **Não se sabe o que deu certo.** 18% não sabem se as mudanças de design foram melhorias (F1), e times querem entender com mais confiança o que mexeu nas métricas (S-18).
- **O conhecimento não circula.** O que se sabe sobre um projeto não circula na organização (S-15).

Sem embasamento, a decisão fica mais difícil de tomar e de defender (S-01, S-02). As ferramentas de AI genéricas não resolvem: é preciso dar a ótica de design a cada conversa, e só 32% dizem confiar na saída da AI (F4).

## Público
**Builders** ([DDR-0007](../decisions/DDR-0007-primary-audience-builders.md)): product designers, PMs e engenheiros que constroem produto digital e passam pelo design em algum momento.
- **Públicos secundários:** dependem do conceito. Na 1ª mentoria, a dupla escolheu o caminho híbrido ([DDR-0008](../decisions/DDR-0008-hybrid-path-project-as-knowledge.md)). Com o documento compartilhável de decisões, os stakeholders que leem esses documentos viram candidatos a público secundário; isso ainda é hipótese e será refinado na [#36](https://github.com/camimonteiro/trama/issues/36).
- **Porte da empresa:** pequenas e médias empresas e autônomos primeiro, como hipótese (H-05). Na [1ª mentoria](../rituals/2026-12-15-mentoring.md), o Danilo reforçou começar por empresas pequenas, builders individuais e times pequenos. Times pequenos dentro de empresas grandes estão em discussão ([OQ-021](../open-questions.md)).

## Hipóteses
> **Proposta de 2026-11-24**, consolidada a partir do [mapa de suposições](../analysis/2026-11-17-assumption-map.md) (S-xx) e do [desk research](../analysis/2026-11-17-desk-research-data-informed-design.md) (F1–F11). O Lucas revisa e complementa no PR [#32](https://github.com/camimonteiro/trama/pull/32) ([ADR-0016](../decisions/ADR-0016-mandatory-pr-review-trial.md)). Pelo [DDR-0004](../decisions/DDR-0004-lean-discovery-desk-research-prototyping.md), a validação acontece com protótipos e testes de conceito ([#20](https://github.com/camimonteiro/trama/issues/20)). Os limiares de sucesso estão `[A DEFINIR]` pela dupla.

| ID | Hipótese | Base | Como validar | Status |
|---|---|---|---|---|
| H-01 | **Acreditamos que** product designers deixam de embasar decisões de interface por falta de tempo e de domínio de dados, não por falta de interesse. Também acreditamos que um copiloto que reúne e interpreta o embasamento no momento da decisão reduz esse esforço. **Saberemos que é verdade quando**, no teste de conceito, designers apontarem tempo e dados como barreira e disserem que usariam o embasamento do protótipo numa decisão real. | S-01, S-06 · F1, F2, F3 | Teste de conceito (#20). Limiar: `[A DEFINIR]` | não validada |
| H-02 | **Acreditamos que** a dor mais forte é defender e negociar decisões com stakeholders, mais do que descobrir o que fazer. **Saberemos que é verdade quando** designers, diante de uma decisão real que já foi contestada, escolherem o embasamento "para argumentar" como o valor principal do copiloto. | S-02 · sem evidência nas fontes | Teste de conceito (#20) com uma decisão contestada trazida pelo participante. Limiar: `[A DEFINIR]` | não validada (a mais arriscada: nenhuma evidência) |
| H-03 | **Acreditamos que** designers só usam uma recomendação de AI numa decisão quando ela mostra a fonte e o grau de certeza. **Saberemos que é verdade quando** a mesma recomendação for aceita mais vezes com fonte e certeza visíveis do que sem elas. | S-05 · F4, F6, F7, F8 | Teste de conceito (#20) comparando as duas versões. Limiar: `[A DEFINIR]` | não validada |
| H-04 | **Acreditamos que** um modelo de AI de mercado, que aplica heurísticas e diretrizes já pesquisadas e se limita a detectar padrões (em vez de julgar livremente o que é "bom"), entrega recomendações confiáveis o bastante para o MVP. **Saberemos que é verdade quando** as recomendações coincidirem com a avaliação de especialistas num conjunto de telas, com poucos falsos positivos. | S-10, S-12 · F8, F9 | Evals em `ai/evals/` contra a avaliação de especialistas; mapeamento de fontes (#10). Limiar de acerto: `[A DEFINIR]` (referência: a Baymard exige 95% para automatizar uma diretriz, F8) | não validada (evidência contrária: 20–70% de acerto em F8) |
| H-05 | **Acreditamos que** o público inicial são builders (product designers, PMs e engenheiros) de pequenas e médias empresas e autônomos, que já usam AI por conta própria e não têm gente para curar um agente de design próprio. **Saberemos que é verdade quando** esse perfil se reconhecer nas dores de H-01 e H-02 nos testes de conceito mais do que pessoas de empresas grandes, e quando PMs e engenheiros relatarem a mesma dor que designers. | S-03, S-20 · F11 · [DDR-0007](../decisions/DDR-0007-primary-audience-builders.md) | Recrutamento e testes de conceito (#20) com perfis e portes variados. Primeira versão (até 14/12): product designers plenos e seniores em empresas de tecnologia | não validada |

A diferenciação frente às ferramentas existentes (S-07) entra como hipótese depois do canvas de estratégia e da mentoria. O [benchmark](../analysis/2026-12-14-competitive-benchmark.md) ([#9](https://github.com/camimonteiro/trama/issues/9)) já está pronto, e a [weekly de 07/12](../rituals/2026-12-07-weekly.md) levantou as candidatas: curadoria de embasamento (S-20) e conexão entre dados e design ([OQ-016](../open-questions.md)).

## Métricas de sucesso
[A DEFINIR]

## Fora de escopo
[A DEFINIR]
