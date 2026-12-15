# Animated Caption Styles — estilos de legenda animada palavra a palavra, legenda viral, karaokê, caixa de destaque

Origem: adaptado em 2026-12-15 de muneebkhan08/Capite, commit ae3393e, licença MIT. O original é um estúdio local de legendas (faster-whisper + FFmpeg/libass) com 27 presets de motion em 4 categorias (trending 8, pop-expressive 8, editorial-film 6, clean-tech 5) e 7 motores de animação (highlight, box, pop, scale, bounce, glow, karaoke), exportando MP4/SRT/VTT/TXT/ASS em 9:16, 1:1 e 16:9. Método e catálogo reescritos em palavras próprias a partir de leitura do original em `~/workspace/agent-skills-import/src13/capite/`; nenhum app/servidor/script foi executado e nenhum código ou asset foi copiado. Combina com `speech_transcription_srt` (tempos por palavra), `caption_localization_delivery` (arquivo lateral e localização), `editor_caption_bridge` (ponte para editor) e `kinetic_type_motion` (título, não legenda); esta skill cuida só do estilo visual da legenda queimada e da rotação de formatos entre peças.

Use quando um Reels/vídeo precisar de legenda animada, quando o usuário pedir "outro formato de legenda", ou para variar o estilo de legenda de peça para peça sem repetir o anterior.

## Pipeline local (custo zero)
1. Tempos reais por palavra com o faster-whisper já instalado (venv `~/workspace/tools/faster-whisper/`, modelo base, `word_timestamps=True`; decodificar antes com FFmpeg para WAV 16 kHz mono e passar o array, como registrado em `speech_transcription_srt`). Corrigir o texto para o roteiro aprovado ("Zenya IA", "COMERCIAL") sem mexer nos tempos.
2. Agrupar em blocos curtos de 2–3 palavras (hook e CTA podem ir de 1–2); bloco novo entra no instante da primeira palavra dele, nunca antes da fala.
3. Renderizar o estilo escolhido no Remotion (controle fino de caixa/pop/escala) ou via ASS + FFmpeg/libass (rápido, CRF 18); os dois caminhos partem dos mesmos tempos.
4. Exportar junto: MP4 queimado + SRT/VTT da mesma fonte de tempos (+ ASS quando o destino for editor). Nunca divergir queimada e lateral.

## Os 7 motores de animação (o que muda de verdade)
- **Box:** palavra ativa dentro de caixa sólida arredondada, texto escuro dentro; o mais legível sobre foto e o padrão atual da Zenya (caixa MagnumPurple).
- **Highlight:** só a cor da palavra ativa muda, resto branco com contorno; limpo, bom sobre fundo escuro liso.
- **Pop:** palavra ativa cresce com overshoot curto (escala ~1,12 e volta) no instante da fala; energia sem poluir.
- **Scale:** bloco inteiro entra com escala suave e palavra ativa levemente maior; o mais editorial/clean.
- **Karaoke (wipe):** cor varre a palavra da esquerda para a direita durante a duração dela; bom para frase cantada ou CTA soletrado, cansa em narração rápida.
- **Bounce:** palavra ativa salta com spring elástico; reservar para gancho ou uma palavra, nunca a peça inteira.
- **Glow:** brilho neon ao redor da palavra ativa; só em palco dark pedido expressamente, fora do slim/clean padrão.

## Catálogo adaptado para a Zenya (cores sempre da marca)
Todos os presets do original foram remapeados: cor primária branco, destaque MagnumPurple #C783FE, contorno/sombra DeepPurpura #030316. Nenhuma cor de preset de terceiro (ciano, amarelo, vermelho, verde-limão) entra em peça da Zenya, e nome de criador não vira nome de estilo nosso.
- **Caixa Magnum (box):** caixa alta, fonte forte ~84–105px em 1080 de largura, palavra ativa em caixa MagnumPurple com texto DeepPurpura e pop leve. Padrão vigente (v10 de Ligações).
- **Destaque limpo (highlight):** branco com contorno DeepPurpura, palavra ativa em MagnumPurple; para fundo branco slim/clean com texto DeepPurpura e ativa em caixa ou cor.
- **Pop podcast (pop):** fonte grotesca forte, ativa cresce e ganha cor; talking-head e depoimento.
- **Editorial calmo (scale):** caixa mista, peso médio, ativa só escala e escurece o resto (foco de leitura); institucional e SaaS.
- **Karaokê varredura (karaoke):** wipe MagnumPurple sobre branco; CTA e frase de efeito.
- **Salto gancho (bounce):** só nos 3 primeiros segundos ou numa palavra-chave.
- **Mono terminal (pop, fonte mono):** combina com efeito digitando/typewriter e `keyboard_sound_design`; palavra ativa em MagnumPurple, nunca verde-matrix.
- **Serifada cinema (scale, serifada):** só quando o usuário pedir outro formato cinematográfico; destaque MagnumPurple, nunca dourado.
- **Brilho dark (glow):** palco DeepPurpura com halo MagnumPurple; exceção pedida, não padrão.
Rotação: anotar o estilo usado na peça anterior e escolher outro motor na próxima; repetir o mesmo formato de legenda em sequência é erro, igual a repetir layout.

## Parâmetros e safe zones
- Fonte forte legível no celular: em 1080×1920, corpo entre ~72 e 110px conforme o bloco; ajustar por trecho para caber sem vazar, letras inteiras sempre.
- Contorno 4–8px e sombra suave DeepPurpura sobre foto/vídeo; sobre fundo liso, contorno fino ou nenhum.
- Posição: terço inferior seguro, acima da área de nome/descrição/botões do Instagram e sem cobrir rosto, celular da cena nem CTA; no fechamento com logo/CTA, a legenda some ou reduz.
- Caixa alta nos estilos de energia (box/pop/bounce); caixa mista nos editoriais (scale/serifada). Uma decisão por peça, sem misturar.
- Palavra ativa muda no frame do início dela; pop/escala duram 120–200ms e assentam antes da próxima palavra.

## Conferência antes de entregar
- Contact sheet com frames de cada bloco: leitura, respiro nas bordas, caixa sem sobrepor a palavra anterior, safe zone respeitada.
- Tempos conferidos contra a fala (precisão do modelo base ~0,1–0,2s; palavra fundida se reparte no intervalo medido).
- SRT/VTT validados: tempos crescentes, sem sobreposição, fechando com a duração do vídeo.
- Não publicar sem aprovação; legenda é parte da peça, publicação é ordem separada.

## Limits
- Não instalar nem executar o app/servidor original, não copiar código, presets ou assets dele; o catálogo aqui é método reescrito nas cores da marca.
- Fonte de preset (Montserrat, Bebas, Playfair etc.) só usar se estiver instalada ou for livre para uso comercial; na dúvida, Poppins (equivalente web da Gilroy) ou fonte do sistema.
- Legenda automática sem revisão não entrega: nome da marca, palavra-chave e CTA conferidos contra o roteiro.
