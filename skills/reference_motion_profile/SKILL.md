# Reference Motion Profile

Origem: adaptado em 2026-12-15 de Alan-Lucena/Frameloop, commit 8da6e39, licença MIT. Método reescrito em palavras próprias a partir de leitura do original em `~/workspace/agent-skills-import/src9/Frameloop/`; o servidor MCP, scripts e instaladores de terceiros não foram executados nem copiados. Reforça `hypit_video_direction` (timeline ancorada nas palavras) e `motion_reference_rebuild` (projeto editável) com medição e autocorreção visual.

Use quando o usuário mandar um vídeo de referência e quiser o motion replicado com fidelidade medida — não no chute — e conferido frame a frame contra o original.

## Método
1. Extraia frames densos da referência: detecção de cena + amostragem por intervalo, contact sheets em grade (ex.: 3x3) com timecode em cada frame. ffprobe para fps/duração reais.
2. Monte o perfil de motion por cena: elementos, posição/escala, cores, instante de entrada/saída, curva de easing estimada (overshoot, blur que resolve, recuo em profundidade), transição e o que ancora cada corte — palavra, beat ou ação.
3. Separe estrutura de conteúdo: clona-se movimento e composição; marca, fala, música, pessoa, mascote e números da referência nunca entram. Copy nova aprovada antes de produzir.
4. Reconstrua em Remotion com props de texto/cor/tempo e renderize frames de prévia nos mesmos timecodes do perfil.
5. Compare prévia × referência lado a lado nos mesmos instantes, liste as diferenças que importam para a leitura (timing, easing, hierarquia) e corrija em ciclos curtos até o desvio ficar pequeno — medindo, não opinando.
6. Entregue MP4 + projeto editável + contact sheet comparativo e o perfil de motion salvo, para a próxima peça reaproveitar.

## Regras Zenya
- Identidade própria: DeepPurpura #030316, MagnumPurple #C783FE e branco, fundo branco slim/clean salvo pedido expresso, logo oficial em alta, letras inteiras nos cards.
- Efeito sonoro de referência: copiar caráter, cadência e instantes medidos, sintetizando localmente — nunca extrair a trilha original.
- Sem preço, métrica ou resultado inventado; sem publicar sem aprovação; custo zero com ferramentas locais.

## Limits
- Não rodar o MCP/app de terceiros nem baixar vídeo de terceiro para reuso comercial sem autorização; referência enviada pelo usuário é para estudo de estrutura.
- Fidelidade é de timing/easing/composição medidos, não pixel idêntico de obra alheia; fonte desconhecida, foto e 3D complexo podem não reconstruir — avisar antes.
