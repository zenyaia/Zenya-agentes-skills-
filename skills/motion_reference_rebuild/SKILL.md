# Motion Reference Rebuild

Origem: adaptado em 2026-12-15 de blixvip/MotionClone, commit 34bb11c, licença MIT. Método reescrito em palavras próprias a partir de leitura do original em `~/workspace/agent-skills-import/src6/MotionClone/`; o aplicativo, scripts e instaladores de terceiros não foram executados nem copiados. Combina com `hypit_video_direction` (timeline ancorada nas palavras) e `html_video_composition`.

Use quando o usuário mandar um vídeo de referência de motion graphics e quiser a animação recriada como projeto editável — texto, cores, tempos e marca trocáveis — em vez de uma cópia fechada em MP4.

## Método
1. Analise a referência frame a frame: cenas, entradas/saídas, easing, hierarquia tipográfica, paleta, ritmo de cortes e onde cada elemento nasce/morre. Extraia contact sheet e tempos reais com ffprobe.
2. Separe estrutura de conteúdo: o que se clona é o movimento e a composição; marca, fala, música, pessoa, mascote e números da referência nunca entram. Copy nova é do usuário ou aprovada por ele antes de produzir.
3. Reconstrua em código editável (Remotion ou HTML seekável): cada cena é um componente com props de texto/cor/tempo, constantes nomeadas no topo, nenhum texto hardcoded espalhado. Trocar "[SEU TEXTO]" pela copy real deve ser uma edição de uma linha.
4. Compare lado a lado: referência e rebuild em sincronia, mesmo fps e duração, contact sheets pareadas. Liste onde difere (fonte, espaçamento, easing) e corrija o que importa para a leitura, sem perseguir pixel idêntico de obra alheia.
5. Entregue projeto + MP4 renderizado + capa, com instrução curta de onde trocar texto, cor e tempo.

## Regras Zenya
- Identidade própria sempre: DeepPurpura #030316, MagnumPurple #C783FE e branco, slim/clean, muito respiro, logo oficial em alta, letras inteiras dentro dos cards.
- Referência é inspiração de estrutura/motion; quando o usuário pedir clone fiel de layout/tempos, reproduzir estrutura trocando marca, pessoas, fala, música e números — e creditar a fonte ao citá-la.
- Sem preço, métrica ou resultado inventado; sem publicar sem aprovação; custo zero com render local.

## Limits
- Não rodar o estúdio/app de terceiros nem conectar conta de IA externa sem decisão expressa do usuário; a reconstrução aqui é código próprio.
- Texto pequeno, fonte desconhecida, foto e 3D complexo da referência podem não reconstruir fielmente: avisar antes, não prometer idêntico.
- Não baixar vídeo de terceiro para reuso comercial sem autorização; referência enviada pelo usuário é para estudo de estrutura.
