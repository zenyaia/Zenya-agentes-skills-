# HTML Video Composition

Origem: adaptado em 2026-12-15 de heygen-com/hyperframes, commit 5b0e465, licença Apache 2.0 (framework HTML→MP4 determinístico; distinto de hyperframes-launches, já incorporado como anatomia de launch film). Método reescrito em palavras próprias a partir de leitura do original em `~/workspace/agent-skills-import/src6/hyperframes/`; CLI, npx, estúdio e créditos de terceiros não foram executados nem contratados. Implementação local equivalente: Remotion já em uso (`remotion_video_production`).

Use para compor vídeo como página: HTML/CSS/JS com animação seekável (o frame é função pura do tempo), renderizado para MP4 determinístico — anúncio 9:16 de 12s, título animado, fundo limpo, cards e mockups editáveis como código.

## Método
- Composição declarativa: largura, altura, fps e duração fixos no topo; cada cena é um bloco com início/fim em segundos e props de texto/cor. Nada de animação dependente de relógio real ou de aleatoriedade sem seed.
- Tempo como entrada única: estado visual calculado de `t` (progresso, easing, opacidade), o que permite scrub, contact sheet em qualquer instante e render idêntico a cada execução.
- Tipografia e layout de página: hierarquia forte, um visual grande por cena, palavra-chave em caixa MagnumPurple, microtextos e pílulas quando fizer sentido — o mesmo slim/clean das artes estáticas.
- Mídia (foto, mockup, logo) entra como asset local conferido; dado de cliente real nunca entra sem borrão.
- Render local para MP4 H.264+AAC com faststart; QA por contact sheet de todas as cenas e ffprobe final antes de entregar.

## Regras Zenya
- Só DeepPurpura #030316, MagnumPurple #C783FE e branco; logo oficial em alta; letras inteiras; layout varia por peça.
- Copy de produto/serviço só com fato confirmado do sistema real; sem preço/resultado inventado; CTA de palavra-chave quando for peça social.
- Não publicar sem aprovação; custo zero no render local.

## Limits
- Não rodar CLI/npx nem usar estúdio/créditos do original sem decisão expressa do usuário sobre serviço e orçamento; o método aqui roda no que já temos.
- Animação seekável exige disciplina: biblioteca que anima por relógio próprio quebra o determinismo e fica fora da composição.
