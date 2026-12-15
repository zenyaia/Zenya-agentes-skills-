# Relatório — Awesome Claude Video Skills incorporada (2026-12-15)

Método permanente: repositório confirmado por busca, original baixado somente para leitura em `~/workspace/agent-skills-import/src5/awesome-claude-video-skills/` (clone raso e esparso: README, README.zh-CN, LICENSE, `data/skills.json` e template de issue; previews e assets não baixados), nenhum script/instalador/npx de terceiros executado, nenhum dos repositórios listados baixado em massa, nada publicado, nada gasto, vídeos em andamento não tocados.

## Fonte

- **zhuyansen/awesome-claude-video-skills**, commit `7cd96bc332cf78b18fb1153803b81b6765ca61f1` (2026-12-15, "Daily update").
- Licença: a lista em si (seleção, agrupamento e texto próprio) é **CC0 1.0**; nomes e descrições pertencem aos autores e cada projeto listado tem licença própria, a conferir antes de qualquer reuso.
- Não é uma skill: é lista curada gerada a partir do AgentSkillsHub, atualizada diariamente, com nota de segurança declarada por item a partir da leitura do README de cada repo — pista de triagem, não auditoria.

## Inventário (683 repos)

| Categoria | Itens |
|---|---:|
| Promo & demos | 129 |
| Frameworks & toolkits | 128 |
| Explainers | 119 |
| Shorts & social | 96 |
| Editing | 76 |
| Motion graphics | 46 |
| Stories & animation | 45 |
| Music videos | 23 |
| Avatars | 11 |
| Scripts & learning | 10 |
| **Total** | **683** |

- Segurança declarada: 659 safe, 23 caution, 1 unknown.
- Licenças dos listados (declaradas no índice): MIT 469, NOASSERTION 96, sem licença indicada 60, Apache-2.0 41, AGPL-3.0 12, demais 5. Ou seja: 156 itens sem licença clara para reuso de código/texto.
- Linguagens predominantes: Python 259, JavaScript 174, TypeScript 142, HTML 57.
- O README traz ainda um teste próprio com 16 skills no mesmo brief de 15s: todas passaram nos 4 critérios, inclusive a linha de base sem skill nenhuma — diferença foi tempo, som e visual próprio ou genérico. Essa lição virou método na skill de triagem.

## O que já tínhamos (duplicatas barradas)

Cruzamento com as 42 skills em `~/workspace/custom-skills/` antes da incorporação. Fontes já incorporadas que aparecem na lista: remotion-dev/skills, hypit-ai/hypit, heygen-com/hyperframes, charlie947/motion-graphics-skills, Tejashmakwana/motionmaxxing, artemnovitckii/claude-animation-skills, kurbaitaev/ghost-editor, louisedesadeleer/cut-video e AgriciDaniel/claude-shorts. As categorias inteiras de frameworks, explainers, shorts, motion e edição já estavam cobertas por remotion_video_production, hypit_video_direction, animated_explainer_video, code_animation_style_pack, branded_motion_graphics_pack, measured_motion_direction, vertical_video_editing, reel_talking_head_edit, aggressive_video_cutting, raw_take_reel_editor, herk_review_gated_editing, shorts_extraction, short_clip_reframing, viral_hooks, color_grading, launch_brag_video, hyperframes_launch_compositions, video_spec_briefing e youtube_*. Centenas de itens da lista são variações disso e não entraram.

## O que entrou de novo (4 skills adaptadas próprias)

1. **`video_toolkit_triage`** — a lacuna central da lista: triagem de catálogo/ferramenta nova com cruzamento de duplicata, licença, superfície de instalação (instalador/npx/modelo/chave/crédito), custo e prova no mesmo brief incluindo linha de base sem ferramenta; adoção só como método reescrito, com relatório do que ficou fora e por quê.
2. **`product_demo_walkthrough`** (de Promo & demos) — demo fiel da tela real: roteiro de passos executáveis, conta fictícia e dado borrado antes de gravar, cursor calmo, destaque de região sem punch-zoom, consequência da ação nunca cortada, retake por passo e variantes 16:9/9:16.
3. **`character_story_continuity`** (de Stories & animation + Avatars) — personagem idêntico entre cenas: ficha travada, folha de referência, registro de continuidade (expressão/roupa/prop/olhar), arco de emoção e contact sheet de deriva; pessoa real só com autorização de imagem e voz.
4. **`caption_localization_delivery`** (de Editing) — legenda como arquivo e acessibilidade: SRT/VTT ancorados nas pausas reais, quebra por sentido, velocidade de leitura, localização PT-BR/PT-PT/ES com glossário consistente, safe zones, contraste e pacote de entrega por plataforma.

Todas com as regras Zenya por cima: DeepPurpura #030316, MagnumPurple #C783FE e branco, slim/clean, sistema real, sem preço/métrica/resultado inventado, custo zero local primeiro, gasto só com decisão do usuário, nunca publicar sem aprovação.

## Verificação e testes

- Busca interna de skills: as 4 novas aparecem em 1º lugar nas consultas dos seus temas.
- Testes locais com ferramentas próprias em `~/workspace/agent-skills-import/testes-awesome-video-skills/`:
  - `triagem-exemplo.md` gerado do inventário (683 itens, categorias e notas).
  - `demo-passos-exemplo.md` e `personagem-continuidade-exemplo.md` nos formatos das skills novas.
  - Legendas `legenda-pt-br.srt`, `legenda-pt-br.vtt` e `legenda-pt-pt.srt` validadas: tempos crescentes sem sobreposição e leitura de 16,0–20,0 caracteres/s (`legenda-checagem.txt`).
  - Vídeo sintético `demo-legenda-sintetico.mp4` (540x960, 30 fps, 7,0s, H.264) com legenda queimada nas cores oficiais via ffmpeg próprio; contact sheet conferida visualmente, legenda legível.
- Total de skills locais após a incorporação: 46.

## O que ficou de fora e por quê

- **Centenas de duplicatas** de Remotion/HyperFrames/motion/shorts/edição: método já coberto pelas 42 anteriores.
- **Avatars pagos e lip-sync como serviço** (HeyGen e afins): crédito/assinatura e decisão de gasto do usuário; o método de personagem entrou sem o serviço.
- **Music videos e lyric videos** (23): fora do escopo comercial da Zenya; karaokê já existe nas skills de Reels.
- **Manim/matemática, whiteboard, 3D pesado e frameworks novos**: sem uso na operação atual ou duplicando explainer/motion existentes; Blender já tem skill própria.
- **Instaladores, npx, CLIs, modelos locais, chaves de API, publicação automática e assets de terceiros**: nenhum executado, baixado ou copiado; instalação literal de qualquer item da lista só com "pode" explícito do usuário após aviso de risco.
- **Itens caution/unknown e sem licença clara**: não adotados; nota de segurança da lista não foi tratada como garantia.
