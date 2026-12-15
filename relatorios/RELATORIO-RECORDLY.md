# Relatório — Recordly incorporado (2026-12-15)

## Fonte
- webadderallorg/Recordly — gravador de tela opinativo para demos e walkthroughs polidos (Mac/Windows/Linux), ~38 mil estrelas na conferência.
- Clone raso/esparso somente para leitura em `~/workspace/agent-skills-import/src14/recordly/` (mídia fora do checkout). README e LICENSE lidos em texto puro.
- Licença: **AGPL-3.0**; uso pessoal gratuito, licença comercial para os downloads oficiais. Por isso nenhum código, preset, fundo ou asset foi copiado — só o método, reescrito.
- Nenhum app, instalador ou script executado. Export/GitHub não tocados (subida fica com o agente principal).

## Inventário do método (README)
- Gravação de tela inteira, janela ou área, com webcam/microfone/áudio do sistema opcionais, contagem regressiva e pausa entre takes; também abre gravação existente no editor.
- Zooms automáticos sugeridos pela atividade do cursor e zooms manuais marcados na gravação; cada zoom é item de timeline editável (início, foco, ampliação, duração).
- Cursor: tamanho ajustável e constante durante o zoom, suavização de tremida, motion blur/balanço/bounce de clique, destaque de clique (ripple, spotlight, burst, anéis) com cor/tamanho/opacidade/duração, loop de cursor para GIF.
- Fundo e moldura: papel de parede, degradê, cor sólida ou imagem própria, padding por lado, cantos arredondados, sombra, crop e troca de proporção (widescreen → vertical); webcam em círculo ou retângulo arredondado, espelhável e reposicionável.
- Timeline: trim, acelerar espera, desacelerar gesto, anotações (texto, setas, imagens), borrão de região, projeto salvo, vários clipes numa timeline.
- Legenda gerada no aparelho com modelo baixado no primeiro uso, editável na timeline; faixas de áudio separadas (microfone × sistema).
- Export MP4 ou GIF (fps, tamanho, loop, otimização), presets de qualidade/resolução ou dimensões customizadas; link de compartilhamento com login e comentários por momento.

## Skill criada
- `polished_screen_demo` em `~/workspace/custom-skills/` — total local: **72 skills**. 1º lugar na busca interna nas consultas em português e inglês.
- Foco: camada de acabamento da demo do painel Zenya — zoom suave ancorado no clique (sugerido pela atividade do cursor, editável na timeline, sem punch-zoom/shake), cursor calmo suavizado com tamanho constante no zoom, destaque de clique discreto em MagnumPurple #C783FE, fundo liso branco slim/clean ou DeepPurpura #030316 com respiro/cantos arredondados/sombra, webcam só quando pedida sem cobrir a ação, corte de espera sem cortar consequência, legenda pelo faster-whisper local, variantes 16:9 e 9:16 da mesma gravação e export MP4 declarado.
- Não duplica `product_demo_walkthrough` (roteiro de passos, fidelidade da tela real, retake por passo); esta skill trata da apresentação da gravação. Dado fictício/borrado e nada publicado sem aprovação, como no padrão Zenya.

## Teste local
- Tela sintética própria de painel (funil com botão "Agendar") em `~/workspace/agent-skills-import/testes-recordly/`: cursor com trajetória suavizada até o botão, zoom 1,0×→1,7× ancorado no clique com easing e tempo de leitura, anel de clique em MagnumPurple, cursor com tamanho compensado no zoom, moldura com sombra sobre fundo branco.
- Saída: `demo-polida-sintetica.mp4` — 960×540, 30 fps, 4,000s, H.264 conferidos com ffprobe; contact sheet de 4 frames conferido visualmente (zoom entra, segura no botão e volta; letras inteiras).

## Ficou de fora
- Instalar/executar o aplicativo, instaladores e scripts originais; copiar código, presets, fundos ou assets (AGPL-3.0 e licença comercial dos downloads oficiais).
- Link de compartilhamento com login/comentários e qualquer serviço na nuvem — publicação só com decisão expressa.
- Modelo de transcrição próprio dele — legenda segue pelo faster-whisper já instalado.
