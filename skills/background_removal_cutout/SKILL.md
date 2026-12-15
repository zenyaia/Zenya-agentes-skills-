# Background Removal Cutout

Origem: adaptado em 2026-12-15 a partir de nadermx/backgroundremover, commit fa48062, licença MIT (modelos u2net baixados na primeira execução têm termos próprios). Original só para leitura em `~/workspace/agent-skills-import/src7/backgroundremover/`; nada executado, instalado ou baixado.

Use para recortar pessoa/produto de imagem ou vídeo e compor sobre o fundo da peça: avatar circular, personagem sobre branco, produto flutuando no card. O que acrescenta: nenhuma skill atual trata recorte com transparência e qualidade de borda.

## Recorte com borda limpa
- Saída com canal alfa (PNG/WebM com transparência) ou fundo substituído direto pelo branco/DeepPurpura #030316 da identidade; recorte sem destino definido não se entrega.
- Borda é o critério: cabelo, óculos e mão segurando objeto conferidos em zoom; alpha matting quando a borda serrilhar, sem comer detalhe nem deixar halo da cor antiga.
- Vídeo: máscara estável entre frames, sem piscar nas bordas; se tremer, tratar como sequência de imagens com suavização temporal ou trocar o plano.
- Composição respeita o slim e clean: um visual grande por card, respiro, sombra suave só para assentar, logo oficial sem recorte improvisado.

## Caminho local e custo
- Primeiro o que já roda aqui sem baixar modelo: chroma/fundo uniforme, máscara manual assistida e composição local. Modelo de segmentação (u2net/rembg e afins) só com decisão do usuário, conferindo licença do modelo e tamanho do download antes.
- Foto de pessoa só com direito de uso; recorte não muda quem a pessoa é nem cria endosso que não existe.

## Limits
- Só método adaptado: não instalar a ferramenta original nem baixar modelo sem decisão expressa; ferramenta paga de remoção de fundo fica fora até o usuário decidir.
- Recorte ruim não se disfarça com blur pesado: se a borda não fecha, troca a foto ou o layout.
- Nada publicado sem aprovação.
