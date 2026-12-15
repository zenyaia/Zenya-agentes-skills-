# Product Demo Walkthrough

Origem: adaptado em 2026-12-15 a partir da categoria Promo & demos (129 repos) de zhuyansen/awesome-claude-video-skills, commit 7cd96bc332cf78b18fb1153803b81b6765ca61f1, lista sob CC0 1.0. Método reescrito em palavras próprias a partir das descrições inventariadas em `~/workspace/agent-skills-import/src5/awesome-claude-video-skills/`; nenhum repositório listado foi baixado, executado ou copiado.

Use para vídeo que mostra o sistema funcionando de verdade — passo a passo no painel, fluxo entrada → ação → resultado, tutorial curto de funcionalidade. O que acrescenta às skills existentes: `launch_brag_video` faz filme promocional de lançamento e `hyperframes_launch_compositions` decompõe launch film; nenhuma trata a fidelidade da tela real como contrato — cursor, foco na região certa, dado de cliente protegido e retake por passo sem refazer o vídeo inteiro.

## Roteiro de passos antes de gravar
- Escreva o demo como lista de passos executáveis: tela inicial, ação, elemento alvo, resultado visível e frase que a narração diz naquele passo. Passo sem resultado visível corta ou vira card de texto.
- Um objetivo por demo ("agendar pelo WhatsApp e ver no funil"), não tour do sistema inteiro. Comece pelo resultado ou pela dor, depois mostre o caminho mais curto até ele.
- Copy mostrada ao usuário antes de produzir, como em toda peça Zenya; funcionalidade só entra se existe no sistema real, sem preço, métrica, canal ou integração não confirmados.
- Prepare a conta de demonstração antes: registro fictício evidente, nomes e conversas inventados, nada de cliente real. Tela com dado de pessoa entra borrada antes da gravação, não maquiada depois.

## Gravação fiel e legível
- Grave limpo e maior que o destino: janela sem notificação, zoom do navegador ajustado para o texto da interface continuar legível no celular, cursor visível e movimento calmo até o alvo, pausa curta antes do clique para o olho acompanhar.
- Destaque a região da ação com moldura ou escurecimento do entorno em vez de zoom que mexe a tela inteira; letras da interface nunca cortam nem vazam do card. Punch-zoom e tela tremendo estão fora, como no padrão Zenya.
- Corte espera real de carregamento, mas nunca corte a consequência da ação: clicou, o resultado aparece. Se o sistema demorou ou falhou, isso é fato do demo, não se esconde com corte mágico.
- Errou um passo, regrave só aquele passo a partir da mesma tela e do mesmo estado; a lista de passos é o mapa de retake e também a legenda de capítulos quando o demo for longo.

## Montagem e variantes
- Narração ancorada nos passos, não o contrário: cada frase termina quando o resultado está na tela. Sem narração, título curto por passo com palavra-chave em MagnumPurple #C783FE sobre fundo branco slim/clean.
- Identidade Zenya por cima da tela real: DeepPurpura #030316, MagnumPurple #C783FE e branco nos cards e molduras, logo oficial em alta no fechamento, um visual grande por cena e respiro em volta da tela em vez de tela colada na borda.
- Gere a variante do formato pedido a partir dos mesmos passos: 16:9 para apresentação/YouTube, 9:16 com a tela recortada na região da ação para Reels, capa com o resultado visível e CTA COMERCIAL quando for conteúdo de captação.
- Entregue com a lista de passos e o que foi borrado/fictício declarado, para o usuário conferir fidelidade antes de aprovar; nunca publique sem aprovação.

## Limits
- Só método adaptado: não usar CLI, template ou gravador de terceiros da lista; gravação e montagem pelo caminho local (captura própria, Remotion/ffmpeg).
- Demo não vira promessa: não mostrar número, economia ou resultado que a tela não prova, e não encenar funcionalidade que o sistema não tem.
- Credencial, token e dado real nunca aparecem, nem por um frame; confira o contact sheet inteiro antes de entregar.
