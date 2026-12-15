# Mentoria — 2026-12-15

**Participantes:** Danilo Campos (mentor), Camille Monteiro e Lucas Sampaio.
**Encontro:** 1ª de 3 mentorias do curso ([ADR-0017](../decisions/ADR-0017-revised-project-schedule.md)), marcada para 08h.
**Material:** [deck da 1ª mentoria](https://camimonteiro.github.io/trama/decks/first-mentoring/) (issue [#21](https://github.com/camimonteiro/trama/issues/21)), com o [conceito inicial](../analysis/2026-12-15-initial-concept.md) e o [rascunho da estratégia](../analysis/2026-12-15-initial-strategy-draft.md).
**Fonte desta ata:** resumo da reunião feito pela dupla. A transcrição não foi versionada.

## Pauta
As seis perguntas do deck:
1. Qual caminho seguir, e quanto de gestão de projetos entra no MVP?
2. Os mapas da estratégia estão certos? Qual risco pesa mais?
3. Design bible: treinar um modelo ou dar contexto?
4. Primeiro canal: web, plugin do Figma ou IDE?
5. Concorrentes que não estamos vendo.
6. "Builders" é amplo demais?

## Síntese
A dupla vai seguir por um **caminho híbrido**:
- **Não** será uma ferramenta de gestão de projetos completa, como Jira ou Asana.
- Terá o **mínimo de estrutura de projeto** para dar contexto às decisões de design.
- O foco é **conectar o que já existe** (por exemplo, Slack e Amplitude). Com esse contexto, o agente:
  1. ajuda a **construir** interfaces;
  2. **avalia** interfaces: aponta problemas, caminhos possíveis e por que algo é um problema;
  3. gera um **documento compartilhável** sobre as decisões de design, para o time e os stakeholders ficarem na mesma página.

## Discussão

### 1. Qual caminho, e quanto de gestão no MVP?
- **Danilo:**
  - faz sentido ter um **hub de conhecimento** que centralize informações hoje espalhadas em várias ferramentas;
  - a **visão de projeto** é fundamental: o projeto é o que norteia o produto (um artefato de design, um protótipo);
  - o fluxo é: dados do projeto + design bible (as skills do agente) → interface → o agente aponta melhorias com base nas decisões tomadas.
- **Dupla:**
  - no MVP, "projeto" significa **conhecimento**, não tarefas. O conhecimento serve para que as coisas sejam construídas;
  - a gestão mínima é criar projetos, dar contexto e, talvez, subir arquivos leves;
  - a visão de tarefas fica para uma expansão futura;
  - o produto também funciona como **repositório de conhecimento do time**.

### 2. Os mapas estão certos? Qual risco pesa mais?
**Em aberto.** O tema foi discutido, mas sem conclusão. A dupla evolui os mapas e define qual risco pesa mais antes da próxima conversa ([OQ-022](../open-questions.md)).

### 3. Design bible: treinar ou dar contexto?
- **Danilo:** **dar contexto basta.** Com modelos cada vez mais avançados, colocar os conhecimentos e as skills no contexto já resolve, sem treinar um modelo.
- **Dupla:**
  - o trabalho pesado passa a ser a **curadoria**: escolher os materiais que a AI precisa ver para dar o melhor direcionamento;
  - falta definir os **conceitos** para o agente, **quais tipos de dados** trazer, **como a AI entende** esses dados e **como fala** sobre eles;
  - criar **skills específicas** para esse contexto, incluindo skills de design system;
  - facilitar que o próprio time **crie skills de design** (do seu design system);
  - **ainda em aberto:** como medir se a curadoria é boa.

### 4. Primeiro canal
- **Danilo:** sugeriu **app desktop** como o caminho que talvez faça mais sentido.
- **Dupla:**
  - a **web** também segue como opção;
  - critério principal: o canal precisa ser a "casa" onde o produto consegue dar tudo de si e funcionar melhor;
  - plugin do Figma e IDE perderam força como primeiro canal;
  - próximo passo: explorar desktop e web, avaliando os dois ou fazendo ambos em paralelo.

### 5. Concorrentes que não vemos
- **Danilo:**
  - não citou concorrente direto;
  - o risco maior são as **ferramentas internas de empresas grandes**, que já fazem ou podem fazer algo parecido;
  - por isso, o público inicial deve ser **empresas pequenas, builders individuais ou times pequenos**.
- **Dupla (para discutir):**
  - empresas grandes também podem ser alvo, desde que o foco sejam **times específicos dentro delas**: é comum um time assinar uma ferramenta própria para resolver um problema;
  - um modelo possível é conectar com estruturas maiores (Slack, Amplitude) e manter o escopo em times pequenos.

### 6. "Builders" é amplo demais?
- **Danilo:**
  - **não é amplo demais**: faz sentido no contexto atual;
  - destacou a **rastreabilidade de decisões**, talvez conectada ao Slack, para entender de onde veio cada decisão.
- **Dupla:**
  - talvez seja preciso olhar os contextos específicos de cada background, mas considerando todas as pessoas como builders;
  - a ferramenta deve permitir que todos construam juntos e, no mínimo, entendam de onde veio cada decisão do produto, seja PM, dev, product designer ou outro builder: quem fez o quê e por quê.

### Ideias extras do Danilo
- **Onboarding:** uma pessoa nova no time já recebe tudo conectado e com contexto.
- **Rastreio de decisões via Slack:** puxar do Slack quem tomou cada decisão e por quê.

## Decisões (→ criar ADR/DDR)
| Decisão | Registro |
|---|---|
| Caminho híbrido: o agente + o mínimo de projeto como conhecimento (criar projeto, contexto, arquivos leves). Sem tarefas e roadmap no MVP. O agente constrói, avalia e documenta decisões de design | [DDR-0008](../decisions/DDR-0008-hybrid-path-project-as-knowledge.md); fecha a [OQ-016](../open-questions.md) e complementa o [DDR-0005](../decisions/DDR-0005-mvp-scope-prototype-copilot.md) |
| Design bible por contexto e skills sobre um modelo de mercado, sem treinar modelo | [ADR-0018](../decisions/ADR-0018-design-bible-context-and-skills.md); fecha a [OQ-017](../open-questions.md) |
| Cronograma de janeiro, decidido na [weekly de 14/12](2026-12-14-weekly.md): preparação da pesquisa e prototipação em 04–17/01, entrevistas na semana de 18 a 22/01 | [ADR-0019](../decisions/ADR-0019-january-research-schedule.md) |
| "Builders" não é amplo demais: o público primário se mantém | Reforça o [DDR-0007](../decisions/DDR-0007-primary-audience-builders.md) |

## Novas questões abertas (→ open-questions.md)
- **[OQ-010](../open-questions.md)** (atualizada): o primeiro canal agora fica entre app desktop e web.
- **OQ-020:** como medir se a curadoria da design bible é boa? Quais conceitos, tipos de dados e skills entram nela?
- **OQ-021:** times pequenos dentro de empresas grandes entram no público inicial?
- **OQ-022:** qual risco pesa mais na estratégia do caminho híbrido?
- **Nova suposição S-22** no [mapa de suposições](../analysis/2026-11-17-assumption-map.md): builders querem rastrear de onde veio cada decisão de produto (quem decidiu e por quê).

## Próximos passos
| O quê | Quem | Quando |
|---|---|---|
| Fazer o mapa da estratégia do caminho híbrido e definir qual risco pesa mais ([OQ-022](../open-questions.md), [#50](https://github.com/camimonteiro/trama/issues/50)) | Time | a combinar na próxima weekly |
| Refinar o conceito no caminho híbrido ([#36](https://github.com/camimonteiro/trama/issues/36)) | Time | até 18/12 ([roadmap](../roadmap.md)) |
| Definir critérios para medir a qualidade da curadoria ([OQ-020](../open-questions.md), [#51](https://github.com/camimonteiro/trama/issues/51)) | Time | a combinar na próxima weekly |
| Mapear conceitos, tipos de dados e skills do agente ([OQ-020](../open-questions.md), [#52](https://github.com/camimonteiro/trama/issues/52)) | Time | a combinar na próxima weekly |
| Explorar app desktop e web como primeiro canal ([OQ-010](../open-questions.md), [#53](https://github.com/camimonteiro/trama/issues/53)) | Time | a combinar na próxima weekly |
| Discutir o foco em times pequenos dentro de empresas grandes ([OQ-021](../open-questions.md), [#54](https://github.com/camimonteiro/trama/issues/54)) | Time | próxima weekly |
| Pesquisar se Perplexity e Lovable têm direcionamento de design (pendente da [weekly de 14/12](2026-12-14-weekly.md), [#55](https://github.com/camimonteiro/trama/issues/55)) | Camille | a combinar na próxima weekly |
| Preparar a pesquisa de conceito ([#11](https://github.com/camimonteiro/trama/issues/11)) e o protótipo ([#37](https://github.com/camimonteiro/trama/issues/37)) no caminho híbrido | Lucas e Camille | 04–17/01/2027 |
