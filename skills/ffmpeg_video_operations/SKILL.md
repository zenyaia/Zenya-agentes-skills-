# FFmpeg Video Operations

Origem: adaptado em 2026-12-15 de ychoi-kr/claude-ffmpeg-skill, commit b88cb5c, licença MIT. Método reescrito em palavras próprias a partir de leitura do original em `~/workspace/agent-skills-import/src6/claude-ffmpeg-skill/`; nenhum script ou instalador de terceiros foi executado ou copiado. FFmpeg local já instalado (8.1.2), com ffprobe.

Use para operação direta de mídia sem abrir editor: cortar trecho, converter formato, redimensionar/recortar para 9:16, 1:1 ou 16:9, comprimir, extrair áudio/frame, gerar GIF, queimar ou embutir legenda, juntar clipes, ajustar velocidade/volume e exportar MP4 pronto para Instagram/YouTube. É a ferramenta de acabamento das outras skills de vídeo, não substitui direção de edição (Hypit, vertical-video-editing).

## Antes de rodar
- Inspecione com ffprobe: duração, resolução, fps, codecs, canais de áudio e rotação. Nunca presuma o arquivo de entrada.
- Confirme saída, destino e se pode sobrescrever; arquivo do usuário nunca é apagado nem substituído sem ordem expressa. Saída nova com nome claro (`-30s-9x16.mp4`).
- Corte preciso pede reencode; corte rápido com stream copy só corta em keyframe e pode deslocar o início — avise a diferença quando o ponto exato importa.

## Receitas Zenya
- Reels/Shorts: 1080x1920, 30 fps, H.264 + AAC, `+faststart`. Recorte central só quando o assunto está no centro; rosto fora do centro pede crop deslocado ou fundo desfocado (blur-pad), nunca esticar.
- Corte de 30s: `-ss` antes do `-i` para busca rápida com reencode mantém precisão e velocidade.
- Qualidade: CRF 18–20 para master social, preset medium/slow conforme prazo; CRF 23 só para rascunho. Áudio AAC 160–192k, loudness conferida com loudnorm em duas passadas quando for peça final.
- Legenda queimada: fonte legível, margem segura inferior, palavra-chave em MagnumPurple #C783FE sobre fundo DeepPurpura #030316 ou branco; conferir frame renderizado, não só o comando.
- GIF só para prévia curta: paleta gerada em duas passadas, fps reduzido, largura máxima 540.
- Thumbnail/frame: extrair no instante de maior clareza e conferir visualmente antes de entregar.

## Verificação
- Rode ffprobe na saída: duração, dimensões, fps, codecs e tamanho batem com o pedido.
- Extraia 3 frames (início, meio, fim) e olhe: sem barra preta inesperada, sem texto cortado, sem frame congelado no fim.
- Confira áudio presente e sem clipping quando a peça tem som; silêncio acidental é defeito, não estilo.
- Reporte comando essencial, especificações finais e qualquer perda (crop, recompressão) em linguagem simples.

## Regras Zenya
- Identidade só DeepPurpura #030316, MagnumPurple #C783FE e branco; slim/clean, letras inteiras, logo oficial em alta quando entrar.
- Não inventar preço, métrica ou resultado em texto queimado; não publicar sem aprovação.
- Custo zero e local: nenhuma operação aqui pede serviço pago.

## Limits
- Não instalar FFmpeg nem pacote novo sem necessidade: já está presente; se faltar em outra máquina, apresentar opção gratuita antes.
- Não usar receita de terceiro copiada literalmente em produção sem conferir parâmetros; comando que não foi testado na saída não é entrega.

## Mixagem e volume com alvo medido (2026-12-20)

Método adaptado de leitura do kit plasdigital/edicao-video-kit-aluno (sem
licença; comandos reescritos/conferidos localmente, nada copiado):

- Voz e efeitos em pistas separadas até a mixagem final; uma trilha de
  efeitos da mesma duração do vídeo, misturada sem normalização automática
  que abaixe a voz, com limitador na saída. Conferir canais (mono × estéreo)
  e duração das pistas antes: trilha mais longa/curta é a causa clássica de
  "áudio sumiu depois da mixagem".
- Alvo de internet medido, não chutado: cerca de -16 LUFS integrado e true
  peak abaixo de -1 dBTP na peça final (loudnorm em duas passadas quando é
  master; uma passada só para prévia). Medir de novo depois de codificar.
- Voz com passa-altas suave (ordem de 65 Hz) tira ronco sem afinar a fala;
  efeito nunca compete com sílaba importante (ducking ou volume menor).
- Juntar trechos de formatos diferentes: normalizar codec, dimensões, fps,
  timescale e espaço de cor de cada entrada antes do concat; concat com
  stream copy presumindo compatibilidade é defeito esperando acontecer.
- Corte em série: re-encodar trecho a trecho (quadro exato), fade de áudio
  de ~30 ms por emenda e conferência da duração final contra o plano —
  ver `spoken_take_marker_cutting`.
