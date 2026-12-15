# Caption Localization Delivery

Origem: adaptado em 2026-12-15 a partir da categoria Editing (76 repos, incluindo itens de legenda) de zhuyansen/awesome-claude-video-skills, commit 7cd96bc332cf78b18fb1153803b81b6765ca61f1, lista sob CC0 1.0. Método reescrito em palavras próprias a partir das descrições inventariadas em `~/workspace/agent-skills-import/src5/awesome-claude-video-skills/`; nenhum repositório listado foi baixado, executado ou copiado.

Use para entregar legenda como arquivo e como acessibilidade, não só como enfeite queimado: SRT/VTT sincronizado, versão localizada (PT-BR, PT-PT, ES quando o público pedir), leitura confortável no celular e pacote de entrega por plataforma. O que acrescenta às skills existentes: `reel_talking_head_edit`, `short_clip_reframing` e `vertical_video_editing` queimam karaokê palavra por palavra; nenhuma entrega legenda lateral, tradução com tempo de leitura ou conferência de acessibilidade.

## Legenda lateral a partir da fala real
- Transcreva ou parta do roteiro aprovado e ancore cada bloco nas pausas reais da narração; bloco entra quando a frase começa e sai quando ela termina, sem adiantar a piada nem atrasar o CTA.
- Quebre por sentido, não por contagem cega: até duas linhas curtas por bloco, quebra onde a fala respira, nome próprio e palavra-chave inteiros na mesma linha. Velocidade de leitura confortável manda: se não dá para ler em voz alta no tempo do bloco, o bloco divide.
- Entregue SRT para plataforma que aceita arquivo e VTT para web, gerados da mesma fonte de tempos; versão queimada, quando pedida, sai dos mesmos blocos para nunca divergir da lateral.
- Som relevante fora da fala entra descrito entre colchetes só quando muda o entendimento; efeito decorativo não vira legenda.

## Localização sem perder a peça
- Traduza sentido e ritmo, não palavra por palavra: hook continua hook, CTA continua ação única, termo do sistema fica consistente com o glossário da peça (atendimento, funil, agendamento) em todas as versões.
- PT-PT não é PT-BR com sotaque trocado no texto: ajuste vocabulário e construção quando a versão for para Portugal, e declare a variante no nome do arquivo.
- Reajuste os tempos depois de traduzir: frase mais longa pede bloco mais longo ou divisão nova; nunca aperte a fonte até ilegível para caber tradução.
- Preço, métrica, canal e resultado não nascem na tradução: o que não está confirmado na versão original não aparece em nenhuma localizada.

## Entrega e conferência
- Pacote por destino: vídeo, capa, legenda lateral por idioma, legenda de post e créditos de foto/música quando houver. Nome de arquivo diz peça, formato e idioma, sem depender de memória.
- Confira no celular ou em still com as faixas da plataforma marcadas: legenda fora da área de nome, botões e descrição; contraste sobre fundo branco e sobre foto; palavra ativa em MagnumPurple #C783FE quando houver karaokê, sem cor fora da identidade DeepPurpura #030316/MagnumPurple/branco.
- Rode a checagem mecânica antes de entregar: tempos crescentes sem sobreposição, nenhum bloco vazio, duração da legenda fechando com a do vídeo, arquivo abrindo como texto válido. Erro mecânico não chega ao usuário.
- Nunca publique nem suba legenda para plataforma sem aprovação do usuário; entrega é pacote conferido, publicação é ordem separada.

## Limits
- Só método adaptado: não usar serviço de transcrição, tradução ou legenda de terceiros da lista; ferramenta paga, chave ou crédito só com decisão expressa do usuário, caminho local e custo zero primeiro.
- Legenda automática sem revisão não entrega: nome da marca se escreve Zenya IA, pronúncia guiada continua "Zênia" na fala, e erro de transcrição em palavra-chave reprova o pacote.
- Acessibilidade não é promessa de conformidade formal: entregue leitura confortável e arquivo correto, sem afirmar selo ou norma não auditada.
