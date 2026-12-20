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

## Glossário de correção em duas classes (2026-12-20)

Método adaptado de leitura do kit plasdigital/edicao-video-kit-aluno (sem
licença; nada copiado). Transcritor erra nome de ferramenta/marca escrevendo
como ouviu; a correção é governada, não automática cega:

- **troca** — o erro só existe como erro (grafia que nunca é palavra certa):
  pode aplicar em lote, depois de mostrar a lista ao Sr. Wendell.
- **aviso** — a forma errada também é palavra de verdade da língua: nunca
  trocar sozinho; mostrar o trecho e decidir caso a caso pelo contexto.
- Mostrar antes de aplicar, sempre: lista do que mudaria, com trecho e tempo.
  Palpite incerto entra como aviso, não como troca.
- Corrigir transcrição legível e arquivo de tempos por palavra juntos; a
  palavra corrigida herda o tempo das originais, para legenda/karaokê não
  dessincronizar.
- Termo novo errado vira linha nova no glossário do projeto (tipo, como o
  transcritor escreveu, forma certa), sem regex inventada na hora.
- Semente Zenya (termos nossos): fala "Zênia" escreve-se **Zenya**; "Zenya IA"
  nunca vira "Zenia"/"Gênia"; nomes do sistema (Bruna, Copiloto, funil) e
  ferramentas que usamos entram como troca só após a primeira ocorrência real
  conferida ouvindo o trecho.
- Não "melhorar" a fala: transcrição registra o que foi dito; corrige-se só
  o que o transcritor ouviu errado. Número, nome próprio e sigla conferem
  ouvindo o trecho curto antes da peça final.

## Arquivo de palavras e cache (2026-12-20)

- Guardar, além do SRT, um arquivo simples de uma palavra por linha
  (índice|início|fim|texto, segundos): é ele que alimenta corte por palavra,
  marcador de erro (`spoken_take_marker_cutting`), legenda karaokê e entrada
  de motion na palavra certa.
- Cache por arquivo+modelo: fonte inalterada não se re-transcreve; trocou o
  vídeo (ex.: versão cortada) ou o modelo, é transcrição nova. Isso economiza
  tempo e evita legenda com tempo do original sobre vídeo cortado.
- Modelo pequeno para ler/cortar; subir de modelo só quando o tempo da
  palavra derrapar num corte que depende dele — modelo pesado é decisão do
  Sr. Wendell pelo tamanho/tempo, nunca download silencioso.
