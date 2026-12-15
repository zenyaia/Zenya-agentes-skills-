# Video Spec Briefing

Origem: adaptado em 2026-12-15 de feicaiclub/video-spec-builder, commit 9e73275b35e827b8f7af4bca900790909d86e63e, licença MIT. Método reescrito em palavras próprias a partir de leitura do original em `~/workspace/agent-skills-import/src4/video-spec-builder/` (SKILL.md, 8 referências, template e exemplo); nenhum código, componente ou texto de terceiros foi executado ou copiado.

Use antes de produzir, quando o pedido de vídeo ainda está vago ("quero um vídeo bonito do sistema"), para transformar conversa em especificação executável: um `video-spec.md` com base, narrativa, visual, materiais, tabela de cenas, linha do tempo de áudio, referências/contraexemplos e perguntas abertas. O que acrescenta às skills existentes: a etapa de briefing interrogado e o documento-spec versionável — `hypit_video_direction` já tem Brief/Treatment/Timeline para adaptar referência, e `launch_brag_video`/`animated_explainer_video`/`remotion_video_production` executam; nenhuma faz a coleta socrática que impede produzir a peça errada. Em iteração, a mesma spec recebe a mudança com checagem de conflito em vez de recomeçar do zero.

## Coletar sem aceitar adjetivo
- Comece ouvindo o despejo inteiro do usuário e extraia o que já foi dito; pergunte só o que falta, 1–2 perguntas por vez, em linguagem de tela ("a palavra acende conforme fala ou a frase entra inteira?"), nunca em jargão de ferramenta.
- Adjetivo não é decisão: "premium", "tecnológico" e "impactante" viram escolha concreta de cor, ritmo, enquadramento e movimento, com 2–3 opções desenhadas em palavras, consequência de cada uma e uma referência conhecida.
- Feche a base antes de cena: objetivo, público, plataforma e duração, mensagem central única, densidade de informação, tom de voz e familiaridade do público com o tema. Sem base fechada, não avance para storyboard.
- Não invente o que o usuário não disse: inferência entra marcada como pendente de confirmação, e pergunta aberta fica listada na spec em vez de virar chute silencioso.
- Decisão de conteúdo (argumento, público, plataforma) é do usuário; seu trabalho é forçar a decisão a ficar explícita e mostrar o custo de cada caminho.

## Mostrar capacidade pelo efeito, não pelo nome
- Quando o pedido tocar narração, legenda, 3D, ritmo ou transição, apresente o que a tela pode fazer em termos de imagem e sensação, com o custo junto (tempo, crédito, material que falta) — o usuário frequentemente não sabe o que pedir.
- Só ofereça o que o caminho local entrega de verdade: Remotion/ffmpeg locais primeiro, custo zero; geração paga, API ou crédito só entram como opção com decisão expressa do usuário sobre serviço e orçamento.
- Diga plainamente o que não dá para fazer ou o que ficaria ruim, em vez de prometer e degradar na produção.

## Densidade e ritmo por cena
- Cada cena carrega informação nomeável — texto, dado confirmado, gesto visual ou ponto de ritmo. Cena longa sem carga corta; cena curtíssima sem impacto também.
- Quebre roteiro ou argumento até a granularidade de cena: início–fim em segundos, papel na narrativa, visual, texto na tela, fala, som e transição de saída; a soma fecha na duração alvo.
- Ritmo segue plataforma e objetivo, não hábito: defina densidade de cortes e transições na spec e confira o total antes de produzir.
- Inventarie material por tipo — roteiro, áudio, vídeo, imagem, dado, 3D — marcando o que existe, o que será gerado localmente e o que falta buscar; material com dado real de cliente entra borrado ou fictício evidente.

## Visual travado uma vez, spec viva depois
- Tema visual se decide uma vez e trava cor, fonte, peso, raio, espaçamento e linguagem de movimento; depois disso só se ajusta acento, densidade de decoração e lista de componentes permitidos/proibidos, sem reabrir o resto a cada cena.
- Em peça Zenya, o tema já está decidido e não se pergunta de novo: DeepPurpura #030316, MagnumPurple #C783FE e branco, slim/clean, respiro, um visual grande por cena, logo oficial em alta, layouts variando de cena para cena.
- Escreva a spec em seções fixas (base, narrativa, meios de expressão, visual, materiais, cenas, áudio, referências/contraexemplos, perguntas abertas) e rode a checagem de consistência: durações somam, cena referencia material existente, áudio cobre a timeline, nada afirma preço/métrica/resultado sem fonte.
- Mudança pedida depois entra como iteração na mesma spec: detecte conflito com o que já estava fechado, mostre o conflito e atualize o documento; spec aprovada é o contrato da produção e da conferência final.
- Feche entregando a spec para aprovação e só então produza com a skill de execução adequada (`launch_brag_video`, `animated_explainer_video`, `hypit_video_direction`, `remotion_video_production`); nunca publique sem aprovação do usuário.

## Limits
- Só método adaptado: não copiar o catálogo de componentes, os arquivos JSX/CSS nem os presets de tema do original, e não depender de Hyperframes ou de qualquer renderizador de terceiros; a spec é agnóstica e quem executa é o caminho local.
- Interrogar tem limite: usuário que já trouxe copy, referência e formato fechados não precisa de questionário — extraia, confirme em poucas linhas e escreva a spec. Briefing não pode virar fricção nem atrasar peça aprovada.
- Referência é estrutura e sensação, nunca cópia de fala, imagem, música ou número de outro criador.
- Sem preço, métrica, resultado, canal ou integração inventados na spec; o que não está confirmado vira pergunta aberta.
- Não mexer em projeto de vídeo em produção sem ordem expressa; spec nova nasce junto da peça nova, sem reescrever spec de peça em andamento.
