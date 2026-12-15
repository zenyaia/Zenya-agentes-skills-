# Relatório — 9 skills de vídeo/motion incorporadas (2026-12-15)

Método permanente: originais clonados somente para leitura em `~/workspace/agent-skills-import/src4/`, inventário de módulos/licença/scripts/deps, nenhum script/instalador/npx de terceiros executado, cada fonte reescrita como skill adaptada própria em `~/workspace/custom-skills/` com regras Zenya por cima (DeepPurpura #030316/MagnumPurple #C783FE/branco, slim/clean, sem preço/métrica inventada, custo zero local primeiro, gasto só com decisão do usuário, nunca publicar sem aprovação). Projeto do vídeo de restaurante em produção não foi tocado.

## Fontes e skills criadas

1. **heygen-com/hyperframes-launches** `d7ac350` — Apache 2.0 (só código/docs; mídia/marcas/fontes fora) — 0 SKILL.md, 20 projetos de launch film → `hyperframes_launch_compositions`: anatomia de projeto (storyboard beat a beat, uma composição por cena, timing por cues de VO, legenda como camada, contact sheet de QA, handoff de direitos). Fora: CLI HyperFrames, LFS/mídia/logos de terceiros.
2. **nateherkai/herk-edit-kit** `10511e5` — MIT (embutidos Apache-2.0/licenças próprias) — 30 SKILL.md = 15 únicas espelhadas → `herk_review_gated_editing`: pipeline em estágios com revisão (EDL + transcript re-temporizado, corte entre frases), beats visuais com checagem de cobertura, registry de cards, validações pré-render, correção vira regra. Fora: setup/npm, biblioteca de cards/mídia, ElevenLabs/Kie.ai pagos.
3. **Tejashmakwana/motionmaxxing** `8c8ec0f` — Apache 2.0 (GSAP GreenSock não open-source) — 1 SKILL.md + 14 referências → `measured_motion_direction`: direção medida anti-slop (ideia só da marca, beat compra crença, orçamento de ênfase, gramática de motion com números, gates honestos G0–G5). Fora: install.sh, providers de voz/imagem, runtime/vendor, precedentes.
4. **charlie947/motion-graphics-skills** `229022e` — MIT — 15 SKILL.md + 5 prompts → `branded_motion_graphics_pack`: gate brand-first, brief de um momento, formatos launch-grade, integridade de dados em chart/milestone, loop perfeito. Fora: zips, validador, HyperFrames/npx, lookalikes de marca.
5. **artemnovitckii/claude-animation-skills** `e225238` — MIT (fontes OFL) — 16 pastas de estilo → `code_animation_style_pack`: estilos de explainer 100% em código por spec declarativa, dois tiers de produção, kit de peças reutilizáveis, word timings. Fora: instalador, engines/templates/fontes, modelos de voz (~1 GB), trade dress dos estilos nomeados.
6. **kurbaitaev/ghost-editor** `3f0fd7d` — MIT (demo do autor não reutilizável) — 1 SKILL.md + skill de publicação, 20 receitas, ~90 scripts → `raw_take_reel_editor`: raw-take→reel (melhor take por frase, auditoria re-transcrevendo o rough cut), layout face-aware, receitas/presets, gates com evidência, disciplina de custo de agente. Fora: scripts, downloads, publicação Zernio, Gemini/ElevenLabs pagos, assets demo/memes/música.
7. **latent-spaces/brag** `0637943` — MIT (música CC BY, SFX CC0, não copiados) — 2 SKILL.md, 6 referências, ~112 MB de assets → `launch_brag_video`: inspecionar fonte real → ângulo → storyboard 15–25s → stills → poster como frame 0 → share copy; leis de legibilidade e área segura. Fora: Hyperframes/npx, Kokoro, música/SFX empacotados, exemplos.
8. **petergyang/video-explainer** `be2f729` — MIT — 1 SKILL.md + referência/avaliação, 3 modos visuais → `animated_explainer_video`: explainer ~1 min por roteiro único (2,5 palavras/s, 5–8 cenas), um exemplo atravessando tudo, visual-herói que se transforma, QA em duas passadas. Fora: setup.sh, downloads (~390 MB Chrome + ~980 MB voz), engines JS, Gemini pago.
9. **feicaiclub/video-spec-builder** `9e73275` — MIT, repo em chinês — 1 SKILL.md + 8 referências (question-bank, catálogo de 69 componentes) → `video_spec_briefing`: briefing socrático que fecha `video-spec.md` versionável antes de produzir, com freio anti-fricção para pedido já fechado. Fora: catálogo JSX/CSS, presets Hyperframes, interrogatório literal.

## Item 10 — pendente de confirmação
"Awesome Claude Video Skills" veio sem link. Provável: `zhuyansen/awesome-claude-video-skills` — lista curada de centenas de repositórios de vídeo para agentes (não é uma skill). Não incorporado; aguarda confirmação do usuário.

## Verificação e testes
- Busca interna de skills: as 9 novas aparecem em 1º lugar nas consultas dos seus temas.
- Teste local em `~/workspace/agent-skills-import/testes-9-skills-motion/`: loop perfeito sintético via ffmpeg (540x960, 30 fps, 2,0s, cores oficiais; primeiro/último frame conferidos em `loop-primeiro-ultimo.png`) e `video-spec-exemplo.md` no formato da skill de briefing.
- Nenhum instalador, npx, API paga, crédito ou download de modelo foi executado/consumido.

## O que ficou de fora (decisão do usuário)
CLI HyperFrames e qualquer npx, modelos locais de voz (Kokoro/Parakeet/Whisper), chaves/APIs pagas (ElevenLabs, Gemini, Kie.ai), publicação automática (Zernio), assets/mídia/templates de terceiros e instalação literal de qualquer pacote original.
