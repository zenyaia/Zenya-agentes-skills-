# Relatório — 5 novas Agent Skills incorporadas

Data: 14/12/2026 · Segunda leva, no mesmo padrão seguro das 12 anteriores

## Como foi feito

- Os 5 repositórios foram baixados apenas para leitura em `workspace/agent-skills-import/src2/`.
- Foram inventariados **35 módulos SKILL.md** (mais 10 comandos do visual-explainer). Nenhum script, instalador, hook ou build dos originais foi executado, e nenhum arquivo deles foi copiado.
- Cada habilidade foi reescrita como skill adaptada em `~/workspace/custom-skills/`, com as preferências já salvas do usuário por cima: português, direto e prático, padrão slim e clean e regras da Zenya IA.
- A checagem de segurança do ambiente sinalizou os downloads como conteúdo não confiável com risco de execução. A resposta foi a mesma da primeira leva: só leitura de texto e adaptação própria. Instalação literal de qualquer pacote só com "pode" explícito do usuário após aviso de risco.

## O que entrou

| Fonte pedida | Skill criada | Módulos mapeados | Licença | Commit lido | Estado |
|---|---|---|---|---|---|
| JuliusBrussee/caveman | `caveman_concise_style` | 22 skills | Apache 2.0 | `c5fea1e` | Método de comunicação ativo; runtime, proxy e hooks não importados |
| ayghri/i-have-adhd | `focus_friendly_answers` | 1 skill canônica | MIT | `658a9d0` | Estrutura de resposta ativa, sem presumir diagnóstico |
| nicobailon/visual-explainer | `visual_html_explainer` | 1 skill + 10 comandos | MIT | `916b212` | Método ativo; kit, MCP e exportadores não importados |
| tt-a1i/archify | `architecture_diagrams` | 2 skills, 10 tipos de diagrama | Apache 2.0 | `3383334` | Método ativo; renderizador e validadores originais não importados |
| Lum1104/Understand-Anything | `codebase_knowledge_graph` | 9 skills | MIT | `0d4ee57` | Método ativo; plugin e dashboard originais não importados |

## Salvaguardas nas skills de comunicação

- **Caveman adaptado**: brevidade forte só quando o usuário pede resposta curta ou direta. Nada de gramática quebrada, personagem, grosseria ou resposta críptica. Português continua português, com gramática intacta. Segurança, dinheiro, consentimento e ação irreversível voltam para frases completas. Texto que sai do chat (post, documento, mensagem para terceiro) continua polido.
- **i-have-adhd adaptado**: virou estrutura escaneável e acionável (resultado primeiro, passos numerados, estado visível, um próximo passo concreto). Nenhum diagnóstico é presumido ou mencionado. Estimativa de tempo só com base real, nunca chute. Lista longa é agrupada na apresentação sem perder completude na análise.

## Limitações reais

- **Caveman**: o ganho de tokens do pacote original vem também do runtime que comprime o que o agente lê (proxy, MCP, hooks, Node 22+). Isso não foi instalado. O que entrou é a disciplina de escrita e os métodos de trabalho (investigar antes, patch cirúrgico, refatoração segura, verificar e parar).
- **Visual explainer**: sem o kit original, as páginas são construídas com HTML e SVG locais e conferidas visualmente. Exportar vídeo ou PPTX pede ferramenta extra escolhida na hora.
- **Archify**: sem o renderizador original, não há os recibos de validação automática dele. Os diagramas são dados estruturados renderizados localmente, com conferência visual e de rotas.
- **Understand Anything**: sem o plugin (que exige Node, pnpm e build), o mapa sai como dados mais página ou relatório legível. Primeira análise completa de codebase grande é cara em tempo e tokens; o método manda escopar e atualizar de forma incremental.
- **Comunicação**: brevidade e estrutura nunca cortam fato, negação, caveat ou decisão do usuário.

## Como usar (pedindo pelo resultado)

- "Responde curto, só o essencial" → caveman adaptado, resultado primeiro e fato inteiro.
- "Me passa o passo a passo do que falta" → estrutura acionável, estado visível e um próximo passo.
- "Explica o fluxo da Bruna numa página visual" → visual explainer, figura primeiro e texto como legenda.
- "Desenha a arquitetura do painel com as integrações" → Archify, diagrama validado com evidência da fonte.
- "Mapeia esse repositório e me diz por onde começar" → grafo de conhecimento com tour guiado e impacto de diff.

## Combinações com as skills anteriores

- Página visual da Zenya: visual explainer decide a figura, frontend design e UI/UX guardam identidade e acessibilidade, GSAP anima só o que explica.
- Diagrama técnico: Archify escolhe o tipo e a evidência, Anatomy entra quando a ideia precisa virar máquina que se move.
- Codebase novo: grafo de conhecimento mapeia, Archify desenha a arquitetura e o diagnóstico, marketing traduz para linguagem comercial quando for material de venda.
- Resposta de trabalho: estrutura acionável por padrão, brevidade forte só sob pedido, e as regras da Zenya sempre por cima.
