# Authorized Video Download

Origem: adaptado em 2026-12-15 de yt-dlp/yt-dlp, commit 484e9d2, licença Unlicense (domínio público). Método reescrito em palavras próprias a partir de leitura do original em `~/workspace/agent-skills-import/src6/yt-dlp/`. Ferramenta instalada localmente em venv próprio: `~/workspace/tools/yt-dlp/bin/yt-dlp` (versão conferida na instalação); nenhum vídeo foi baixado na incorporação.

Use somente para baixar vídeo que o usuário tem direito de baixar: conteúdo próprio, material com licença que permite, ou referência que ele enviou para estudo interno. Respeitar termos da plataforma e direitos de quem fez o vídeo.

## Método
- Antes de baixar, confirme: link exato, direito/autorização, formato e resolução pedidos (ex.: MP4 até 1080p), pasta de destino e nome do arquivo. Link placeholder ou ambíguo não baixa nada — perguntar.
- Prefira MP4 H.264+AAC para compatibilidade; quando a fonte só oferece vídeo e áudio separados, a junção usa FFmpeg local já instalado.
- Baixe a menor resolução que atende ao uso: referência de motion não precisa de 4K; arquivo gigante sem motivo é desperdício.
- Legenda/metadados só quando pedidos e disponíveis na fonte; não inventar legenda que a fonte não tem.
- Depois do download, confira com ffprobe (duração, resolução, codecs, tamanho) e reporte caminho final. Falhou, reporte o erro real da ferramenta sem tentar contornar bloqueio.

## Regras
- Nunca baixar para republicar obra de terceiro como própria, remover marca d'água, burlar paywall, login, DRM ou restrição geográfica. Pedido assim é recusado com alternativa legítima (link oficial, embed, material próprio).
- Credencial de plataforma nunca entra no chat; se o conteúdo exige login do usuário, ele baixa ou autoriza pelo caminho oficial.
- Arquivo baixado para referência segue a regra da casa: estudar estrutura/motion, trocar marca, fala, música e números, creditar ao citar.

## Limits
- A ferramenta muda rápido porque as plataformas mudam: erro de extrator se resolve atualizando o venv, não com gambiarra nem com outro baixador duvidoso.
- Atualização do venv é manutenção local gratuita; qualquer serviço pago de download fica fora sem decisão do usuário.
