# Editor Caption Bridge

Origem: adaptado em 2026-12-15 a partir de tmoroney/auto-subs, commit 849bb38, licença MIT. Original só para leitura em `~/workspace/agent-skills-import/src7/auto-subs/`; nada executado ou copiado.

Use para legenda automática local que precisa viver dentro do editor (DaVinci Resolve, Premiere, After Effects) ou sair como arquivo: transcrição com tempos, identificação de quem fala e estilo por locutor. O que acrescenta: `speech_transcription_srt` gera SRT e `caption_localization_delivery` entrega legenda localizada; nenhuma trata diarização com estilo por pessoa nem a ponte com a timeline do editor.

## Transcrição local com locutores
- Modelo proporcional à peça: rápido para rascunho e conferência, maior para entrega; tudo local e offline quando possível, sem mandar áudio de cliente para nuvem sem decisão do usuário.
- Diarização: cada locutor ganha rótulo e estilo próprio (cor só dentro da identidade: DeepPurpura #030316, MagnumPurple #C783FE, branco), para entrevista e podcast não virarem bloco único.
- Densidade de legenda configurável: linhas, caracteres por linha e palavras por bloco conforme destino (Reels pede bloco curto; YouTube aceita bloco maior), sempre legível no celular.

## Ponte com o editor
- Entregue no formato que o destino lê: SRT/VTT lateral, JSON com tempos por palavra para karaokê, e legenda vinculada à timeline quando o editor aceita — mesma fonte de tempos em todos.
- Estilo nasce do padrão da casa: fonte limpa, palavra ativa em MagnumPurple, fundo de pílula quando o fundo for foto, fora das áreas da interface.
- Revisão humana antes de entregar: nome da marca é Zenya IA, termo do sistema consistente, erro em palavra-chave reprova.

## Limits
- Só método adaptado: não instalar o app original nem baixar modelo de transcrição pesado sem decisão expressa; caminho local leve primeiro, custo zero.
- Tradução automática não substitui localização revisada; variante de idioma declarada no arquivo.
- Áudio de cliente é dado sensível: não subir para serviço externo nem guardar além do necessário.
