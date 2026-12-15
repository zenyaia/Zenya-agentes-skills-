# Three.js 3D Scene

Origem: adaptado em 2026-12-15 de CloudAI-X/threejs-skills, commit 0e18186, licença MIT (13 skills: fundamentals, geometry, materials, lighting, textures, animation, loaders, shaders, postprocessing, interaction, performance, react-three-fiber, asset-pipeline; alvo three.js r186). Método reescrito em palavras próprias a partir de leitura do original em `~/workspace/agent-skills-import/src6/threejs-skills/`; nenhum npx ou pacote de terceiros foi executado ou copiado.

Use para cena 3D no navegador ou para vídeo: logo/objeto girando no centro, luz suave, câmera orbitando, mockup 3D de produto, fundo animado de site/peça — com API atual do three.js, sem padrão obsoleto de versão antiga.

## Método
- Cena mínima correta primeiro: renderer com antialias e pixel ratio limitado, câmera perspectiva, luz ambiente + direcional suave com sombra macia, objeto central com material PBR simples, loop de animação com delta de tempo (não incremento fixo por frame).
- Logo da marca entra como textura em plano/cartão com transparência ou como geometria extrudada simples; nunca redesenhar a logo em 3D torto — usar o arquivo oficial em alta resolução.
- Câmera orbitando: raio e altura constantes, olhar para o centro, velocidade lenta e constante; para vídeo, órbita determinística por tempo (seekável), não dependente do relógio da máquina.
- Performance: poucas luzes com sombra, geometria reaproveitada, textura no tamanho de uso, medir fps antes de enfeitar. Efeito de pós-processamento só se a peça pedir e o custo de frame couber.
- Entrega: página HTML própria conferida por screenshot, ou sequência de frames/vídeo quando for peça de Reels/site. Conferir visualmente: objeto inteiro no quadro, luz sem estourar, fundo limpo.

## Regras Zenya
- Paleta só DeepPurpura #030316, MagnumPurple #C783FE e branco; fundo claro ou dark liso, slim/clean, sem poluição de partículas sem função.
- Logo oficial HQ (`zenya-logo-hq.png`/`zenya-icon-hq.png`), nunca versão pequena/borrada.
- Sem preço/métrica inventada na cena; não publicar sem aprovação; custo zero com biblioteca aberta.

## Limits
- Biblioteca three.js entra por CDN/projeto local conforme o contexto; instalar pacote novo em projeto do usuário segue a regra de apresentar opção gratuita e não gastar sem decisão.
- 3D pesado (modelo grande, shader complexo) pede teste de performance antes de prometer no site/peça final.
