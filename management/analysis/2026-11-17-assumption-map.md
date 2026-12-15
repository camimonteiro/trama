# Mapa de suposições e hipóteses iniciais

- **Card:** [#6](https://github.com/camimonteiro/trama/issues/6) · Fase 0, Enquadrar
- **Pessoas:** Camille Monteiro e Lucas Sampaio (rascunho preparado com apoio de agente de AI)
- **Status:** **rascunho, aberto à contribuição do Lucas** (PR [#32](https://github.com/camimonteiro/trama/pull/32)).
  - **2026-11-17:** apresentado na [weekly](../rituals/2026-11-17-weekly.md); a priorização ficou para depois do contexto e do desk research.
  - **2026-11-24:** evidência atualizada com o [desk research](2026-11-17-desk-research-data-informed-design.md) (#8). As formas de teste foram ajustadas ao [DDR-0004](../decisions/DDR-0004-lean-discovery-desk-research-prototyping.md), que trocou entrevistas por protótipos e testes de conceito.
  - **2026-12-14:** na [weekly de 07/12](../rituals/2026-12-07-weekly.md), o Lucas revisou o mapa e trouxe quatro suposições novas (S-15 a S-18). Outras duas surgiram na conversa (S-19 e S-20). As notas de S-07, S-12 e S-13 foram atualizadas com o [benchmark](2026-12-14-competitive-benchmark.md) e a discussão. A classificação das novas é proposta, para o Lucas conferir na review.
  - **2026-12-14:** na [weekly de 14/12](../rituals/2026-12-14-weekly.md), o Lucas mostrou as cinco necessidades do PR [#44](https://github.com/camimonteiro/trama/pull/44). Quatro já eram S-15 a S-18, e a quinta entrou como S-21.
  - **2026-12-15:** na [1ª mentoria](../rituals/2026-12-15-mentoring.md), o Danilo destacou a rastreabilidade de decisões, que entrou como S-22. Ele também considerou que dar contexto ao modelo basta para a design bible ([ADR-0018](../decisions/ADR-0018-design-bible-context-and-skills.md)); isso apoia a S-12 como opinião de especialista, sem mudar a evidência.
  - As classificações continuam sendo proposta. As hipóteses de trabalho estão no [brief](../vision/brief.md).

## Objetivo
Deixar explícito o que acreditamos sobre a ideia: quem tem a dor, qual dor, por que AI e por que dados/embasamento. Depois, separar o que é mais arriscado e tem menos evidência, para orientar o [plano de pesquisa do discovery](../research/2026-11-discovery/plan.md).

## Método
- **Mapeamento de suposições** em três categorias:
  - **desejabilidade:** as pessoas querem isso?
  - **viabilidade:** faz sentido como produto ou negócio?
  - **factibilidade:** conseguimos construir?

  É a mesma divisão de *Testing Business Ideas* (David J. Bland e Alex Osterwalder, 2019).
- Cada suposição recebe duas notas:
  - **Risco**: quanto o projeto sofre se ela estiver errada (alto, médio, baixo).
  - **Evidência**: o quanto já sabemos (nenhuma, fraca, moderada, forte). Fonte secundária sozinha chega no máximo a *moderada*: ela não valida a suposição, só aumenta ou reduz a confiança.
- O que tiver **risco alto e evidência nenhuma ou fraca** é prioridade para teste.
- **De onde saíram as suposições:**
  - a ideia no [brief](../vision/brief.md);
  - as perguntas e os stickies das páginas "Strategy" e "Design Plan" do board do FigJam ([link](https://www.figma.com/board/H3yLVSmrjKlMDxO1DOYMgW/Projeto));
  - as motivações da dupla na seção "Team" do board;
  - as questões abertas.
- **Evidência:** códigos F1–F11 são as fontes do [desk research](2026-11-17-desk-research-data-informed-design.md#fontes).

## Suposições

### Desejabilidade: quem tem a dor e qual dor
| ID | Suposição | Fonte | Risco | Evidência (24/11) | Como testar |
|---|---|---|---|---|---|
| S-01 | Product designers têm dificuldade de embasar decisões de interface com dados, métricas, pesquisa e heurísticas. | Ideia do brief; motivações da dupla (seção Team) | alto | **moderada**: 63% citam falta de tempo como maior desafio para pesquisar (F3); 18% não sabem se as mudanças de design foram melhorias (F1); analytics feitos para marketing, não para UX (F2) | Teste de conceito (#20) |
| S-02 | A dor mais forte é **defender e negociar** decisões com stakeholders, mais do que descobrir o que fazer. | Seção Team: "negociar e influenciar melhor os projetos" | alto | **nenhuma**: nenhuma fonte trata disso | Teste de conceito (#20): usar uma decisão real que já foi contestada |
| S-03 | Existe um público definível de designers com essa dor: por senioridade, tipo de empresa ou acesso a dados. | Board "Strategy" (Público); stickies "Usuários" e "Tamanho do público (Brasil x mundo)" | alto | **fraca**: no Brasil, os mais engajados com AI são designers de produto plenos e seniores, em empresas de tecnologia (F11) | Recrutamento dos testes de conceito (#20) |
| S-04 | Designers querem o embasamento **dentro do fluxo de craft**, sem ir para outra ferramenta. | Ideia ("conectar craft e dados"); [OQ-010](../open-questions.md) | médio | **nenhuma** | Teste de conceito do sandbox (#20, [DDR-0005](../decisions/DDR-0005-mvp-scope-prototype-copilot.md)) |
| S-15 | Dar acesso e facilidade para compartilhar o conhecimento de pesquisa e design com a organização toda é um dos maiores desafios atuais de pesquisa e design. | Lucas, [weekly de 07/12](../rituals/2026-12-07-weekly.md) (FigJam) | médio | **fraca**: o [benchmark](2026-12-14-competitive-benchmark.md) mostra repositórios de pesquisa (Dovetail, Condens) tentando resolver isso, mas trata a fragmentação como hipótese, não como dor medida | Teste de conceito (#20): como o time encontra o que já se sabe hoje |
| S-16 | Muitos projetos não têm dados suficientes para embasar decisões de design, e as ferramentas atuais supõem que os dados existem. | Lucas, [weekly de 07/12](../rituals/2026-12-07-weekly.md) (FigJam) | alto | **nenhuma** fora da experiência da dupla. A Camille concorda, mas diz que depende do porte da empresa e do momento do produto: no início, o embasamento é teórico (heurísticas), e os dados vêm depois | Teste de conceito (#20): que dados o participante tem de fato |
| S-17 | Levantar e organizar dados está desconectado da gestão do projeto: as ferramentas de dados não se conectam ao problema do projeto, e alguém precisa fazer essa ponte. | Lucas, [weekly de 07/12](../rituals/2026-12-07-weekly.md) (FigJam) | médio | **fraca**: o benchmark mostra categorias separadas (analytics, repositório, gestão), mas não mede a dor. Na conversa, a ponte costuma ser papel do PM ou do designer | Teste de conceito (#20), com PMs e "builders" além de designers ([OQ-018](../open-questions.md)) |
| S-18 | Designers e pesquisadores querem entender, com mais confiança, o que impactou as métricas do produto. O problema é menos a falta de dados e mais a falta de conexão entre eles. | Lucas, [weekly de 07/12](../rituals/2026-12-07-weekly.md) (FigJam) | médio | **fraca**: 18% não sabem se as mudanças de design foram melhorias (F1). Na conversa, pareceu mais relevante para startups, onde uma pessoa acumula funções, do que para empresas grandes | Fase Concept; teste de conceito (#20) |
| S-21 | A gestão do projeto e a gestão dos dados fazem parte da mesma jornada: ao criar um projeto, a pessoa quer ver de onde vêm os dados e ligar tarefas e artefatos a eles. | Lucas, [weekly de 14/12](../rituals/2026-12-14-weekly.md) (5ª necessidade do PR [#44](https://github.com/camimonteiro/trama/pull/44)) | médio | **fraca**: o benchmark mostra as categorias separadas e sugere o "projeto como unidade de contexto" (implicação 1), mas não mede a dor | Teste de conceito (#20), com PMs e builders ([DDR-0007](../decisions/DDR-0007-primary-audience-builders.md)) |
| S-22 | Builders querem rastrear de onde veio cada decisão de produto (quem decidiu, por quê e com base em quê), inclusive em conversas fora das ferramentas de design, como no Slack. | Danilo Campos, [1ª mentoria](../rituals/2026-12-15-mentoring.md) | médio | **nenhuma** além da opinião do mentor. Conversa com a "memória das decisões" do [benchmark](2026-12-14-competitive-benchmark.md) (implicação 5) | Pesquisa de conceito de janeiro (#20): perguntar como o time descobre hoje por que uma decisão foi tomada |

### Desejabilidade: por que AI
| ID | Suposição | Fonte | Risco | Evidência (24/11) | Como testar |
|---|---|---|---|---|---|
| S-05 | Designers confiam numa recomendação gerada por AI o bastante para usá-la numa decisão, desde que ela mostre as fontes. | Ideia (ferramenta de AI) | alto | **fraca**, e o risco aumentou. A confiança hoje é baixa: só 32% dizem que podem confiar na saída da AI (F4). Mostrar a origem é necessidade apontada em F6 e F7. Ainda não sabemos se mostrar a fonte *resolve* a confiança. | Teste de conceito (#20): comparar a recomendação com e sem a fonte |
| S-06 | A AI reduz o esforço de juntar dados e pesquisa a ponto de mudar o hábito de quem hoje não embasa decisões. | Ideia; board "Strategy" (Entrega de valor: "Melhora a experiência?") | alto | **fraca**: o esforço é a barreira principal (F3, 63%); 78% sentem ganho de eficiência com AI (F4). Não há evidência de mudança de hábito. | Teste de conceito (#20) |

### Viabilidade: valor e diferenciação
| ID | Suposição | Fonte | Risco | Evidência (24/11) | Como testar |
|---|---|---|---|---|---|
| S-07 | Há espaço para diferenciação frente às ferramentas de AI para designers que já existem. | Board "Strategy" (Entrega de valor: "estratégia de diferenciação"); "Concorrentes" | alto | **fraca**: nenhuma fonte descreve uma ferramenta que ligue a decisão de design ao embasamento (implicação do #8). O [benchmark](2026-12-14-competitive-benchmark.md) (#9, 14/12) também não encontrou: Productboard é o mais próximo (liga feedback a decisões de produto), mas, para o Lucas, não conecta o design com clareza. Faltam os players de prototipação com AI (AI do Figma, Lovable), e toda ferramenta de dados deve ganhar o próprio agente ([weekly de 07/12](../rituals/2026-12-07-weekly.md)) | Benchmark (#9, completar com prototipação com AI); fase Concept |
| S-08 | "Experiência" e "dados proprietários" são diferenciais defensáveis. | Board "Design Plan" (Proposta de valor) | médio | **nenhuma** | Benchmark (#9); fase Concept |
| S-09 | Alguém (o designer ou a empresa) perceberia valor suficiente para adotar ou pagar. | Board "Strategy" (Problema de negócio); "Design Plan" (Monetização) | médio | **fraca**, com alerta: 60% usam AI em contas pessoais e só 7% estão em empresas com integração avançada (F11). Isso sugere uma adoção que começa pelo designer, não pela empresa. | Fase Concept |
| S-19 | Empresas não trocam as ferramentas que já usam (Jira, GitHub, Google Drive, analytics), mas assinariam um agente que se conecta a elas. | Camille e Lucas, [weekly de 07/12](../rituals/2026-12-07-weekly.md) | alto | **nenhuma**. Há um alerta em F11: só 7% estão em empresas com integração avançada de AI, o que sugere adoção pelo designer, não pela empresa | Fase Concept; teste de conceito (#20) |
| S-20 | O principal diferencial é a curadoria de embasamento (a "design bible"): qualquer empresa poderia montar um agente parecido, mas times enxutos e autônomos não têm tempo nem gente para curar e treinar um. | Camille, [weekly de 07/12](../rituals/2026-12-07-weekly.md) | alto | **nenhuma** | Fase Concept; teste de conceito (#20) com times de tamanhos diferentes ([OQ-018](../open-questions.md)) |

### Factibilidade: por que dados e como construir
| ID | Suposição | Fonte | Risco | Evidência (24/11) | Como testar |
|---|---|---|---|---|---|
| S-10 | Existem fontes públicas e confiáveis (heurísticas, pesquisas, benchmarks) suficientes para a AI embasar recomendações. | Board "Strategy" (Insumos); issue [#10](https://github.com/camimonteiro/trama/issues/10) | alto | **moderada**, com limite: há diretrizes pesquisadas, mas só uma parte pode ser automatizada com segurança. A Baymard automatiza 154 de 700+ diretrizes, as que passam de 95% de acerto (F8). | Mapeamento de fontes (#10) |
| S-11 | Dá para usar dados e métricas do produto do próprio usuário (analytics, pesquisas) com integração e privacidade viáveis. | Ideia ("dados, métricas") | alto | **fraca**, e o risco aumentou: 17% dos designers citam compliance e LGPD como preocupação, e o uso de AI em contas pessoais com dados sensíveis quebra a governança (F11) | Teste de conceito (#20): quais dados o designer tem; spike técnico |
| S-12 | Um modelo de AI de mercado, com contexto e fontes (sem treinamento próprio), entrega embasamento de qualidade suficiente. | Board "Strategy" (Insumos: "treinamento de modelos"); [ADR-0003](../decisions/ADR-0003-ai-agnostic-strategy.md) | alto | **fraca e contrária**: ferramentas de avaliação por AI acertam de 20% a 70% (F8); a precisão "plummets" quando o modelo julga qualidade (F8); a utilidade cai ao longo das iterações (F9). Detectar padrões funciona melhor (F8, F9). Na [weekly de 07/12](../rituals/2026-12-07-weekly.md), o Lucas apontou esta e a S-10 como o maior risco do projeto. A Camille propôs uma curadoria própria ("design bible") para "treinar" o agente; se isso for fine-tuning, contradiz a suposição ([OQ-017](../open-questions.md)). | Evals em `ai/evals/` comparando com a avaliação de especialistas |
| S-13 | Dois designers com apoio de AI constroem um MVP funcional no prazo, incluindo o backend para as chaves. | [ADR-0010](../decisions/ADR-0010-project-schedule.md); [OQ-005](../open-questions.md); [OQ-014](../open-questions.md) | médio | fraca. O escopo diminuiu com o [DDR-0005](../decisions/DDR-0005-mvp-scope-prototype-copilot.md) (só protótipos, sem código de produção) | Spike técnico no Marco 2. Na [weekly de 07/12](../rituals/2026-12-07-weekly.md), o Lucas sugeriu separar suposições sobre o projeto (como esta) das suposições sobre o usuário |
| S-14 | ~~Conseguimos recrutar designers suficientes para os perfis A e B até a semana 4 (07/12).~~ | [Plano de pesquisa](../research/2026-11-discovery/plan.md) | — | **suspensa**: o [DDR-0004](../decisions/DDR-0004-lean-discovery-desk-research-prototyping.md) tirou as entrevistas desta etapa | — |

## Matriz risco × evidência (14/12)
| | Evidência nenhuma | Evidência fraca | Evidência moderada |
|---|---|---|---|
| **Risco alto** | S-02, S-16, S-19, S-20 | S-03, S-05, S-06, S-07, S-11, S-12 | S-01, S-10 |
| **Risco médio** | S-04, S-08, S-22 | S-09, S-13, S-15, S-17, S-18, S-21 | — |

O que mudou em 14/12:
- **Entraram S-15 a S-21** (a S-21 na weekly de 14/12). Três delas são de risco alto sem evidência: S-16 (projetos sem dados), S-19 (assinar um agente em vez de trocar de ferramenta) e S-20 (curadoria como diferencial).
- **S-07 continua fraca.** O benchmark não achou concorrente que ligue design e embasamento, mas ainda não olhou os players de prototipação com AI.
- A dupla precisa **escolher de 3 a 5 suposições** para validar ([weekly de 07/12](../rituals/2026-12-07-weekly.md)).

Matriz anterior (24/11): risco alto com evidência nenhuma, S-02; fraca, S-03, S-05, S-06, S-07, S-11, S-12; moderada, S-01, S-10. Risco médio com evidência nenhuma, S-04, S-08; fraca, S-09, S-13.

O que mudou de 17/11 para 24/11:
- **S-01 e S-10 ganharam evidência.** A dor e a disponibilidade de fontes têm apoio nas fontes secundárias.
- **S-05, S-11 e S-12 ficaram mais arriscadas.** A confiança na AI é baixa, há o risco de LGPD e a precisão dos modelos é baixa quando eles julgam qualidade.
- **S-02 continua sem nenhuma evidência.** É a suposição de alto risco mais "cega" do mapa.

## Hipóteses de trabalho
A proposta de 3 a 5 hipóteses está no [brief](../vision/brief.md#hipóteses). Ela consolida as suposições de alto risco (S-01, S-02, S-03, S-05, S-06, S-10, S-12). A **S-07** (diferenciação) entra quando o benchmark (#9) estiver pronto. O Lucas revisa e complementa no PR [#32](https://github.com/camimonteiro/trama/pull/32) (decisão colegiada, [ADR-0016](../decisions/ADR-0016-mandatory-pr-review-trial.md)).
