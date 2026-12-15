# Narrated Video Assembly

Origem: adaptado em 2026-12-15 a partir de linyqh/NarratoAI, commit 29a11b6, licença MIT. Original só para leitura em `~/workspace/agent-skills-import/src7/narratoai/`; nada executado ou copiado.

Use para montar vídeo narrado de ponta a ponta a partir de material próprio: roteiro, seleção de trechos que provam cada frase, narração, legenda e montagem. O que acrescenta: `animated_explainer_video` explica conceito e `hypit_video_direction` clona estrutura de referência; nenhuma organiza o pipeline roteiro→trechos→voz→montagem sobre material gravado.

## Pipeline com aprovação por etapa
- Roteiro primeiro, mostrado e aprovado antes de gerar voz ou imagem; cada frase nasce com o trecho/visual que a prova ao lado, sem frase órfã.
- Seleção de trechos por sentido: o visual mostra o que a narração afirma; trecho de banco ou print do sistema com dado de cliente borrado, nunca dado real exposto.
- Narração: voz brasileira, pronúncia guiada "Zênia", sem sigla CRM na fala (dizer "sistema de gestão"), ritmo dinâmico e pausas onde a cena troca. Voz clonada só da própria pessoa com autorização registrada; voz de terceiro nunca sem ordem expressa.
- Montagem ancorada nas pausas reais da narração: corte entra quando a frase entra, legenda karaokê com palavra ativa em MagnumPurple #C783FE, fundo branco slim e clean, logo oficial no fechamento e CTA único.

## Conferência
- Comparar montagem com o roteiro aprovado frase a frase; divergência de sentido reprova, não se corrige no render.
- Áudio conferido: voz na frente, efeito discreto por card, sem sino/botão, sem música competindo; pronúncia e timbre aguardam conferência do usuário quando a voz for gerada.
- Entrega com capa e legenda de post; nada publicado sem aprovação.

## Limits
- Só método adaptado: não instalar a ferramenta original, nem usar LLM/TTS pago ou nuvem de narração sem decisão expressa sobre serviço e orçamento; caminho local custo zero primeiro.
- Nada de "resumo narrado" de filme, série ou vídeo de terceiro como conteúdo da Zenya: material próprio ou com direito de uso, copy original.
- Sem preço, resultado ou canal não confirmado no roteiro, mesmo que o modelo sugira.
