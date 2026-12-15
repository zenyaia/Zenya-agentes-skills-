# Polished Screen Demo

Origem: adaptado em 2026-12-15 a partir de webadderallorg/Recordly (clone raso só para leitura em `~/workspace/agent-skills-import/src14/recordly/`, README e LICENSE lidos em texto puro; nenhum app, instalador ou script executado, nenhum código ou asset copiado). Licença do original: AGPL-3.0, com uso pessoal gratuito e licença comercial para os downloads oficiais — por isso só o método foi reescrito em palavras próprias.

Use para a camada de acabamento de uma gravação de tela do painel Zenya: a demo já roteirizada vira vídeo limpo e profissional sem edição manual quadro a quadro. Não duplica `product_demo_walkthrough`, que cuida do roteiro de passos, da fidelidade da tela real e do retake por passo; esta skill cuida de como a gravação é apresentada — zoom, cursor, fundo, moldura e exportação.

## Zoom ancorado na ação, nunca punch-zoom
- Sugira os zooms a partir da atividade do cursor: onde o cursor para, clica ou um menu abre, ali nasce um zoom; onde só passa de raspão, não.
- Zoom entra e sai devagar, com easing suave e tempo de leitura no ponto focal antes de voltar. Ampliação moderada (a região da ação legível no celular), nunca tão perto que corte letras da interface.
- Cada zoom é editável como item de timeline: início, duração, foco e ampliação ajustáveis depois, sem regravar. Zoom marcado manualmente no passo importante vale mais que o automático.
- Proibido no padrão Zenya: punch-zoom, shake, tela mexendo e zoom que persegue cada movimento do mouse. Se o zoom distrai da ação, ele sai.

## Cursor calmo e clique visível
- Suavize a trajetória do cursor (amostragem e interpolação) para tirar tremida de mão, mantendo o caminho real — cursor calmo não é cursor teleportando.
- Cursor com tamanho constante durante o zoom, para não virar uma seta gigante na tela ampliada.
- Clique destacado com anel ou ondulação discreta em MagnumPurple #C783FE, curta e abaixo da narração; sem burst chamativo, sem som de botão.
- Pausa curta antes do clique e resultado visível depois, como no roteiro de passos; o destaque marca o instante, não substitui a consequência.

## Fundo, moldura e identidade
- Tela flutuando sobre fundo liso nas cores oficiais — branco slim/clean como padrão, DeepPurpura #030316 quando a peça pedir dark — com respiro em volta, cantos arredondados e sombra suave. Nada de papel de parede de terceiro nem degradê inventado; roxo só em detalhe e palavra-chave.
- Título curto por cena com palavra-chave em MagnumPurple, logo oficial em alta no fechamento, um visual grande por cena.
- Webcam só quando a peça pedir rosto: círculo ou retângulo arredondado no canto, sem cobrir o elemento demonstrado, e sai da frente quando o zoom aproxima da ação.
- Anotação só para apontar o que importa: seta ou moldura fina na região, texto curto. Dado de cliente real nunca aparece — registro fictício ou borrão antes da gravação, conferido frame a frame.

## Tempo, legenda e variantes
- Corte espera de carregamento e acelere trecho morto; desacelere gesto rápido demais para acompanhar. Nunca corte a consequência de um clique.
- Legenda palavra a palavra pelo faster-whisper local já instalado, estilo do catálogo `animated_caption_styles`, fora da área da ação.
- Mesma gravação, duas saídas: 16:9 para apresentação e YouTube; 9:16 recortando na região da ação (o foco do zoom vira o enquadramento) para Reels, com safe zones respeitadas.
- Export MP4 H.264 + AAC, resolução e qualidade declaradas; GIF curto só para interação isolada, com loop do cursor voltando ao início quando fizer sentido.

## Limits
- Só método adaptado: não instalar nem executar o aplicativo original, seus instaladores ou scripts; gravação, zoom, cursor e render pelo caminho local (captura própria, Remotion/ffmpeg).
- AGPL-3.0 do original cobre o código dele; nenhum trecho, preset, fundo ou asset dele entra nas peças da Zenya.
- Demo polida não é demo encenada: funcionalidade, número e resultado só os que a tela real prova, sem preço nem promessa não confirmada.
- Credencial, token e dado real nunca aparecem, nem por um frame; contact sheet conferido antes de entregar e nada publicado sem aprovação.
