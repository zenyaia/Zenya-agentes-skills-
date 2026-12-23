---
name: video_reverse_engineering
description: Engenharia reversa de vídeo de referência — plano a plano, como foi feito (filmado, IA, 3D, código, tela real), camadas de legenda/efeito, som e plano de refazer na identidade Zenya sem copiar.
---

# Video Reverse Engineering

Origem: adaptado em 2026-12-23 de JuneYaooo/rea-video, commit
80deb2b46c09242aa3bf20fcd2ba65beb84c0345, licença Apache 2.0 (NOTICE: Copyright 2026
JuneYaooo). Original baixado para leitura em `~/workspace/agent-skills-import/rea-video/`;
método reescrito em palavras próprias, nenhum código, instalador, template ou asset do
original executado ou copiado. Combina com `hypit_video_direction` (adaptar estrutura),
`reference_motion_profile` (medir movimento), `measured_motion_direction` (julgamento) e
`video_toolkit_triage` (decidir adoção).

Use quando ele mandar um vídeo de referência e perguntar como foi feito, se é IA, que
material usou, ou mandar fazer um assim. Referência é estrutura, nunca cópia: copy,
imagens internas, marca, fala e música mudam sempre.

## Perguntas que a análise responde, plano a plano
1. **Como cada plano nasceu**: filmado, trecho de filme/série, vídeo de IA, avatar
   dirigido por áudio, 3D, animação 2D, stop-motion, código/template, gravação de tela,
   foto com movimento ou quadro parado. Filmado ainda pode ter edição de IA por cima
   (troca de rosto/roupa/fundo, lip-sync, estilo) — registrar separado.
2. **O que foi colado por cima**: legenda frase a frase com tempos, cor, contorno e
   entrada; título e texto de efeito; adesivo/emoji/GIF; picture-in-picture; moldura.
3. **Material real embutido**: tela, foto, print ou trecho que só existe no original e
   precisaria ser regravado/fornecido; diferente de referência visual (produto, logo,
   pessoa) que se prepara para gerar de novo.
4. **Som**: voz humana ou sintetizada; música de biblioteca ou gerada (BPM, trechos);
   efeito sonoro em que segundo e grudado em qual evento da tela; corte no beat ou não.
5. **Se filmado**: enquadramento, posição de câmera, luz (direção, dureza, cor), grade
   de cor e ritmo de corte — o suficiente para refilmar, não só "parece caseiro".
6. **Como refazer**: rota por plano (filmar, gerar, codar, regravar tela), agrupando
   planos do mesmo cenário numa geração/sessão só, com o que precisa ser fornecido.

## Método local, custo zero
- ffprobe primeiro (duração, fps, resolução, áudio); extrair frames por cena e contact
  sheet com nossos meios (ffmpeg/PIL) e olhar de verdade antes de classificar.
- Transcrever com faster-whisper local para tempos de fala; legenda queimada se lê nos
  frames, não se inventa do áudio.
- Cada conclusão com evidência nomeada (deformação, inconsistência, física errada,
  texto tremendo, metadado) e confiança; sem certeza, escrever "a confirmar, tende a X"
  e o que falta para fechar. Estilo sozinho não prova origem: desenho 3D pode ser IA ou
  render. Metadado ausente não prova nada, plataforma apaga.
- Entregar em camadas para não gastar leitura: resumo de uma página (veredito, estrutura,
  o que aproveitar), tabela plano a plano (tempo, origem, camada, som, rota de refazer) e
  só então detalhe do plano pedido. Relatório em arquivo no chat, áudio curto junto.
- Momentos especiais quando pedidos: revelação de truque, virada, clímax e erro de
  continuidade, com frame a frame do instante.

## Refazer na Zenya
- Trocar sujeito não é copiar ação: conferir se a ação cabe no novo sujeito (bolso,
  zíper, peso, material) e adaptar o gesto mantendo a intenção.
- Identidade oficial sempre: DeepPurpura #030316, MagnumPurple #C783FE e branco,
  slim/clean, logo em alta, letras inteiras, legenda "Zenya IA" (fala "Zênia"), sem
  preço/resultado/métrica inventada, exemplos rotulados, CTA de palavra-chave.
- Geração paga, modelo de vídeo, chave ou crédito só com decisão expressa dele sobre
  serviço e orçamento; caminho local e gratuito primeiro. Nunca publicar sem aprovação.

## Limits
- Não instalar nem executar o CLI, plugin ou instalador do original, nem conectar modelo
  de visão pago, sem decisão expressa dele; a análise aqui é com os meios locais e o olhar
  da Muse nos frames.
- Não copiar prompt, texto, música, fonte ou asset da referência para dentro da peça.
- Classificação é leitura de evidência, não perícia: declarar incerteza sempre que o
  frame não fechar a origem.
