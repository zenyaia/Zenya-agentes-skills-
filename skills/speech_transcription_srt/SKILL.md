# Speech Transcription SRT

Origem: adaptado em 2026-12-15 de openai/whisper, commit 8609812, licença MIT. Método reescrito em palavras próprias a partir de leitura do original em `~/workspace/agent-skills-import/src6/whisper/`. O pacote NÃO foi instalado nesta leva: ele puxa PyTorch pesado (centenas de MB a poucos GB conforme variante) e modelos de 75MB (tiny) a ~3GB (large); instalação é decisão do usuário após ver tamanho e alternativas.

Use para transcrever vídeo/áudio em português e gerar legenda .srt/.vtt com tempos certos, base para karaokê, corte por palavra e localização (`caption_localization_delivery`).

## Fluxo completo (quando a ferramenta estiver instalada)
1. Extraia o áudio com FFmpeg local: mono, 16 kHz, WAV/FLAC, sem normalização agressiva que destrua consoante.
2. Escolha o modelo pelo uso: rascunho rápido aceita modelo pequeno; legenda final de peça comercial pede modelo médio/grande ou revisão humana da transcrição. Declare modelo e idioma forçado `pt` — detecção automática erra em áudio curto.
3. Gere segmentos com timestamps e, quando a ferramenta oferecer, tempos por palavra para karaokê e corte fino.
4. Pós-processe: corrija nomes próprios e termos da marca (Zenya pronuncia-se "Zênia", escreve-se Zenya), quebre linhas em blocos de sentido, máximo ~42 caracteres por linha e 2 linhas por cue, velocidade de leitura confortável (até ~20 caracteres/s).
5. Valide o SRT: numeração sequencial, formato `HH:MM:SS,mmm`, cues sem sobreposição, fim depois do início, último cue dentro da duração do vídeo. Confira 3 pontos do vídeo contra a legenda.

## Alternativas leves para decisão do usuário
- faster-whisper: mesma família de modelos, runtime bem mais leve que PyTorch completo e rápido em CPU; ainda baixa o modelo escolhido.
- whisper.cpp: binário pequeno, modelos quantizados; bom para transcrição local repetida.
- API de transcrição paga: zero instalação, custo por minuto — só com decisão expressa sobre serviço e orçamento, chave pela página segura.
- Sem ferramenta: roteiro conhecido + pausas medidas (silencedetect) já ancora legenda por frase, como nas peças atuais; palavra a palavra fica aproximada e isso é declarado.

## Regras Zenya
- Transcrição é do material do usuário ou autorizado; não transcrever conversa de cliente para fora do sistema sem ordem expressa.
- Legenda final nas cores oficiais quando queimada; letras inteiras, safe zone respeitada.
- Não publicar sem aprovação; custo zero enquanto for local.

## Limits
- Sem instalar o pacote pesado nem baixar modelo sem decisão do usuário sobre tamanho/tempo.
- Transcrição automática erra nome, número e termo técnico: peça final passa por conferência humana do texto.

## Ferramenta instalada (2026-12-15)

faster-whisper leve instalado a pedido do usuário em `~/workspace/tools/faster-whisper/` (venv próprio, modelo base baixado e testado transcrevendo a narração do Reels de Ligações em português com tempos por palavra). Contorno necessário neste ambiente: decodificar o áudio antes com FFmpeg para WAV 16 kHz mono e passar o array ao modelo, porque a leitura direta de MP3 falha por incompatibilidade de versão do PyAV. Modelo maior (small/medium) só baixar quando a precisão pedir.
