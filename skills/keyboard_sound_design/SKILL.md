# Keyboard Sound Design — som de teclado digitando, clique de tecla, efeito typewriter em vídeo

Origem: adaptado em 2026-12-15 de keyboard-sounds/keyboardsounds-pro, commit bac56ac, licença MIT. O original é um app desktop que toca sons de teclado/mouse enquanto a pessoa digita (20 perfis embutidos: 13 de teclado, 7 de mouse; efeitos de pitch, pan e equalizador; volume por dispositivo). Método reescrito em palavras próprias a partir de leitura do original em `~/workspace/agent-skills-import/src12/keyboardsounds-pro/`; nenhum app/instalador foi executado e nenhum sample de áudio de terceiro foi copiado — os cliques são sintetizados localmente. Combina com `kinetic_type_motion` (o texto digitando) e `measured_motion_direction`; esta skill cuida só do som da tecla, não da animação do texto.

Use quando um vídeo tiver efeito digitando/typewriter, cursor piscando, busca sendo digitada, mensagem sendo escrita ou clique de mouse em destaque.

## Perfis (síntese local própria)
- **Mecânico (thock):** ruído filtrado grave-médio + corpo senoidal ~140 Hz com decay rápido; o mais satisfatório para palavra-chave em Reels.
- **Laptop:** clique curto e agudo (~45 ms), discreto; bom sob narração contínua.
- **Membrana/suave:** ataque macio, pouco brilho; para cena calma ou fundo.
- **Máquina de escrever:** clique metálico com harmônico agudo; reservar para gancho retrô ou uma palavra só, cansa rápido.
- **Mouse:** clique seco único, mais curto que tecla; usar no instante do cursor clicando, nunca em rajada.

## Humanização (o que separa real de robótico)
- Pitch varia ±4–6% por tecla e volume ±15%; nunca repetir o mesmo clique idêntico em sequência.
- Intervalo entre letras irregular: base 90–160 ms com jitter de ±15 ms, pausa maior antes de palavra nova e no fim da frase.
- Pan pela posição da tecla no teclado (esquerda do teclado soa à esquerda, direita à direita), sutil (±0,5 no máximo).
- Teclas especiais têm som próprio: espaço mais grave e oco, Enter com confirmação curta, Backspace mais seco.
- Equalizar por cena: cortar brilho acima de ~6 kHz quando houver voz por cima, para não competir com a fala.

## Sincronia e mix
- Um clique por letra, no frame exato em que a letra aparece; cursor piscando não faz som.
- Só algumas palavras digitam (palavra-chave, CTA, busca); digitar a frase inteira polui e cansa.
- Mix abaixo da voz: pico dos cliques entre −14 e −10 dBFS quando há narração, nunca acima do pico da voz; sem narração pode subir, mas sem estourar.
- Sem música de fundo quando o usuário pediu só efeitos: clique de tecla é efeito pontual, não cama.
- Renderizar a trilha de cliques como WAV separado e muxar; conferir waveform: silêncio limpo entre rajadas.

## Regras Zenya
- Identidade visual segue DeepPurpura #030316, MagnumPurple #C783FE e branco; som não muda a marca.
- Efeito discreto e escolhido para aquele conteúdo; sem sino, sem botão genérico repetido.
- Custo zero, síntese local; não publicar sem aprovação.

## Limits
- Não instalar nem executar o app original, não importar perfis/samples de terceiros sem conferir licença do sample (a licença MIT cobre o código, não necessariamente cada áudio embutido).
- Som sintetizado tem caráter de teclado, não é gravação de um teclado real específico; declarar isso se o usuário pedir fidelidade de um modelo.
