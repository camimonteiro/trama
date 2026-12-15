# Estratégia inicial (rascunho): o mapa de cada conceito

- **Card:** [#19](https://github.com/camimonteiro/trama/issues/19) · Concept design
- **Pessoas:** Camille Monteiro e Lucas Sampaio. Rascunho da Camille, feito com apoio de agente de AI, para a 1ª mentoria (15/12, [#21](https://github.com/camimonteiro/trama/issues/21)).
- **Status:** **rascunho levado à 1ª mentoria** (15/12). A dupla escolheu o caminho híbrido ([DDR-0008](../decisions/DDR-0008-hybrid-path-project-as-knowledge.md)); o mapa dele ainda precisa ser feito (veja "Depois da mentoria"). O fechamento da #19 está previsto para 15–26/02 ([ADR-0017](../decisions/ADR-0017-revised-project-schedule.md)).
- **Base:**
  - [conceito inicial](2026-12-15-initial-concept.md) (os dois caminhos);
  - [brief](../vision/brief.md);
  - [mapa de suposições](2026-11-17-assumption-map.md);
  - [desk research](2026-11-17-desk-research-data-informed-design.md);
  - [benchmark](2026-12-14-competitive-benchmark.md);
  - [DDR-0005](../decisions/DDR-0005-mvp-scope-prototype-copilot.md), [DDR-0006](../decisions/DDR-0006-ai-copilot-designer-decides.md) e [DDR-0007](../decisions/DDR-0007-primary-audience-builders.md).

> Tudo aqui é **hipótese**. Nenhum item foi testado com pessoas usuárias. Campo em branco ou `[A DEFINIR]` é **alerta**, não erro: mostra onde falta informação para escolher.

## O framework
Usamos o **Mapa da Estratégia** do módulo *Desenho de Estratégia* do curso Salto (Aprender Design). Para o curso, estratégia é o conjunto de ações que se escolhe para resolver um problema complexo. O mapa tem quatro blocos:

1. **Terreno:** onde estamos. Empresa, negócio, portfólio, cliente, e mercado e atores.
2. **Problema complexo:** sintomas, dados e o *crux*, isto é, o problema central numa frase.
3. **Vetores:** as forças que agem sobre o problema (tendências, poder, recursos, cultura e vieses), cada uma **a favor (+)** ou **contra (−)**.
4. **Conjunto de ações:** as ondas (o que vem primeiro, depois e só então), as alternativas que consideramos e o que **não** vamos fazer.

Cada mapa fecha com a **narrativa da estratégia**, também do curso: "Considerando [3 pontos], nosso maior desafio é [problema]. Entre [A, B, C], escolhemos [A] porque [motivo]. Vamos primeiro [1], depois [2] e só então [3], abrindo mão de [X]." Para comparar os dois caminhos, somamos as perguntas do *Playing to Win*: onde jogar, como vencer e o que precisa ser verdade.

O material do curso usa casos reais de empresas, protegidos por confidencialidade. Este documento usa só a estrutura do framework, com o conteúdo do Trama.

## Terreno em comum
Empresa, cliente e parte do mercado são iguais nos dois conceitos. Muda o negócio, o portfólio e quem é concorrente.

| Bloco | O que sabemos |
|---|---|
| **Empresa** | Dois product designers num projeto de curso (Salto), sem capital nem engenheiro no time, em discovery. A premissa de sucesso ainda não dita: **validar o conceito com pessoas reais e entregar um MVP convincente até 24/04/2027**. Aprender vem antes de faturar. Recursos: tempo parcial, agentes de AI e um site estático sem backend ([OQ-005](../open-questions.md)). Cultura: trabalho assíncrono e documentado. |
| **Cliente** | Builders: designers, PMs e engenheiros que constroem e passam pelo design ([DDR-0007](../decisions/DDR-0007-primary-audience-builders.md)). No Brasil, 94% dos designers usam AI no trabalho (F11), mas só 32% dizem que podem confiar no resultado (F4). 63% citam falta de tempo como o maior desafio para pesquisar (F3). Tamanho do público (TAM, SAM, SOM): `[A DEFINIR]` ([OQ-019](../open-questions.md)). |
| **Mercado e atores (comum)** | Assistentes genéricos de AI, que o público já usa, muitas vezes em contas pessoais (F11). Ferramentas de prototipação com AI. Ferramentas de pesquisa e de métricas que estão ganhando agentes próprios ([benchmark](2026-12-14-competitive-benchmark.md)). Nenhuma referência do benchmark liga a decisão de design ao embasamento (S-07). Perplexity e Lovable ficaram de ser estudadas depois da mentoria. |

## Mapa do conceito 1: agente integrado

### 01 Terreno
- **Negócio:** assinatura do agente por assento, com conjuntos de funcionalidades por perfil. A adoção começa pela pessoa, não pela empresa: 60% dos designers usam AI em contas pessoais e só 7% estão em empresas com integração avançada (F11).
- **Portfólio:** um produto, o agente, com dois lados: o **motor** (a curadoria) e a **interface**. Canal inicial em aberto, com a web como hipótese ([OQ-010](../open-questions.md)).
- **Mercado e atores:** assistentes genéricos, AI das ferramentas de design e de prototipação, e agentes das ferramentas de dados. Oceano vermelho em "agente de AI". Pode haver um espaço azul em "agente com embasamento de design curado" (S-07, S-20), mas sem evidência ainda.

### 02 Problema complexo
- **Sintomas:** builders decidem interfaces sem tempo para pesquisar (F3), não sabem se as mudanças deram certo (F1) e não confiam na AI que já usam (F4).
- **Dados:** 63% sem tempo (F3); 18% não sabem se a mudança foi melhoria (F1); 32% confiam na AI (F4); avaliadores de interface por AI acertam de 20% a 70% (F8).
- **Crux:** **provar que um agente com curadoria de design dá um embasamento mais confiável que um modelo genérico, trabalhando sobre dados que ficam em ferramentas de terceiros.**

### 03 Vetores
| | A favor (+) | Contra (−) |
|---|---|---|
| **Tendências** | Protocolos como MCP facilitam conectar fontes. Os modelos de mercado melhoram sem custo para nós. Os cargos estão se achatando, e mais gente faz design sem formação na área. | Toda ferramenta de dados e de design vai ganhar o próprio agente. Modelos genéricos melhores podem diminuir o valor da curadoria. |
| **Poder** | A adoção é individual, e a pessoa decide a assinatura sem passar pela empresa (F11). | As plataformas controlam o acesso aos dados e podem fechar ou cobrar pela integração. |
| **Recursos** | Não hospeda dados: custo de nuvem baixo. O escopo cabe melhor em dois designers. | Precisa de backend para as chaves (OQ-005) e de integrações estáveis, sem engenheiro no time. |
| **Cultura** | Times não querem trocar de ferramenta, e o conceito não pede isso (S-19). | Confiança baixa na AI (F4) e preocupação com LGPD e governança (F11, S-11). |
| **Nossos vieses** | — | A Camille propôs este caminho e o conhece melhor. A dupla é de designers e pode subestimar o esforço técnico das integrações. |

### 04 Conjunto de ações
- **Onda 1 (MVP):** agente na web com a design bible; mostra as fontes e o que falta em cada resposta ([DDR-0006](../decisions/DDR-0006-ai-copilot-designer-decides.md)); protótipos com versões ([DDR-0005](../decisions/DDR-0005-mvp-scope-prototype-copilot.md)); contexto por upload e um conector. Foco em PMEs e autônomos (H-05).
- **Onda 2:** mais conectores (Drive, Jira, analytics), planos por perfil e um segundo canal (plugin do Figma ou da IDE).
- **Onda 3:** a curadoria da própria empresa (design system e diretrizes) somada à nossa, sugestão de métricas e empresas maiores.
- **Alternativas consideradas:** o conceito 2 e o caminho intermediário ([conceito inicial](2026-12-15-initial-concept.md)).
- **O que não vamos fazer:** hospedar os dados do time, gestão de tarefas e roadmap, código de produção e handoff.

### Onde jogar, como vencer e o que precisa ser verdade
- **Onde jogar:** builders em PMEs e autônomos, sem gente para curar um agente próprio.
- **Como vencer:** curadoria de design pronta e respostas que mostram de onde vieram, sobre as ferramentas que o time já usa.
- **O que precisa ser verdade:** a curadoria diferencia e um modelo de mercado basta (S-20, S-12); pessoas assinariam um agente em vez de trocar de ferramenta (S-19); mostrar as fontes resolve a confiança (S-05); dá para usar os dados do produto com privacidade (S-11).

### Narrativa
Considerando que builders decidem sem tempo para pesquisar, que já usam AI sem confiar nela e que não vão trocar de ferramenta, nosso maior desafio é provar que um agente com curadoria de design dá um embasamento mais confiável que um modelo genérico. Entre o agente integrado, a plataforma de projeto e o caminho intermediário, escolhemos o agente integrado porque concentra o esforço no diferencial e custa menos para manter. Vamos primeiro lançar o agente na web com a design bible e um conector, depois ampliar conectores e canais e só então somar a curadoria de cada empresa, abrindo mão de guardar os dados e o trabalho do time.

## Mapa do conceito 2: plataforma de projeto

### 01 Terreno
- **Negócio:** assinatura por espaço de trabalho ou por assento, com limite de armazenamento por projeto. A compra tende a ser do time ou da empresa, não só da pessoa.
- **Portfólio:** um espaço de projeto (contexto leve, artefatos, tarefas e roadmap) com o agente dentro dele. Canal: web.
- **Mercado e atores:** gestão de trabalho (Jira, Linear, Asana, ClickUp), gestão de produto (Productboard) e repositórios de pesquisa (Dovetail, Condens), todos no [benchmark](2026-12-14-competitive-benchmark.md). Oceano vermelho, com concorrentes grandes e que já estão adicionando AI.

### 02 Problema complexo
- **Sintomas:** o conhecimento de pesquisa e design não circula na organização (S-15); levantar dados é desconectado do projeto (S-17); é difícil saber o que mexeu nas métricas (S-18).
- **Dados:** a fragmentação entre pesquisa, métricas e trabalho aparece no benchmark: cada ferramenta cuida de uma parte. Ainda não temos dado externo sobre a dor em si (S-15, S-17 e S-21 têm evidência fraca).
- **Crux:** **convencer times a adotar mais um espaço de trabalho, num mercado em que ninguém troca de ferramenta, oferecendo o que as ferramentas de gestão não fazem: ligar os dados e as decisões de design ao projeto.**

### 03 Vetores
| | A favor (+) | Contra (−) |
|---|---|---|
| **Tendências** | O conhecimento está espalhado em muitas ferramentas (benchmark). Agentes funcionam melhor numa interface feita para eles, como os de código no Cursor. | As ferramentas de gestão também estão ganhando agentes. |
| **Poder** | Times pequenos e startups, com cargos acumulados, escolhem ferramentas com mais liberdade. | A empresa decide a ferramenta de gestão, e trocar o Jira é caro. A compra passa por mais gente. |
| **Recursos** | O projeto como unidade de contexto é uma necessidade apontada no benchmark (implicação 1). Com os dados dentro do produto, a retenção tende a ser maior. | Custo de nuvem e de armazenamento. LGPD mais pesada, porque o produto guarda dados. Escopo grande para dois designers (S-13). Concorrentes com muito capital. |
| **Cultura** | Times multidisciplinares querem um contexto comum (benchmark, implicação 6). | "Mais uma ferramenta": cansaço com a troca e a duplicação de trabalho (benchmark, implicação 7). |
| **Nossos vieses** | — | O Lucas propôs este caminho e o conhece melhor. A dupla vive a dor de gestão de projetos e pode supor que ela é de todos. |

### 04 Conjunto de ações
- **Onda 1 (MVP):** projetos com contexto leve (personas, hipóteses, dados por upload), o agente com a design bible, artefatos ligados ao contexto e tarefas simples.
- **Onda 2:** roadmap e tarefas completas, colaboração entre perfis (designer, PM, engenharia) e importação do Jira.
- **Onda 3:** repositório de conhecimento da organização e medição depois do lançamento (S-18).
- **Alternativas consideradas:** o conceito 1 e o caminho intermediário ([conceito inicial](2026-12-15-initial-concept.md)).
- **O que não vamos fazer:** competir na execução de tarefas com as ferramentas de gestão, código de produção, e empresas grandes no começo.

### Onde jogar, como vencer e o que precisa ser verdade
- **Onde jogar:** times pequenos e startups em que os builders acumulam papéis.
- **Como vencer:** um lugar só onde contexto, dados, decisões e trabalho ficam ligados, com um agente que "brilha" porque já tem o contexto do projeto.
- **O que precisa ser verdade:** a dor de conhecimento e de projeto existe e é forte (S-15, S-17, S-21); times aceitam adotar mais uma ferramenta; cabe no prazo (S-13); o custo de armazenamento é viável.

### Narrativa
Considerando que o conhecimento de design não circula, que os dados estão desconectados do projeto e que cada ferramenta cuida de uma parte, nosso maior desafio é convencer times a adotar mais um espaço de trabalho. Entre a plataforma de projeto, o agente integrado e o caminho intermediário, escolhemos a plataforma porque ela dá ao agente o contexto de que ele precisa e faz a pessoa começar pelo produto. Vamos primeiro lançar projetos com contexto leve, agente e artefatos, depois roadmap, colaboração e importação do Jira e só então o repositório de conhecimento da organização, abrindo mão de um MVP pequeno e de um custo de infraestrutura baixo.

## Comparativo

| | **Conceito 1: agente integrado** | **Conceito 2: plataforma de projeto** | **Caminho intermediário** |
|---|---|---|---|
| **Crux** | Provar que a curadoria dá um embasamento mais confiável que um modelo genérico | Convencer times a adotar mais um espaço de trabalho | O do conceito 1 |
| **Onde jogar** | Builders em PMEs e autônomos (adoção individual) | Times pequenos e startups (adoção do time) | Como o 1; times entram com o incremento |
| **Como vencer** | Curadoria pronta e fontes visíveis, sem trocar de ferramenta | Contexto, dados e trabalho num lugar só, com o agente dentro | Como o 1, e o que o agente produz não se perde |
| **Oceano** | Vermelho em "agente"; talvez azul em "design curado" | Vermelho, contra concorrentes grandes | Como o 1 |
| **Esforço do MVP** | Menor | Maior | Médio |
| **Custo de infraestrutura** | Baixo | Alto | Baixo a médio (guarda só artefatos) |
| **Dependência** | De terceiros (conectores e acesso aos dados) | Da adoção da ferramenta pelo time | De terceiros, como o 1 |
| **Vetor mais forte a favor** | Adoção individual e MCP | Fragmentação do conhecimento | Os do 1, e a memória dos artefatos |
| **Vetor mais forte contra** | Toda ferramenta vai ter o próprio agente | Ninguém troca de ferramenta de gestão | Ficar no meio |
| **Abre mão de** | Guardar os dados e o trabalho do time | MVP pequeno e custo baixo | Tarefas e roadmap no MVP |
| **Suposição a testar primeiro** | S-20: a curadoria diferencia | S-21: projeto e dados são a mesma jornada | S-20 e S-21 |

**Como ler o caminho intermediário:** é a onda 1 do conceito 1 com a gestão dos artefatos que o agente produz. A onda 2 do conceito 2 (tarefas e roadmap) vira incremento, puxado do Jira via MCP. Ele herda o crux do conceito 1, e o maior risco é ficar no meio ([conceito inicial](2026-12-15-initial-concept.md)).

**O que os mapas mostram (leitura da dupla, a validar):**
- Os dois caminhos dependem de suposições de risco alto **sem evidência**: S-19 e S-20 no conceito 1, e S-21 com evidência fraca no conceito 2. A pesquisa de janeiro precisa testar essas suposições antes de qualquer escolha definitiva.
- O conceito 1 encaixa melhor nos recursos da dupla. O conceito 2 encaixa melhor numa dor que a dupla viveu, mas ainda não mediu.
- Os campos mais fracos dos dois mapas são o tamanho do público ([OQ-019](../open-questions.md)) e o mercado: Perplexity e Lovable ainda não foram estudados.

## Depois da mentoria
Retorno da [1ª mentoria](../rituals/2026-12-15-mentoring.md):
- **Os mapas e o risco que pesa mais ficaram em aberto** ([OQ-022](../open-questions.md)). A dupla revisa os mapas antes da próxima conversa.
- **Caminho escolhido:** híbrido ([DDR-0008](../decisions/DDR-0008-hybrid-path-project-as-knowledge.md)). O próximo mapa é dele: a onda 1 do conceito 1 somada ao projeto como conhecimento. Tarefas e roadmap ficam para uma onda futura.
- **Mercado e atores:** o mentor não citou concorrente direto. O maior risco, para ele, são as **ferramentas internas de empresas grandes**. Isso entra como vetor contra e reforça começar por empresas pequenas e times pequenos ([OQ-021](../open-questions.md)).
- **Vetor a favor novo (hipótese):** a rastreabilidade de decisões, com quem decidiu e por quê, inclusive via Slack (S-22).
- **Canal:** app desktop ou web ([OQ-010](../open-questions.md)).

## Perguntas levadas à mentoria
1. Os cruxes estão bem formulados? O problema central é o mesmo nos dois caminhos?
2. Qual vetor contra pesa mais: toda ferramenta ter o próprio agente, ou ninguém trocar de ferramenta de gestão?
3. A ordem das ondas faz sentido? O que o Danilo tiraria da onda 1?

## Próximos passos
- Revisar os mapas com o retorno do Danilo e aprofundar só o caminho escolhido ([#36](https://github.com/camimonteiro/trama/issues/36)).
- Estimar o tamanho do público ([OQ-019](../open-questions.md)).
- Estudar Perplexity e Lovable como concorrentes e atualizar o bloco de mercado.
- Escolher de 3 a 5 suposições dos mapas para a pesquisa de conceito de janeiro.
