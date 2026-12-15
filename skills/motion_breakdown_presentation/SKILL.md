# Motion Breakdown Presentation

Origem: adaptado em 2026-12-15 de blixvip/NullMotion, commit d38ba81, licença MIT. Método reescrito em palavras próprias a partir de leitura do original em `~/workspace/agent-skills-import/src9/NullMotion/`; o servidor, scripts e instaladores de terceiros não foram executados nem copiados. Combina com `motion_reference_rebuild` e `ready_to_post_clip_packaging`.

Use quando o usuário quiser mostrar o bastidor de um vídeo pronto — para cliente, prospect ou portfólio — tocando o filme final em sincronia com os rascunhos e versões que geraram ele, e exportar esse breakdown como um MP4 só.

## Método
1. Guarde os rascunhos de verdade: a cada versão relevante (v1, v2, final), salve o MP4 ou frames-chave com o mesmo fps e duração do final. Sem rascunho real não há breakdown honesto — nunca fabrique um "antes" depois.
2. Monte a tela de apresentação: filme final grande em cima, um rascunho simples (preto e branco ou wireframe) por seção embaixo, playhead e contorno de destaque seguindo o filme frame a frame. Rótulo curto por seção dizendo o que mudou (ex.: "karaokê no tempo da palavra", "sem música de fundo").
3. Sincronia é o produto: mesmo timecode em todas as faixas, corte de seção no mesmo instante em cima e embaixo. Confira com contact sheet pareado antes de entregar.
4. Exporte um MP4 único do breakdown (ffmpeg local: empilhar faixas com vstack/hstack, desenhar playhead e rótulos), no formato do canal — 9:16 para Reels/Stories, 16:9 para apresentação.
5. Entregue breakdown + capa + legenda curta explicando o processo, sem prometer resultado comercial que o vídeo não prova.

## Regras Zenya
- Identidade própria: DeepPurpura #030316, MagnumPurple #C783FE e branco, slim/clean, logo oficial em alta, letras inteiras nos cards.
- Breakdown mostra processo real da Zenya; rascunho de referência de terceiro nunca entra como se fosse nosso, e marca/fala/música alheias ficam fora.
- Sem preço, métrica ou resultado inventado; sem publicar sem aprovação; custo zero com ffmpeg/Remotion locais.

## Limits
- Não rodar o servidor/app de terceiros nem conectar conta externa sem decisão expressa do usuário; a montagem aqui é código próprio.
- Se as versões antigas não foram guardadas, diga isso e passe a guardar a partir da próxima peça em vez de encenar um bastidor.
