# Relatório — bang-motion, Vox explainer, huashu-motion, claude-drawing (2026-12-15)

Método permanente: clones rasos só para leitura em `src10/`, nenhum script/instalador/npx de terceiro executado, nenhum modelo baixado, nenhuma API paga usada, skills reescritas em palavras próprias com regras Zenya por cima. Export/GitHub não tocados (subida com o agente principal, junto da outra leva).

## Fontes inventariadas
- bangtutorial/bang-motion `c1aa65e`, MIT, SKILL.md 551 linhas + references (explainer, techniques, anti-ppt) e scripts (não executados).
- Alisa0808/vox-director `6a85a7c`, MIT, SKILL.md 331 linhas; pipeline ponta a ponta sobre Atlas Cloud (pago).
- CK42BB/vox-explainer-skill `7003225`, MIT, SKILL.md 156 linhas + style guide; etapas pagas xAI TTS/Seedream/Gemini/MiniMax, montagem ffmpeg local.
- alchaincyf/huashu-motion `eae3d7f`, MIT, skill em skills/huashu-motion/SKILL.md (158 linhas), CLI/studio/templates próprios (não executados/copiados).
- alchaincyf/huashu-art-motion `ca7faa6`, MIT, SKILL.md na raiz, 35 estilos de arte animada — registrado como complementar; não virou skill separada para não duplicar procedural_illustration_styles/code_animation_style_pack, mas o repertório de estilos pode ser consultado no original em src10/.
- cloveric/claude-drawing-skill `6af36dc`, MIT, SKILL.md + lib/examples (clone esparso sem mídia; nada executado), 83 estilos procedurais.

## Skills criadas (todas em 1º na busca interna)
1. `browser_motion_opener_promo` — motion que toca como vídeo, não slide: aberturas, promos, vinhetas, demos e explainers determinísticos.
2. `paper_collage_explainer` — colagem de papel estilo Vox 100% local: arco editorial, gramática visual de recorte, narração BR, karaokê por palavra, montagem ffmpeg.
3. `commercial_launch_film` — filme de lançamento comercial: contrato antes de produzir, música sintetizada por código na grade de beats, revisão apontando no quadro.
4. `procedural_illustration_styles` — ilustração procedural multi-estilo para capas/fundos, seed reproduzível, paleta ancorada na marca.

Total local após esta leva: 69 skills (64 antes desta leva, já com os 3 AE alternatives; +4 desta leva e +1 de trabalho paralelo).

## Testes locais
Em `testes-bang-vox-huashu-drawing/`: frames sintéticos próprios (opener cinético, colagem de papel, ilustração procedural com seed) renderizados em MP4 540x960/30fps via ffmpeg. Sem material de terceiro.

## Ficou de fora
Serviços pagos de nuvem/MCP (Atlas Cloud, xAI, Seedream, Gemini, MiniMax, Higgsfield), CLIs/studios/templates/scripts originais, assets e músicas de terceiros, modelos pesados. Estilo colagem/artístico é exceção pedida; padrão segue slim/clean.
