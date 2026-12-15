# Relatório — 3 alternativas ao After Effects (2026-12-15)

Método permanente: clones rasos/esparsos só para leitura em `~/workspace/agent-skills-import/src9/` (mídia pesada excluída do checkout); nenhum script, instalador, npx ou modelo de terceiro executado/baixado; cada fonte reescrita como skill adaptada própria com as regras da Zenya por cima (#030316/#C783FE/branco, slim/clean, sistema real, sem preço/resultado inventado, referência sem copiar marca/fala/música). Nenhum dos 3 era isca: todos têm conteúdo real e licença MIT.

## Skills novas (61 → 64, todas em 1º na busca interna)

1. `motion_breakdown_presentation` — blixvip/NullMotion `d38ba81`, MIT, sem dependências de runtime (Node 22+). Filme final em sincronia frame a frame com rascunhos por seção, playhead seguindo o filme, exportação do breakdown em um MP4. Uso Zenya: bastidor rascunho→final para apresentação a cliente/prospect. Regra adicionada: sem rascunho real guardado, não encenar bastidor.
2. `cinematic_code_motion` — Rudywizz/rudywizz-motion `05028e6`, MIT, 44 skills de estilo inventariadas, CLI depende de Playwright. Repertório cinematográfico por código: título 3D, mapa com rota, personagem/mascote, transições shader, câmera real, motion blur, música por código. Uso Zenya: um estilo por peça para variar layout sem poluir.
3. `reference_motion_profile` — Alan-Lucena/Frameloop `8da6e39`, MIT, Python 3.10+ com servidor MCP. Frames densos + detecção de cena → perfil de motion medido (cenas, timing, easing) → reconstrução em Remotion → comparação prévia × referência e autocorreção. Reforça Hypit/MotionClone sem duplicar.

## Testes locais (`~/workspace/agent-skills-import/testes-3-ae-alternatives/`)

Só ffmpeg próprio e material sintético, custo zero:
- Breakdown sintético: final 540x480 + rascunho 540x240 empilhados com playhead MagnumPurple sincronizado → `breakdown.mp4` 540x720, 30fps, 3,000s conferidos no ffprobe; contact sheet 3x1 gerado.
- Título/mapa: cena 540x960, 30fps, 3,000s com título flutuante nas cores oficiais e marcador de rota animado (`titulo-mapa.mp4`).
- Perfil de motion: detecção de cena no clipe sintético retornou 0 cortes (correto, cena contínua) e perfil medido registrado em `perfil-motion-exemplo.md`.

## Ficou de fora, aguardando decisão do usuário

- Rodar servidor/CLI/MCP originais e seus instaladores (NullMotion server, CLI rudywizz com Playwright, MCP do Frameloop).
- Assets, templates e mídia dos repositórios originais — nada copiado; repertório implementado com Remotion/ffmpeg/three.js locais.
- Itens isca da lista do tópico (downloads "After Effects grátis" e keygen) não foram tocados.
