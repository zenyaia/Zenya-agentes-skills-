# Conversational Timeline Editing

Origem: adaptado em 2026-12-15 a partir de 0xsline/OpenChatCut, commit bd3c5f1, licença AGPL-3.0. Original só para leitura em `~/workspace/agent-skills-import/src7/openchatcut/`; nenhum código, instalador ou serviço copiado ou executado. Método reescrito em palavras próprias.

Use quando o pedido for editar conversando: o usuário descreve a mudança ("corta essa pausa", "põe a legenda em cima", "troca a ordem") e a edição acontece numa timeline real e editável, não num render fechado. O que acrescenta: `herk_review_gated_editing` revisa EDL e `reel_talking_head_edit` edita talking-head; nenhuma trata a timeline multi-track como documento vivo que o agente lê, altera por instrução e devolve editável.

## Timeline como documento
- Antes de mexer, leia o estado: trilhas de vídeo/áudio/texto, clipes com entrada/saída, transições, keyframes e legenda vinculada. Mudança pedida vira operação nomeada (cortar, mover, aparar, substituir, retemporizar), nunca "refazer o vídeo".
- Edição por transcrição: palavra é endereço. Cortar frase no texto corta o trecho correspondente no vídeo e na legenda ao mesmo tempo; pausa longa vira candidato a corte, não corte automático sem mostrar.
- Geometria consciente: legenda e grafismo evitam o rosto e a área da interface da plataforma; reframe segue o assunto; overlay pousa no espaço vazio, não sobre a pessoa.
- Toda alteração é reversível e registrada: o que mudou, onde, e como desfazer. Prévia antes de render; render é etapa separada e aprovada.

## Identidade e entrega
- Fundo branco slim e clean, só DeepPurpura #030316, MagnumPurple #C783FE e branco; verde/vermelho só em elemento funcional de ligação. Logo oficial em alta, letras inteiras nos cards, layout variando entre cenas.
- Entregue projeto editável + export quando pedido: MP4 1080x1920 30fps para Reels, legenda lateral do mesmo tempo, capa. Arquivo de projeto guarda a timeline; MP4 sozinho não é entrega editável.
- Local-first: mídia e projeto ficam na máquina; chave de API de geração (imagem, voz, música) só com decisão expressa do usuário e pela página segura, nunca colada no chat.

## Limits
- Só método adaptado: não instalar nem rodar o editor original, MCP ou desktop dele sem decisão expressa; aqui a timeline é descrita e executada com Remotion/ffmpeg locais.
- Geração paga embutida (imagem/vídeo/voz/música por crédito) fica fora até decisão do usuário; caminho custo zero primeiro.
- Não publicar sem aprovação; prévia aprovada não autoriza a peça seguinte.
