# Spoken Take Marker Cutting — corte de gravação falada por marcador

Origem: método adaptado em 2026-12-20 a partir de leitura (somente leitura) de
plasdigital/edicao-video-kit-aluno, repo **sem arquivo de licença** — por isso
nada de texto, código ou asset foi copiado; só a ideia geral do fluxo, reescrita
com as regras da Zenya. Nenhum script do repo foi executado.

Use quando o Sr. Wendell (ou cliente autorizado) gravar falando para a câmera
ou narrando tela e errar no meio: em vez de regravar tudo, ele marca o erro na
própria fala e a edição remove o trecho. Combina com
`aggressive_video_cutting` (pausas/preenchimento), `raw_take_reel_editor`
(escolha da melhor tomada), `speech_transcription_srt` (tempos por palavra) e
`ffmpeg_video_operations` (execução dos cortes).

## Técnica de gravação (ensinar antes, não depois)

- Ao errar, falar uma frase-marcador que nunca apareceria no conteúdo
  (combinar uma só, ex.: repetir uma palavra combinada três vezes), respirar
  e refazer a frase desde o começo do pensamento, não do meio.
- Marcador bom é raro na fala natural, fácil de transcrever e sempre o mesmo;
  trocar de marcador no meio da gravação quebra a busca automática.
- Vale para UGC falado, demo narrada e aula; em peça narrada por voz gerada,
  o roteiro aprovado já evita o erro e esta skill não entra.

## Achar o marcador (não cortar ainda)

1. Transcrever com tempo por palavra (`speech_transcription_srt`, local).
2. Buscar o marcador na transcrição e listar cada ocorrência com o texto em
   volta (antes e depois), sem aplicar corte nenhum nesta etapa.
3. Revisar também ocorrências suspeitas: transcritor quebra palavra repetida,
   funde sílabas e erra nome próprio — marcador dito como conteúdo (explicando
   a técnica) fica no vídeo.
4. Fronteiras do corte, decididas lendo o contexto:
   - **Início** = fim da última palavra boa antes do erro. Usar o início
     dessa palavra come o fim dela.
   - **Fim** = início da primeira palavra boa da retomada. A retomada costuma
     repetir palavras de antes do erro: o corte volta até onde a frase errada
     começou, não só até o marcador — senão sobra metade da frase errada.
5. Registrar os intervalos decididos em JSON simples `[[inicio, fim], ...]`
   em segundos, junto do projeto, para o corte ser reproduzível.

## Pausas: silêncio não é sempre corte

- Medir pausas no áudio (silencedetect calibrado pelo ruído da gravação),
  não só na transcrição. Limiar conservador primeiro; agressivo só com
  amostra aprovada, porque muitos cortes secos seguidos parecem pulos.
- Nunca fundir silêncios próximos com janela larga: a fusão apaga palavra
  curta sem avisar. Janela de fusão pequena (ordem de 0,25 s) é o teto seguro.
- **Gravação de tela:** silêncio pode ser clique, espera de carregamento ou
  leitura da tela. Antes de aparar, cruzar cada pausa com o movimento da tela
  (diferença entre quadros no intervalo): pausa com tela mexendo fica;
  pausa com tela parada e sem fala é candidata a corte. Isso protege demo do
  painel Zenya de perder justamente o clique que a narração anuncia.
- Pausa demonstrativa e respiro de ênfase ficam; ritmo dinâmico não é
  metralhadora.

## Plano aprovado antes do corte

- Mostrar o plano antes de renderizar: quantos trechos saem, quanto tempo
  sai no total, duração final prevista e os segmentos que ficam. Corte errado
  só aparece depois do render — o plano é o gate barato.
- Prévia rápida em resolução menor do vídeo cortado antes do render final
  quando a peça é longa; peça curta pode ir direto com conferência depois.
- Original nunca é alterado nem sobrescrito; cada versão é arquivo novo.

## Executar o corte

- Re-encodar cada trecho mantido para cortar no quadro exato, não no
  keyframe; stream copy só quando o ponto exato não importa (declarar).
- Fade de áudio curtíssimo (ordem de 30 ms) em cada emenda para não estalar.
- Conferir a duração final contra o plano: desvio além de ~0,1 s é defeito
  (render truncado ou intervalo errado), não variação aceitável.
- Duas câmeras/ângulos gravados juntos: mapear qual fonte entra em cada
  intervalo no mesmo plano, normalizando resolução/fps antes de juntar.

## Depois do corte, os tempos mudam

- Legenda, motion e efeito sonoro sobre o vídeo cortado usam transcrição
  nova do cortado, nunca a do original — tempo antigo dessincroniza tudo.
- Rodar a busca do marcador no cortado: tem de dar zero ocorrências.
- Re-transcrever também serve de auditoria: frase repetida, palavra comida e
  marcador sobrevivente aparecem na leitura.

## Regras Zenya

- Fala mantém pronúncia "Zênia" e evita a sigla CRM (dizer "sistema de
  gestão"); marcador não corrige pronúncia — trecho com erro de marca refaz.
- Sem preço, resultado ou canal não confirmado na fala mantida; corte não
  cria promessa que a gravação não fez.
- Som de emenda/efeito discreto e aprovado ouvindo antes de fechar
  (`spoken_video_finishing`); referência é inspiração, nunca cópia.
- Não publicar sem aprovação da versão exata; custo zero e local.

## Limits

- Método adaptado de repo sem licença: nenhuma linha, script ou glossário do
  original entra aqui; implementação é própria com FFmpeg/faster-whisper
  locais já instalados.
- Marcador só funciona se combinado antes da gravação; gravação antiga sem
  marcador volta para `raw_take_reel_editor` (mapa de retomadas).
