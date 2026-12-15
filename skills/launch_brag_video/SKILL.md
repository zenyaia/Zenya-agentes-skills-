# Launch Brag Video

Origem: adaptado em 2026-12-15 de latent-spaces/brag, commit 06379432a9243c951dfcc051153be18d2d261044, licença MIT (música empacotada CC BY 4.0 e SFX CC0 no original, não copiados). Método reescrito em palavras próprias a partir de leitura do original em `~/workspace/agent-skills-import/src4/brag/`; nenhum script, instalador ou asset de terceiros foi executado ou copiado.

Use para transformar um produto, site ou funcionalidade real num vídeo curto de lançamento (15–25s) que mostra a coisa funcionando, com capa e legenda de compartilhamento. O que acrescenta às skills existentes: o fluxo completo "inspecionar a fonte → ângulo → storyboard por batidas → poster assado no frame 0 → share copy", que `remotion_video_production` (render), `viral_hooks` (abertura), `hypit_video_direction` (clonar estrutura de referência) e `vertical_video_editing` (edição 9:16) não cobrem como unidade.

## Inspecionar antes de inventar
- Parta da fonte real: código, site publicado, telas do painel ou copy oficial. Extraia o que é, para quem é, o que muda para essa pessoa, o fluxo entrada → ação → resultado e a identidade visual verdadeira.
- Nunca leve segredo, token, dado real de cliente, nome, e-mail ou conversa verdadeira para o plano ou para o vídeo; tela com dado de pessoa entra borrada ou com registro fictício evidente.
- Responda por escrito, antes do storyboard: uma frase do que é, público, diferencial comprovável, momento mais forte para mostrar, gancho visual, tom e legenda de uma linha. Se alguma resposta depender de métrica, preço ou resultado não confirmado, corte a afirmação em vez de enfeitar.

## Planejar em batidas
- Escreva um plano curto com ângulo, gancho dos 2–3s iniciais, revelação, 2–3 destaques afiados e fechamento com CTA; some as durações das cenas e feche no alvo (15–25s, ou o que o usuário pediu) antes de produzir.
- Mostre o produto em uso em pelo menos uma cena — interface, fluxo ou copy reais — nunca preenchimento abstrato nem linguagem genérica de SaaS.
- Ritmo vem de corte e movimento, não de texto piscando: cada linha legível fica assentada tempo de leitura (cerca de 0,3s por palavra) e inteira dentro do card.
- Tom é direção criativa, não enfeite: escolha um registro (limpo/polido, seco, cinematográfico, card de loja de app) e deixe ele mandar em ritmo, tipografia e transição; direção livre do usuário refina o preset, nunca o contrário.
- Em vertical, mantenha texto legível fora das faixas onde a plataforma desenha nome, legenda e botões; confira um still com as faixas marcadas antes do render cheio.
- Música e efeitos nascem juntos: cortes pousam numa grade de batidas escolhida no plano, efeitos discretos no mesmo clima da trilha, sem sino nem botão chamando atenção para si.

## Produzir local e conferir
- Implemente com o que já existe aqui: `remotion_video_production` para composição programática, `motion_design_lottie`/`gsap_web_animation` para timing e easing, ffmpeg local para montagem e áudio. Custo zero local primeiro; Hyperframes, Kokoro ou qualquer serviço/ferramenta nova só com decisão expressa do usuário sobre ferramenta e orçamento.
- Identidade Zenya por cima de qualquer preset: só DeepPurpura #030316, MagnumPurple #C783FE e branco, pegada slim/clean, respiro, um visual grande por cena, roxo em detalhe/palavra-chave, logo oficial em alta resolução, layouts diferentes de cena para cena.
- Antes do render cheio, olhe stills de cada cena e dos meios de transição (nos instantes reais da timeline, não a olho) e corrija vazamento de letra, colisão e contraste baixo; crossfade entre dois layouts cheios vira exposição dupla suja — escalone saída e entrada.
- Depois do render, confira o arquivo, não só os frames: duração, dimensões, fps, contagem de frames e um frame em tempo conhecido mostrando o que o plano manda.

## Entregar
- Escolha o frame assentado mais forte como capa e, quando fizer sentido para a plataforma, asse essa capa como frame 0 substituindo o frame existente (sem somar duração nem dessincronizar o áudio).
- Entregue vídeo, capa e legenda pronta para postar no tom da peça, com CTA de palavra-chave quando for conteúdo Zenya; diga em uma frase qual foi o ângulo e ofereça refazer uma cena ou trocar o tom.
- Nunca publique sem aprovação do usuário; peça pronta é entrega para conferência, não publicação.

## Limits
- Só método adaptado: não executar scripts, `npx`, instaladores nem o fluxo Hyperframes do original, e não copiar música, SFX ou exemplos empacotados; trilha entra só com direito de uso claro e, se for CC BY, com crédito.
- Narração é opcional e só quando pedida; voz paga, créditos ou API só com decisão expressa do usuário. Em vídeo falado Zenya, pronúncia "Zênia" e nada da sigla CRM na fala.
- Sem preço, métrica, resultado, canal ou integração inventados; afirmação sem fonte real sai do roteiro.
- Não mexer em projeto de vídeo em produção sem ordem expressa; cada peça nova nasce em pasta própria, com saída versionada para não sobrescrever versão aprovada.
