# Relatório — KeyboardSounds Pro (2026-12-15)

Fonte: keyboard-sounds/keyboardsounds-pro, commit bac56ac, licença MIT. Clone raso só para leitura em `~/workspace/agent-skills-import/src12/keyboardsounds-pro/`; nenhum app/instalador executado, nenhum sample de áudio de terceiro copiado.

## O que é o original
App desktop que toca sons personalizáveis de teclado e mouse enquanto a pessoa trabalha: 20 perfis embutidos (13 de teclado, 7 de mouse), perfis próprios importáveis/exportáveis (.wav/.mp3), regras por aplicativo, volume por dispositivo e efeitos de pitch shift, pan e equalizador.

## O que entrou
Skill própria `keyboard_sound_design` em `~/workspace/custom-skills/` (total local: 70), verificada em 1º na busca interna ("som de teclado digitando clique de tecla" e "keyboard sound design typing effect"). Foco: som de tecla realista para efeito digitando/typewriter em vídeo, sem duplicar `kinetic_type_motion` (que cuida da animação do texto):
- Perfis sintetizados localmente: mecânico (thock), laptop, membrana/suave, máquina de escrever e clique de mouse.
- Humanização: pitch ±4–6% e volume ±15% por tecla, intervalo irregular com jitter, pan pela posição da tecla, sons próprios para espaço/Enter/Backspace.
- Sincronia letra a letra no frame exato, só em palavras-chave; mix abaixo da voz (pico −14 a −10 dBFS com narração), sem cama/música quando o pedido é só efeitos.

## Teste local
`~/workspace/agent-skills-import/testes-keyboardsounds/`: script próprio `sintetizar-teclas.py` gerou a palavra "COMERCIAL" digitada nos 4 perfis (mecanico, laptop, membrana, maquina), WAV estéreo 48 kHz, 1,76s cada, pico −12 dB, conferidos com ffprobe. Custo zero.

## Ficou de fora
Instalar/executar o app desktop e seu daemon; importar perfis/samples embutidos ou de terceiros (a licença MIT cobre o código, não necessariamente cada áudio); regras por aplicativo e hotkeys (sem uso em produção de vídeo). Som sintetizado tem caráter de teclado, não é gravação de um modelo real específico.

Subida ao GitHub do usuário fica com o agente principal, junto das outras levas. Nada publicado.
