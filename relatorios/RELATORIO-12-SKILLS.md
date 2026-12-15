# Relatório — 12 Agent Skills incorporadas

Data: 14/12/2026 · Pedido do usuário nesta conversa

## Como foi feito

- Os 7 repositórios GitHub foram baixados para leitura em `workspace/agent-skills-import/src/` e a página do Anatomy foi lida na web.
- Foram inventariados **121 módulos SKILL.md** no total. Os arquivos originais **não foram copiados nem executados**: cada habilidade foi reescrita como skill adaptada em `~/workspace/custom-skills/`, no formato que a Muse reconhece automaticamente, com as regras já salvas da Zenya IA por cima das táticas genéricas.
- Motivo de não instalar os originais: os pacotes trazem scripts, instaladores e ferramentas executáveis de terceiros. Rodar isso sem revisão de segurança colocaria suas contas e arquivos em risco. A adaptação entrega o método sem esse risco. Se você quiser a instalação literal de algum pacote, eu explico o risco e só faço com seu "pode" explícito para aquele pacote.

## O que entrou

| # | Fonte pedida | Skill criada | Módulos mapeados | Licença da fonte | Estado |
|---|---|---|---|---|---|
| 1 | remotion-dev/skills | `remotion_video_production` | 14 (create, markup, captions, render, studio, maps, elements, multimedia, interactivity, docs, license, upgrade, saas, best-practices) | Sem LICENSE na raiz; Remotion tem termos próprios | Método ativo; projeto novo instala pacotes por projeto |
| 2 | greensock/gsap-skills | `gsap_web_animation` | 8 (core, timeline, ScrollTrigger, plugins, utils, React, frameworks, performance) | MIT; GSAP e plugins gratuitos, inclusive comercial | Ativo para site e web app |
| 3 | LottieFiles/motion-design-skill | `motion_design_lottie` | 1 + referências de timing, easing e coreografia | MIT | Ativo como direção de movimento |
| 4 | EL4CTEO/blender-skills | `blender_3d_workflows` | 32 especialistas | MIT | Método ativo; execução bloqueada sem Blender |
| 5 | skills.wheresryan.sh/anatomy | `anatomy_isometric_explainer` | 1 | MIT segundo a página | Método ativo; kit original não importado |
| 6 | anthropics algorithmic-art | `algorithmic_art_p5` | 1 | Apache 2.0 na pasta da skill | Ativo |
| 7 | anthropics canvas-design | `canvas_poster_design` | 1 | Apache 2.0 na pasta da skill | Ativo |
| 8 | anthropics frontend-design | `frontend_visual_design` | 1 | Apache 2.0 | Ativo |
| 9 | nextlevelbuilder/ui-ux-pro-max-skill | `ui_ux_design_system` | Principal + 6 áreas (design system, ui styling, brand, banner, slides, design) | MIT | Regras ativas; base de dados pesquisável não importada |
| 10 | anthropics pptx | `pptx_deck_production` | 1 | Apache 2.0 | Método ativo; produção pela rota de documentos |
| 11 | anthropics webapp-testing | `webapp_testing_playwright` | 1 | Apache 2.0 na pasta da skill | Método ativo; Playwright Python não instalado |
| 12 | coreyhaines31/marketingskills | `marketing_growth_playbook` | 53 módulos roteados por função | MIT | Ativo; integrações parceiras não conectadas |

Commits lidos: Remotion `5aa7ec5` (14/12/2026), GSAP `aed9cfd` (21/04/2026), Lottie `d77a9fc` (19/11/2026), Blender `ab56338` (12/12/2026), Anthropic `c82f95b` (04/12/2026), UI/UX Pro Max `8b1c526`, Marketing `913b902` (14/12/2026).

## Limitações reais neste ambiente

- **Blender não está instalado** aqui. A skill já serve para planejar, briefar e conferir 3D com evidência, mas renderizar exige instalar o Blender nesta máquina ou rodar no seu PC. O pacote mira Blender 5.2 LTS e 5.3.
- **Remotion** precisa instalar os pacotes em cada projeto de vídeo (Node 24 e ffmpeg já existem aqui). Antes de uso comercial em escala, vale confirmar os termos de licença atuais do Remotion.
- **Lottie**: sem conexão com o LottieFiles Creator, exportar .lottie/.json exige escolher uma biblioteca ou ferramenta na hora do trabalho.
- **Anatomy**: o método entrou, mas o kit de geometria e os exemplos originais não. Figura boa nesse estilo é lenta por desenho: dezenas de peças e revisão em zoom.
- **UI/UX Pro Max**: entraram as regras e prioridades. A base pesquisável (estilos, paletas, fontes) e o script de busca não foram importados nem executados, então recomendação específica de estilo/paleta eu verifico antes de afirmar.
- **PPTX**: `python-pptx` não está instalado aqui; deck sai pela rota de documentos já existente, com o método de estrutura e QA da skill.
- **Webapp testing**: Playwright Python não está instalado; teste ao vivo usa o navegador da Muse, e teste scriptado repetível pede instalação aprovada.
- **Marketing**: as integrações parceiras do repositório não foram conectadas e nenhum dado de conta é lido sem conector e sua aprovação. Suas regras salvas (sem preço inventado, sem promessa genérica, teto de prospecção, opt-outs) vencem qualquer tática genérica.

## Como usar (você não precisa decorar nome de skill)

Peça pelo resultado que eu escolho e combino as skills sozinha. Exemplos que já funcionam:

- "Deixa o site dinâmico no Chrome e no celular, sem quebrar o layout" → frontend design + UI/UX + GSAP + motion design + teste em navegador.
- "Faz um Reels de 15s do sistema, com legenda e CTA COMERCIAL" → marketing + motion design + Remotion + suas regras de vídeo e identidade.
- "Monta a apresentação comercial da Zenya em PPTX" → marketing + canvas design + PPTX, sem preços e só com função real.
- "Explica visualmente como o funil de áudios funciona, interativo" → Anatomy + GSAP.
- "Cria um fundo generativo roxo para os posts, com variações" → arte algorítmica dentro da paleta oficial, com seed aprovada e congelada.
- "Audita a página de contratação e me diz o que mudar primeiro para converter" → marketing (CRO) + UI/UX + teste em navegador.
- "Quero um mockup 3D do painel para o próximo carrossel" → Blender (planejamento e QA prontos; render depende de instalar o Blender ou usar seu PC).

## Combinações padrão que passam a valer

- Site e landing: frontend design decide a identidade, UI/UX guarda acessibilidade e tokens, GSAP executa o movimento, motion design define timing, teste em navegador prova no Chrome e no mobile.
- Vídeo e Reels: marketing define hook, roteiro e CTA; motion design define ritmo; Remotion monta a versão repetível; suas regras de pronúncia, som e letras inteiras continuam valendo.
- Arte estática: canvas design para pôster e capa; carrossel da Zenya continua na skill de carrossel com o padrão slim e clean aprovado.
- Apresentação: marketing estrutura o argumento, canvas design dá a cara, PPTX garante arquivo editável e QA visual slide a slide.
- Explicador técnico: Anatomy quando a ideia precisa virar máquina que se move; arte algorítmica quando o pedido é fundo, textura ou peça generativa.
