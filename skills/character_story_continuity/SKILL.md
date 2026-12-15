# Character Story Continuity

Origem: adaptado em 2026-12-15 a partir das categorias Stories & animation (45 repos) e Avatars (11 repos) de zhuyansen/awesome-claude-video-skills, commit 7cd96bc332cf78b18fb1153803b81b6765ca61f1, lista sob CC0 1.0. Método reescrito em palavras próprias a partir das descrições inventariadas em `~/workspace/agent-skills-import/src5/awesome-claude-video-skills/`; nenhum repositório listado foi baixado, executado ou copiado.

Use quando a peça tem personagem que atravessa cenas — dono de restaurante preocupado e depois calmo, apresentador recorrente, mascote — e ele precisa continuar sendo a mesma pessoa do primeiro ao último frame. O que acrescenta às skills existentes: `hypit_video_direction` clona estrutura de referência e `spoken_video_finishing` cuida de fala e lip-sync; nenhuma mantém ficha de personagem, registro de continuidade e conferência de deriva de identidade entre cenas.

## Ficha do personagem antes da primeira cena
- Feche a ficha por escrito antes de gerar ou fotografar: rosto, idade aparente, cabelo, roupa e cores, acessórios, cenário-base, expressões necessárias (preocupado, neutro, aliviado) e o que nunca muda. Personagem aprovado pelo usuário vira referência travada, não ponto de partida para variar.
- Gere ou selecione a folha de referência uma vez — frente, meio-corpo, expressões — e derive todas as cenas dela. Cena nova nasce da referência, não da cena anterior, para a deriva não acumular.
- Roupa e cenário contam a história: mesma roupa nas cenas do mesmo dia, mudança de roupa só quando a narrativa marca passagem de tempo. Prop que aparece numa cena (celular, avental, cardápio) entra na ficha e volta igual.
- Pessoa real só com autorização clara para imagem e voz; sem autorização, personagem fictício evidente ou foto de banco licenciada, creditada no arquivo de créditos da peça. Clonar voz ou rosto de terceiro sem ordem expressa e autorização está fora.

## Continuidade cena a cena
- Mantenha registro de continuidade junto do roteiro: cena, expressão, roupa, cenário, prop na mão, direção do olhar e luz. Antes de montar, confira o registro contra o storyboard; inconsistência se corrige na geração, não no corte.
- Emoção segue o arco aprovado: dor no começo, virada no meio, alívio no fechamento. Não reutilize a expressão de alívio na cena do problema só porque a imagem ficou bonita.
- Personagem de apoio (clientes, equipe) pode variar entre cenas quando são figurantes; o principal não. Se o apoio roubar identidade do principal, troque o apoio.
- Identidade Zenya em volta do personagem: fundo branco slim/clean, DeepPurpura #030316 e MagnumPurple #C783FE só em detalhe e palavra-chave, logo oficial em alta, um visual grande por cena e letras inteiras nos cards.

## Conferência de deriva
- Monte contact sheet com um frame de cada cena lado a lado e julgue como estranho: é a mesma pessoa, mesma roupa, mesma idade? Frame que destoa volta para regeneração ou troca, mesmo que isolado esteja bom.
- Confira mãos, celular, texto em roupa e fundo gerado com letra inventada; defeito pequeno em tela cheia vira o assunto do comentário.
- Entregue capa com o personagem na expressão do hook e variação na expressão do alívio, para o usuário escolher sem refazer o vídeo; nunca publique sem aprovação.

## Limits
- Só método adaptado: não usar pipeline, modelo ou asset de avatar/história de terceiros da lista; geração paga, crédito ou serviço de avatar só com decisão expressa do usuário sobre serviço e orçamento, opção gratuita e local primeiro.
- Personagem consistente não autoriza promessa: ele encena a dor e a operação, não prova resultado, número ou depoimento que não existe.
- Referência de outro criador é estrutura, nunca o personagem, a fala, a imagem ou a música dele.
