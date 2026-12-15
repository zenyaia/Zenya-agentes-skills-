# Relatório — Leva de vídeo 3 (2026-12-15)

Método permanente: originais só para leitura em `~/workspace/agent-skills-import/src6/`, nenhum script/instalador/npx de terceiro executado, reescrita como skill adaptada própria em `~/workspace/custom-skills/` com regras Zenya por cima (DeepPurpura #030316, MagnumPurple #C783FE, branco, slim/clean, sistema real, sem preço/resultado inventado, custo zero, nada publicado). Total local: 46 → **53 skills**.

## Duplicatas barradas (já incorporadas, não duplicadas)
- `kurbaitaev/ghost-editor` → já é `raw_take_reel_editor`.
- `AgriciDaniel/claude-shorts` → já é `shorts_extraction`.
- `zhuyansen/awesome-claude-video-skills` → já incorporado (4 skills novas na leva anterior).
- `heygen-com/hyperframes-launches` → já é `hyperframes_launch_compositions` (anatomia de launch film). O item novo desta leva é o framework `heygen-com/hyperframes`, incorporado abaixo como método distinto.

## Fontes, commits e licenças (leitura em src6/)
| Fonte | Commit | Licença | Skill criada |
|---|---|---|---|
| ychoi-kr/claude-ffmpeg-skill | b88cb5c | MIT | `ffmpeg_video_operations` |
| blixvip/MotionClone | 34bb11c | MIT | `motion_reference_rebuild` |
| iart-ai/motion-skills | eaa7341 | MIT (10 core no repo, 56+ em packs) | `kinetic_type_motion` |
| yt-dlp/yt-dlp | 484e9d2 | Unlicense | `authorized_video_download` |
| openai/whisper | 8609812 | MIT | `speech_transcription_srt` |
| CloudAI-X/threejs-skills | 0e18186 | MIT (13 skills, alvo three.js r186) | `threejs_3d_scene` |
| heygen-com/hyperframes | 5b0e465 | Apache 2.0 | `html_video_composition` |

## Skills criadas (todas verificadas em 1º lugar na busca interna)
1. `ffmpeg_video_operations` — corte, conversão, 9:16/1:1/16:9, compressão, áudio/frame/GIF, legenda queimada, export MP4 social com ffprobe + frames conferidos.
2. `motion_reference_rebuild` — referência de motion recriada como projeto editável (texto/cor/tempo em props), comparação lado a lado, sem copiar marca/fala/música; combina com Hypit.
3. `kinetic_type_motion` — tipografia cinética, título animado, lower third e gráfico com número exato nas cores da marca.
4. `authorized_video_download` — download só de conteúdo próprio/licenciado/autorizado, respeitando termos e direitos; sem burlar paywall/DRM/login.
5. `speech_transcription_srt` — fluxo completo PT → SRT/VTT com tempos, correção de termos da marca, velocidade de leitura e validação; instalação pesada pendente de decisão (abaixo).
6. `threejs_3d_scene` — cena 3D API atual: logo oficial girando, luz suave, câmera orbitando determinística, entrega HTML conferida ou frames de vídeo.
7. `html_video_composition` — composição HTML seekável (frame = função pura do tempo) renderizada localmente para MP4, implementada com o Remotion já em uso.

## Estado das ferramentas
- **FFmpeg**: já instalado, versão **8.1.2** (+ ffprobe). Nada instalado.
- **yt-dlp**: instalado em venv próprio `~/workspace/tools/yt-dlp/` (pip, 38 MB), `--version` = **2026.12.12**. Nenhum vídeo baixado (o prompt tinha placeholder de link).
- **Whisper**: **não instalado** nesta leva. O pacote `openai-whisper` puxa PyTorch (centenas de MB a poucos GB conforme variante) e modelos de 75 MB (tiny) a ~3 GB (large). Alternativas leves registradas na skill para decisão do usuário: faster-whisper (runtime leve, ainda baixa modelo), whisper.cpp (binário pequeno, modelo quantizado) ou API paga por minuto (só com decisão sobre serviço/orçamento). Enquanto isso, roteiro conhecido + pausas medidas ancora legenda por frase.

## Testes locais (`~/workspace/agent-skills-import/testes-leva-video-3/`)
- FFmpeg: vídeo sintético 40s 1280x720 gerado localmente → corte de **30,000s, 1080x1920, 30 fps, H.264+AAC, faststart** (`corte-30s-9x16.mp4`), ffprobe conferido e contact sheet de 3 frames olhada.
- SRT: `exemplo.srt` com 3 cues validado por script próprio — numeração, formato de tempo, sem sobreposição, 11,7–19,3 caracteres/s.
- Kinetic type + composição HTML: anúncio sintético **12,000s, 1080x1920, 30 fps** (`anuncio-12s-9x16.mp4`) com "Centralize. Automatize. Conecte." entrando palavra a palavra nas cores oficiais, props editáveis em `composicao-props.json`, contact sheet conferida visualmente (letras inteiras).
- Three.js: página própria `cena3d-logo.html` (logo oficial HQ como textura, luz suave com sombra, órbita determinística por tempo, three@0.186 via CDN), sintaxe JS validada com `node --check`. Screenshot não foi possível: não há Chromium/Firefox instalado neste ambiente — conferência visual da cena fica para abrir a página no navegador.
- MotionClone: método incorporado e combinado ao Hypit; o teste de reconstrução editável é o mesmo das props acima (texto/cor/tempo trocáveis numa linha). O app/estúdio de terceiros não foi rodado.

## O que ficou de fora
- Instaladores, npx, CLIs e estúdios de terceiros (MotionClone app, iArt online/MCP pago, HyperFrames CLI/Studio/créditos) — só com decisão expressa do usuário sobre serviço e orçamento.
- Pacote pesado do Whisper e download de modelos — decisão do usuário após ver tamanho/alternativas.
- Download de qualquer vídeo (placeholder) e qualquer contorno de paywall/DRM/login.
- Assets, templates, música e fontes dos repositórios originais — só método reescrito entrou.

## Próximo passo (regra permanente do usuário)
Subir as 7 skills novas + este relatório para o repositório GitHub dele (`zenyaia/Zenya-agentes-skills-`), junto das 46 anteriores — total 53.
