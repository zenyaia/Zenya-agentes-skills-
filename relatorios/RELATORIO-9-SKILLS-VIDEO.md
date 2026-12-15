# 9 skills de vídeo incorporadas — 2026-12-14

Originais clonados só para leitura em `~/workspace/agent-skills-import/src3/`. Nenhum script, instalador ou `npx` de terceiros foi executado. Cada fonte virou uma skill adaptada própria em `~/workspace/custom-skills/`, com as regras da Zenya por cima, e foi conferida na busca interna de skills.

| Fonte | Skill adaptada | O que faz | Teste feito aqui |
|---|---|---|---|
| artemisln/edit-reel `56631f1` MIT | `reel_talking_head_edit` | Talking-head → Reels: corta silêncios/retakes, legenda karaokê, zooms sutis, overlays e SFX discretos; modos demo, patrocinado e shot-list | Corte + crop 9:16 + legenda ASS queimada em vídeo sintético |
| louisedesadeleer/cut-video `cbfd24d` MIT | `aggressive_video_cutting` | Enxuga gravação longa removendo silêncios, fillers e retakes, com limiar calibrado pelo ruído e conferência de cada junção | silencedetect achou os 2 silêncios plantados; trim+concat 5s → 3s |
| rediumvex/viral-hooks-skill `e26b339` MIT | `viral_hooks` | 3 hooks por tema de categorias distintas, até 12 palavras, com recomendação | Hooks de teste para ligações pelo WhatsApp, sem número inventado |
| santmun/color-grade-skill `cd1cc85` MIT declarado, sem LICENSE | `color_grading` | Grade natural premium com proteção de pele/altas luzes, antes/depois aprovado antes do lote, LUT local | Grade próprio via ffmpeg com antes/depois lado a lado |
| AgriciDaniel/claude-shorts `a369fad` MIT | `shorts_extraction` | Extrai Shorts de vídeo longo pontuando segmentos e renderizando legenda no Remotion | Rubrica + corte vertical validado 1080x1920 com ffprobe |
| nopefallacy/vertical-video-editing-skills `8de3a87` MIT | `vertical_video_editing` | Gramática vertical: hook 1–3s, A-roll + B-roll, cortes não-metrônomos, layouts editoriais, gate de verificação | Método aplicado no pipeline Remotion/ffmpeg local, sem HyperFrames |
| Jakeschincariol/youtube-agent-skill `a2feb21` MIT | `youtube_channel_agent` | 11 frentes de canal: roteiro, hooks, título+thumbnail, cortes, retenção, Shorts, SEO, capítulos e auditoria | Análise própria de retenção/outlier em dados sintéticos |
| louisedesadeleer/clipify `4cf39e7` MIT | `short_clip_reframing` | Clipes verticais por diálogo/ação/híbrido, reframe seguindo quem fala ou split-screen, legenda palavra a palavra | Reframe 16:9 → 9:16 + legenda ASS em vídeo sintético |
| AgriciDaniel/claude-youtube `6b4b9d9` MIT beta | `youtube_strategy_system` | Estratégia por nicho/porte/objetivo roteando para auditoria, SEO, roteiro, calendário, concorrentes e monetização | Camada de método com dados sintéticos, sem API/OAuth |

## Testes
Arquivos em `~/workspace/agent-skills-import/testes-9-skills/`: vídeo sintético com silêncios plantados, `corte-vertical-legendado.mp4` (1080x1920, 3,0s, áudio presente), `antes-depois.png` do grade e análise de retenção (maior queda localizada; outlier = 6,7x a mediana).

## O que ficou de fora e por quê
- Instaladores e `npx` originais: não executados. O comando `npx vertical-video-editing-skill` (singular) diverge do pacote real (plural) e poderia baixar outro pacote.
- Auto-instalações silenciosas (conda/MFA no cut-video, pip/brew no color-grade, PyTorch/modelo Whisper no claude-shorts): removidas na adaptação. Whisper local não está instalado aqui; transcrição usa roteiro conhecido ou timestamps manuais até decisão expressa de instalar.
- claude-youtube com API/OAuth/MCP pago: só o método foi adaptado; conectar exige decisão expressa e chave pela página segura.
- color-grade sem arquivo LICENSE: método adaptado, código não copiado.
