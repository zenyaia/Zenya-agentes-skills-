# Relatório — Capite incorporado (2026-12-15)

Fonte: muneebkhan08/Capite, commit ae3393e, licença MIT (arquivo LICENSE conferido). Clone raso só para leitura em `~/workspace/agent-skills-import/src13/capite/`. Nenhum app/servidor/script executado, nenhum código ou asset copiado, custo zero, nada publicado.

## Inventário do original
- Estúdio local de legendas: faster-whisper (tempos por palavra) + pysubs2/ASS + FFmpeg libass (CRF 18), editor de transcrição palavra a palavra, posição arrastável (presets topo/meio/baixo, 5–50% da base), caixa de texto (maiúscula/título/minúscula).
- 27 presets em `backend/caption-styles.config.json`, 4 categorias: trending 8, pop-expressive 8, editorial-film 6, clean-tech 5.
- 7 motores de animação: highlight 7, scale 5, pop 5, bounce 3, glow 3, box 2, karaoke 2.
- Parâmetros por preset: fonte + fallback, tamanho 92–120, cor primária/destaque/contorno/sombra, contorno 3,5–10, profundidade/alfa de sombra, negrito/itálico, espaçamento de letra/palavra, texto de prévia e uso recomendado.
- Exportações: MP4 queimado, SRT, VTT, TXT e ASS; formatos 1080×1920 (9:16), 1080×1080 (1:1) e 1920×1080 (16:9).

## O que entrou
Skill própria `animated_caption_styles` em `~/workspace/custom-skills/` (total local: 71 skills), 1º lugar na busca interna em português e inglês. Catálogo remapeado para a identidade Zenya (branco, MagnumPurple #C783FE, DeepPurpura #030316 — nenhuma cor de preset de terceiro, nenhum nome de criador como estilo nosso): caixa Magnum (box, padrão vigente da v10), destaque limpo (highlight), pop podcast, editorial calmo (scale), karaokê varredura, salto gancho (bounce), mono terminal (combina com typewriter), serifada cinema e brilho dark (glow, só exceção dark). Inclui pipeline local com o faster-whisper já instalado, blocos de 2–3 palavras, safe zones do Instagram, rotação de formato entre peças (não repetir o estilo da peça anterior) e export MP4/SRT/VTT/ASS da mesma fonte de tempos. Sem duplicar `caption_localization_delivery` (arquivo/localização), `editor_caption_bridge` (ponte para editor) nem `speech_transcription_srt` (transcrição).

## Teste local
Três estilos renderizados com ferramentas próprias (PIL + FFmpeg) em `~/workspace/agent-skills-import/testes-capite/`: `estilo-box.mp4`, `estilo-karaoke.mp4` e `estilo-pop.mp4` — 540×960, 30 fps, 3,000s, H.264 conferidos com ffprobe; contact sheet conferido visualmente (o QA corrigiu texto vazando das bordas e fundo do karaokê antes da entrega).

## Ficou de fora
Instalar/executar o app, servidor, Docker e scripts originais; copiar código, presets ou assets; fontes de preset não instaladas ou sem licença comercial clara (usar Poppins ou fonte do sistema). Publicação segue dependendo de aprovação do usuário.
