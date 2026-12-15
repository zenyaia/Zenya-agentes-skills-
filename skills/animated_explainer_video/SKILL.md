# Animated Explainer Video

Origem: adaptado em 2026-12-15 de petergyang/video-explainer, commit be2f729161585be2482f6a5699e8cfb47da3daeb, licença MIT (fonte Inter empacotada sob OFL no original, não copiada). Método reescrito em palavras próprias a partir de leitura do original em `~/workspace/agent-skills-import/src4/video-explainer/`; nenhum script, instalador ou asset de terceiros foi executado ou copiado.

Use para explicar um tema, produto ou processo em vídeo animado de cerca de 1 minuto (alvo 60–75s, teto 2min), com roteiro único dirigindo narração, legenda sincronizada e cena. O que acrescenta às skills existentes: o formato "um exemplo atravessa o vídeo inteiro + um visual-herói contínuo que se transforma + QA de contato antes da entrega", que `remotion_video_production` (motor de render), `hypit_video_direction` (referência), `shorts_extraction`/`short_clip_reframing` (cortes de material longo) e `youtube_strategy_system` (canal) não definem.

## Roteiro primeiro, cena depois
- Verifique cada afirmação, número e passo contra fonte primária ou material do usuário antes de escrever; o que não se confirma não entra, nem como número de fundo.
- Dimensione pela fala: cerca de 2,5 palavras por segundo, 5–8 cenas num minuto narrado; corte tangente em vez de acelerar a voz.
- Abra em até 3s com pergunta, tensão ou fato concreto legível sem som, siga um único exemplo do começo ao fim (um lead, uma conversa, um agendamento) e feche respondendo a abertura.
- Fale para quem não é técnico por padrão: frases curtas, verbo ativo, modelo mental concreto, sem sigla sem explicação; em conteúdo Zenya, pronúncia "Zênia" e "sistema de gestão" no lugar da sigla CRM.
- Um arquivo de roteiro manda em tudo: modo visual, público, voz, música, legendas, cenas com tempos e cues de som ancoradas em palavras. Mudou a palavra falada, realinha; mudou só o visual, não regrava voz.

## Visual-herói, nunca slide
- Escolha um modo e sustente: motion gráfico 2D limpo (padrão, mais barato), ilustrado ou 3D só quando o tema ganha de verdade com isso e o usuário aprova o custo de produção.
- Um visual principal ocupa a maior parte do quadro e se transforma visivelmente a cada 2–3s — câmera aproxima, caminho se desenha, objeto muda de estado. Card de texto sobre fundo parado é slide disfarçado: refaça.
- Rótulo curto (1–4 palavras), contraste forte e fora da faixa da legenda; número grande só quando é fato confirmado e é o assunto da cena.
- Reuse cenário, personagem e componente entre cenas em vez de construir um mundo novo por cena; continuidade visual é o que separa filme de apresentação.
- Toda animação é função determinística do tempo: mesmo instante, mesmo frame, para preview, QA e render final baterem.

## Áudio e legenda sincronizados
- Narração local e gratuita primeiro; voz ou música de API paga só com decisão expressa do usuário sobre serviço e orçamento, e chave nunca pelo chat.
- Alinhe palavra a palavra e ancore entrada de elemento e efeito sonoro na palavra certa, não num segundo chutado; confira a transcrição alinhada antes de animar.
- Legenda acompanha a fala palavra por palavra quando pedida, sem cobrir o visual-herói nem sair da área segura da plataforma.
- Trilha discreta por baixo da voz, efeito só onde a cena pede; mix confira ouvindo, não pelo medidor.

## QA antes de mostrar
- Gere uma folha de contato de frames antes do render cheio e cace enquadramento, contraste e cena vazia; depois rascunho, nova folha de contato e abertura em destaque.
- Passe de "olhos frescos": algum frame parece slide? Os primeiros 15s abrem com visual forte que muda a cada 2–3s? Alguma arte parece clip-art genérico? Corrija cada sim e confira de novo.
- Confira o arquivo final: duração, dimensões, fps, loudness e sincronia legenda/voz num trecho conhecido.
- Identidade Zenya por cima de qualquer tema: só DeepPurpura #030316, MagnumPurple #C783FE e branco, slim/clean, respiro, logo oficial em alta, sem preço nem métrica inventada.
- Entregue arquivo, capa e legenda do post para conferência; nunca publique sem aprovação do usuário.

## Limits
- Só método adaptado: não executar `setup.sh`, scripts Python, `npx`/Hyperframes, downloads de modelo (Kokoro/Parakeet/Three.js) nem Blender do original sem decisão expressa do usuário; a implementação local é Remotion/ffmpeg e as skills de motion existentes.
- Modo ilustrado/3D e mídia buscada na web custam tempo e podem custar crédito: apresente o custo antes e só siga com aprovação; mídia de terceiros só com direito de uso claro, inspecionada uma a uma.
- Sem afirmação, número, depoimento ou resultado sem fonte; exemplo ilustrativo se apresenta como ilustrativo.
- Não mexer em projeto de vídeo em produção sem ordem expressa; cada explicativo nasce em pasta própria com roteiro, mídia e renders versionados.
