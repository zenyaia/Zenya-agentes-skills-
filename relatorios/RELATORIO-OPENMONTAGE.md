# Relatório — OpenMontage (2026-12-15)

Fonte: OpenMontageInc/OpenMontage, commit `f8caaff` (2026-12-14), licença **AGPL-3.0**. Clone raso/esparso só para leitura em `~/workspace/agent-skills-import/src11/openmontage/` (28 MB, mídia pesada fora do checkout). Nenhum script, instalador ou pipeline de terceiros executado; nenhum modelo baixado; nenhuma API paga usada. Como a licença é AGPL, nenhum código foi copiado — entrou só o método, reescrito em palavras próprias.

## Inventário
- 13 pipelines declarativos (`pipeline_defs/`): animated-explainer, animation, avatar-spokesperson, character-animation, cinematic, clip-factory, documentary-montage, framework-smoke, hybrid, localization-dub, podcast-repurpose, screen-demo, talking-head.
- 158 arquivos de skill em `skills/` (core, creative, meta, pipelines), incluindo checkpoint-protocol, reviewer, creative-intake e voice-performance-director.
- Etapas típicas: research → proposal → script → scene_plan → assets → edit → compose → publish, com checkpoint por etapa, gate de aprovação humana e orçamento por pipeline.
- Dependências: Python (pydantic, Pillow, FastAPI), provedores pagos (Google/OpenAI/ElevenLabs/fal/Kling) e extras GPU (torch) em `requirements-gpu.txt`.

## Skill criada
`prompt_to_video_orchestration` em `~/workspace/custom-skills/` — produtor executivo prompt→vídeo completo roteando cada etapa para as skills locais existentes (Hypit, viral_hooks, video_spec_briefing, faster-whisper, Remotion, cinematic_code_motion, paper_collage_explainer, browser_motion_opener_promo, commercial_launch_film), com checkpoints registrados, gate de copy antes da produção em campanha, gate de publicação e custo zero local. Regras Zenya por cima: #030316/#C783FE/branco, slim/clean padrão, sistema real sem preço/resultado inventado, CTA COMERCIAL. Total local: **69 skills**.

## Verificação e teste
- Busca interna: skill indexada e retornando nas consultas de orquestração/produção do zero (2ª e 3ª posições, atrás de skills de composição/briefing mais específicas).
- Miniatura do fluxo em `~/workspace/agent-skills-import/testes-openmontage/`: checkpoint.json com 6 etapas (brief → proposta com gate → roteiro → cenas → render → QA aguardando humano) e vídeo sintético `mini.mp4` renderizado com ffmpeg próprio nas cores oficiais — 540x960, 30fps, 3,000s, H.264 conferidos por ffprobe.

## Ficou de fora
- Instalar/rodar o sistema OpenMontage, seus scripts, servidor de storyboard e pipelines originais.
- Provedores pagos de vídeo/voz/imagem (Sora, Veo, Kling, fal, ElevenLabs por crédito) e dependências GPU/modelos pesados — só com decisão expressa dele sobre serviço e orçamento.
- Publicação automática: publicar continua só com o "pode publicar" dele.
- Assets, mascote, estilos e templates do original: nada copiado.

Pronto para subir ao GitHub dele junto com as levas em andamento (subida fica com o agente principal).
