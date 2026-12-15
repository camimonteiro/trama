# Conceito inicial: dois caminhos para o Trama

- **Card:** [#16](https://github.com/camimonteiro/trama/issues/16) · Discovery, Concept design
- **Pessoas:** Camille Monteiro e Lucas Sampaio. Consolidação da Camille com apoio de agente de AI, a partir das weeklies de [07/12](../rituals/2026-12-07-weekly.md) e [14/12](../rituals/2026-12-14-weekly.md).
- **Status:** **levado à 1ª mentoria** (15/12, [#21](https://github.com/camimonteiro/trama/issues/21)). **Decisão:** caminho híbrido, com o agente e o projeto como conhecimento, sem tarefas no MVP ([DDR-0008](../decisions/DDR-0008-hybrid-path-project-as-knowledge.md), [ata](../rituals/2026-12-15-mentoring.md)). O refinamento segue na [#36](https://github.com/camimonteiro/trama/issues/36). Este documento fica como registro das opções consideradas.
- **Base:**
  - [brief](../vision/brief.md);
  - [mapa de suposições](2026-11-17-assumption-map.md);
  - [desk research](2026-11-17-desk-research-data-informed-design.md);
  - [benchmark](2026-12-14-competitive-benchmark.md);
  - [DDR-0005](../decisions/DDR-0005-mvp-scope-prototype-copilot.md) (escopo do MVP);
  - [DDR-0006](../decisions/DDR-0006-ai-copilot-designer-decides.md) (AI copiloto);
  - [DDR-0007](../decisions/DDR-0007-primary-audience-builders.md) (público).

> Tudo aqui é **proposta e hipótese**, salvo onde indicado como decisão. Nada foi testado com pessoas usuárias ainda.

## O que já está decidido nos dois caminhos
- **A AI é copiloto** ([DDR-0006](../decisions/DDR-0006-ai-copilot-designer-decides.md)):
  - embasa, sugere e questiona, e quem decide é a pessoa;
  - funciona com ou sem contexto e diz o que falta para ajudar melhor.
- **O diferencial é o agente especialista em design.**
  - Ele "já nasce formado em design": traz uma curadoria de embasamento (a "design bible", com heurísticas, diretrizes e pesquisas).
  - A pessoa não precisa explicar a ótica de design a cada conversa. O contexto que ela traz é o do projeto.
  - Como construir essa curadoria estava na [OQ-017](../open-questions.md), decidida no [ADR-0018](../decisions/ADR-0018-design-bible-context-and-skills.md) (contexto e skills); o que falta está na [OQ-020](../open-questions.md).
- **Público primário: builders** ([DDR-0007](../decisions/DDR-0007-primary-audience-builders.md)).
- **MVP de protótipos** ([DDR-0005](../decisions/DDR-0005-mvp-scope-prototype-copilot.md)):
  - protótipos com histórico de versões, sem código de produção nem handoff;
  - o produto tem dois lados: o **motor** (a inteligência curada) e a **interface**. O primeiro canal (web, plugin ou IDE) segue em aberto na [OQ-010](../open-questions.md), com a web como hipótese.
- **Integrar antes de substituir:** Jira, GitHub, Drive e analytics continuam onde estão (implicação 7 do benchmark).

**O ponto que estava em aberto:** quanto de contexto e de gestão de projeto o produto guarda e oferece no MVP ([OQ-016](../open-questions.md)). Decidido na mentoria: caminho híbrido, com o projeto como conhecimento e sem tarefas ([DDR-0008](../decisions/DDR-0008-hybrid-path-project-as-knowledge.md)).

## Os caminhos

| | **Conceito 1: agente integrado** | **Conceito 2: plataforma de projeto** | **Caminho intermediário** |
|---|---|---|---|
| **Ideia** | "Mais um designer na sala". O produto é o agente: ele se conecta às fontes do time (repositório, Drive, Jira, Mixpanel) via MCP e conectores, lê e cruza tudo, e entrega insights, análises, documentos e protótipos | Um espaço de projeto onde o agente trabalha melhor ("brilha", como os agentes de código no Cursor). Cada projeto guarda um contexto leve próprio, como personas, hipóteses e dados, e tem roadmap e tarefas ligados aos artefatos | O agente do conceito 1 com uma camada mínima de projeto: contexto do projeto e **gestão dos artefatos** gerados (protótipos, análises, versões). Tarefas e roadmap entram depois, puxados do Jira, Trello ou Asana via MCP, sem digitar duas vezes |
| **Quem defendeu** | Camille | Lucas | Camille, na weekly de 14/12, como proposta para o MVP |
| **Proposta de valor** | Embasamento de design pronto para usar, sobre os dados que o time já tem, sem trocar de ferramenta | Um lugar só onde contexto, dados, decisões e trabalho do projeto ficam conectados, e a pessoa começa pelo produto | O valor do agente desde o primeiro uso, com um lugar mínimo para o trabalho dele não se perder |
| **Público primário** | Builders | Builders | Builders |
| **Públicos secundários (hipótese)** | Quem recebe os artefatos (stakeholders que leem análises e protótipos) | Gestores e áreas que consultam o conhecimento e o roadmap do projeto (S-15) | Os do conceito 1; os do conceito 2 entram com o incremento |
| **Jobs to be done (hipótese)** | Quando vou decidir uma interface, quero saber o que as boas práticas e os dados do meu produto dizem, para decidir e defender com segurança (H-01, H-02) | Quando começo ou acompanho um projeto, quero ver o contexto, os dados e o que foi decidido num lugar só, para não perder o raciocínio e mostrar de onde veio cada decisão (S-15, S-21) | Os do conceito 1, mais: quero encontrar e versionar o que o agente produziu em cada projeto |
| **Jornada principal (rascunho)** | Conecta as fontes, pede uma análise ou protótipo, recebe sugestão com origem e lacunas, decide, exporta (PDF, HTML). Código e handoff ficam fora do MVP ([DDR-0005](../decisions/DDR-0005-mvp-scope-prototype-copilot.md)) | Cria o projeto, sobe ou conecta o contexto, cria tarefas, o agente embasa e gera artefatos ligados às tarefas, e o time acompanha no roadmap | Conecta as fontes, abre um projeto, conversa com o agente, os artefatos ficam versionados no projeto e mais tarde o roadmap sincroniza do Jira |
| **Monetização (hipótese)** | Assinatura do agente, por assento (seat), com conjuntos de funcionalidades por perfil. Empresas não trocam o Jira, mas assinariam um agente (S-19) | Assinatura por espaço de trabalho ou assento, com limite de armazenamento por projeto (como os projetos do Claude) | A do conceito 1, com planos maiores quando a gestão entrar |
| **Custo e esforço para o MVP** | Menor: sem hospedar arquivos. O desafio é o agente e as integrações | Maior: agente + interface de gestão + armazenamento em nuvem, que a dupla não tem como manter | Médio: só guarda referências e artefatos |
| **Principal risco** | O valor sempre depende de outras ferramentas, e a pessoa nunca "começa por nós". Concorre com os agentes que toda ferramenta de dados vai ganhar | Ser "só mais uma ferramenta de gestão", competindo com Jira, Asana e Linear, onde ninguém troca de ferramenta. Escopo grande para dois designers | Ficar no meio: pouco para quem quer gestão e mais do que precisa quem só quer o agente |
| **Suposições críticas** | S-12 e S-20 (curadoria basta e diferencia), S-19, S-11 (integrar dados com privacidade) | S-15, S-17, S-21 (dor de conhecimento e projeto), S-13 (cabe no prazo) | S-19, S-20, S-21 |

## Trade-offs que pedimos ao mentor para ajudar a pesar
1. **Gestão de projetos no MVP:**
   - o produto "morre na praia" sem a visão de projeto?
   - ou essa visão é um incremento que fortalece o agente, mas não o vende?
2. **Hospedar contexto ou só conectar:**
   - a pessoa consegue usar o produto sem conectar nada (subir um PDF ou um MD)?
   - quanto isso custa?
3. **Ordem de lançamento:**
   - o que aparece primeiro, o agente ou a plataforma?
   - a pesquisa de conceito ("prototipar o sonho" e ver o que gera valor) deve decidir isso?

## Identidade
- **Nome:** "Trama" continua temporário ([DDR-0001](../decisions/DDR-0001-temporary-name.md), [OQ-003](../open-questions.md)).
- **Protótipo da pesquisa de janeiro:** **sem identidade** e sem design system próprio, com agente simulado (weekly de 14/12).
- **Identidade definitiva:** fica para depois da pesquisa ([OQ-008](../open-questions.md)).

## Perguntas levadas à 1ª mentoria
As respostas estão na [ata](../rituals/2026-12-15-mentoring.md).

1. Qual caminho seguir, e quanto de gestão de projetos cabe no MVP ([OQ-016](../open-questions.md))?
2. A "design bible": fine-tuning ou contexto e RAG sobre um modelo de mercado? Como medir se ela é boa ([OQ-017](../open-questions.md))?
3. Primeiro canal: web, plugin do Figma ou IDE ([OQ-010](../open-questions.md))?
4. Ferramentas como Perplexity e Lovable têm direcionamento de design? Que outras referências devemos olhar (Cursor, AI do Figma)?
5. O público builders é amplo demais para a pesquisa de janeiro?

## Próximos passos
- Estratégia inicial de cada caminho, pelo Mapa da Estratégia da aula: [#19](https://github.com/camimonteiro/trama/issues/19). Rascunho em [2026-12-15-initial-strategy-draft.md](2026-12-15-initial-strategy-draft.md), com o mapa de cada conceito e o comparativo.
- Refinar o caminho escolhido depois da mentoria: [#36](https://github.com/camimonteiro/trama/issues/36).
- Protótipo navegável para a pesquisa de conceito: [#37](https://github.com/camimonteiro/trama/issues/37), em janeiro.
