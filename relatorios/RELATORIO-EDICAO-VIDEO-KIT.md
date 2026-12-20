# Relatório — plasdigital/edicao-video-kit-aluno (2026-12-20)

Pedido do Sr. Wendell: baixar as skills e ver como melhorar as nossas.
Método permanente aplicado: clone somente leitura em
`~/workspace/agent-skills-import/src-edicao-video-kit/`, nenhum script/
instalador/npx do repo executado, nenhum código/asset/texto literal copiado,
nenhuma chave usada. O que entrou é método reescrito com regras da Zenya.

## Inventário do kit

- Repo pequeno: 432 KB, 40 arquivos. **Sem arquivo de licença** (sem LICENSE/
  COPYING) — padrão é todos os direitos reservados; por isso só ideia geral
  reescrita, sem reaproveitar texto, script ou glossário.
- **4 skills**, duplicadas idênticas em `.claude/skills/` e `.agents/skills/`:
  1. `preparar-computador` — conferir/instalar Node, FFmpeg, Python,
     faster-whisper, NumPy; instalar skills oficiais do HyperFrames (ou
     Remotion) via npx; render sintético de 3 s; registrar versões; perfil
     de máquina modesta/modo leve; oferta de VPS com link de afiliado.
  2. `transcrever-video` — faster-whisper local com tempo por palavra,
     arquivo de palavras, cache, correção de termos por glossário em duas
     classes (troca/aviso), mostrar antes de aplicar.
  3. `cortar-video` — erros marcados na fala ("erro erro erro"), pausas
     medidas no áudio cruzadas com movimento de tela, plano dry-run aprovado,
     corte no quadro exato com fade de 30 ms nas emendas, receitas FFmpeg
     (mixagem, loudnorm, concat normalizado, duas câmeras).
  4. `conferir-video` — QA do exportado: duração dos streams, quadros nas
     transições em mosaico, loudness, re-transcrever e comparar últimas
     frases, ouvir em fone e alto-falante.
- Scripts (só leitura, não executados): 7 Python (só biblioteca padrão +
  subprocess para FFmpeg/faster-whisper) e 1 Node de diagnóstico; 2 glossários
  TSV (ferramentas de vídeo/automação). Sem API paga no fluxo base; custos
  citados: agente pago (Claude Code/Codex), geração opcional, VPS opcional.
  Modelo pesado opcional: Whisper medium (~1,5 GB) — eles mesmos mandam
  small em CPU.
- Docs: processo em ordem fixa, preferências/feedback por versão exata,
  transições e som sintetizado localmente com contenção, modo leve para
  computador modesto, recursos extras (3D/imagem gerada) opcionais.

## Cruzamento com as nossas (83 skills locais; ~30 de vídeo)

| Item do kit | Classificação | Onde já tínhamos / o que faltava |
|---|---|---|
| Preparar computador/instalar motor via npx | Não se aplica/risco | Ambiente já pronto (FFmpeg 9.1, faster-whisper leve, Remotion/HTML próprios); instalar skill de terceiro via npx viola o método. Aproveitado só: teste sintético curto e registro de versões como hábito (já fazemos) |
| Transcrição local tempo por palavra | Já temos igual/melhor | `speech_transcription_srt` + faster-whisper base instalado e testado; `editor_caption_bridge`, `animated_caption_styles` |
| Glossário troca/aviso, mostrar antes de aplicar | **Novo e útil** | Tínhamos "corrigir nomes da marca" genérico, sem classes nem gate. Entrou em `speech_transcription_srt` |
| Arquivo de palavras + cache por fonte/modelo | Parcial → completado | Tempos por palavra sim; formato simples reutilizável e regra de não re-transcrever fonte igual, não. Entrou em `speech_transcription_srt` |
| Erro marcado na fala + fronteiras do corte | **Novo e útil** | `raw_take_reel_editor` mapeia retomadas, mas não a técnica do marcador combinado nem a regra início=fim da última palavra boa. Virou skill nova `spoken_take_marker_cutting` |
| Pausa × movimento de tela (não cortar clique) | **Novo e útil** | Nenhuma skill cruzava silêncio com movimento de tela; protege demo do painel. Entrou na skill nova |
| Teto de fusão de silêncios (palavra curta some) | Parcial → completado | `aggressive_video_cutting` calibra limiar, sem o teto de fusão. Entrou na skill nova |
| Plano dry-run aprovado + prévia menor | Parcial → completado | Gates de aprovação existiam; plano de corte quantificado antes do render, não. Entrou na skill nova |
| Corte quadro exato, fade 30 ms, duração × plano | Parcial → completado | `ffmpeg_video_operations` tinha reencode × keyframe; fade por emenda e desvio de duração como defeito, não. Entrou na skill nova + FFmpeg |
| Re-transcrever o cortado, marcador = 0 | Parcial → completado | `raw_take_reel_editor` já re-transcrevia p/ auditar; checagem de marcador zero é nova. Entrou na skill nova |
| Conferir exportado (streams, mosaico de transição, loudness, últimas frases) | Parcial → completado | `spoken_video_finishing` conferia assistindo; gate medido com números não existia. Entrou como Export QA gate |
| Loudness -16 LUFS / true peak, mixagem sem abaixar voz, passa-altas | Parcial → completado | `ffmpeg_video_operations` citava loudnorm 2 passadas sem alvo. Entrou com alvo medido |
| Som contido: alternar cenas, 2–3 timbres, mapa de eventos, síntese local | Parcial → completado | Audição/aprovação por efeito já era regra nossa (mais forte); contenção quantificada e mapa em tempo final, não. Entrou em `spoken_video_finishing` |
| Preferências/feedback por versão exata | Parcial → completado | Memória guarda regras permanentes; ledger por peça/versão não existia. Entrou em `spoken_video_finishing` |
| Motion HTML/HyperFrames como motor | Já temos igual/melhor | `html_video_composition`, `remotion_video_production`, `hyperframes_launch_compositions` (método, sem CLI de terceiro) |
| Modo leve computador modesto/VPS afiliado | Não se aplica | Render é aqui na VM; VPS com cupom de afiliado é venda, não método. Ficou fora |
| Recursos extras imagem/3D gerados | Já temos | `threejs_3d_scene`, `background_removal_cutout`, geração só com decisão de gasto |
| Prompts prontos da aula | Não se aplica | Copy de terceiro sem licença; nosso roteamento já combina skills sem prompt colado |

Resumo: 4 skills do kit → **1 skill nova nossa + 3 skills melhoradas**;
nenhuma duplicata criada. Total local: 82 → **83 skills**.

## O que entrou (com regras Zenya por cima)

1. **Nova: `spoken_take_marker_cutting`** — técnica do marcador combinado
   antes de gravar, busca sem cortar, fronteiras corretas, pausa × movimento
   de tela, teto de fusão, plano aprovado, fade nas emendas, re-transcrição
   do cortado com marcador zero. Regras Zenya: pronúncia "Zênia", sem sigla
   CRM falada, sem preço/promessa criada pelo corte, som aprovado ouvindo,
   não publicar sem aprovação da versão exata.
2. **`speech_transcription_srt`** — glossário troca/aviso com mostrar-antes-
   de-aplicar, correção conjunta preservando tempos, semente de termos Zenya,
   arquivo de palavras reutilizável, cache por fonte/modelo, modelo pequeno
   primeiro.
3. **`spoken_video_finishing`** — Export QA gate medido (streams ±0,1 s,
   mosaico ±0,25 s nas transições, -16 LUFS/true peak, re-transcrever e
   comparar últimas frases, relatório medido × só audição), contenção sonora
   com mapa de eventos em tempo final, ledger de preferências por versão.
4. **`ffmpeg_video_operations`** — mixagem com pistas separadas e limitador,
   alvo de loudness medido e re-medido pós-encode, passa-altas de voz,
   concat só com formatos normalizados.

## Teste local (custo zero, material sintético)

- Vídeo sintético 6 s (tom 2 s + silêncio 1 s + tom 3 s, caixa roxa mudando
  de posição): silencedetect achou o silêncio exato 2,000–3,000 s.
- Corte removendo 2–3 s com fade de 30 ms nas emendas: saída 5,000 s em
  vídeo e áudio (desvio zero contra o plano), loudnorm mediu -21,7 LUFS /
  -17,8 dBTP no material sintético (abaixo do alvo, como esperado de tom
  puro — a medição funciona), mosaico de quadros ±0,25 s da emenda gerado.
- Glossário troca/aviso testado com código próprio: "Zenia"→"Zenya" como
  troca herdando o tempo; palavra comum ambígua só como aviso, sem aplicar.
- Busca interna: "cortar erro marcado na fala gravação marcador" retorna
  `spoken_take_marker_cutting` em 1º. Consultas em português para QA/
  glossário ainda não surfam as skills melhoradas (descrições em inglês) —
  anotado no plano abaixo.

## O que ficou fora e por quê

- Scripts, glossários TSV e textos do kit: sem licença, não se copia nem se
  executa; implementação é nossa com FFmpeg/faster-whisper já instalados.
- Instalação via npx das skills do motor e instaladores do computador:
  viola o método permanente e o ambiente já está pronto.
- VPS com link/cupom de afiliado: é oferta comercial de terceiro, não entra.
- Whisper medium/large por padrão: pesado; small/base primeiro, subir só
  com precisão pedindo e decisão do Sr. Wendell.
- Duplicar as 4 skills com os nomes deles: criaria duplicata das nossas;
  entrou só a lacuna real.

## Plano de melhoria contínua da edição

1. **Próxima gravação falada do Sr. Wendell:** combinar o marcador antes de
   gravar e rodar o fluxo novo de ponta a ponta; registrar no ledger o que
   funcionou (primeira prova real, não sintética).
2. **Glossário Zenya vivo:** cada erro real de transcrição (nome, ferramenta,
   termo do painel) vira linha troca/aviso no projeto; revisar a semente após
   3 peças.
3. **QA gate em toda peça:** aplicar streams/mosaico/loudness/re-transcrição
   no próximo Reels e anotar os números no relatório da peça; alvo -16 LUFS
   confirmado ouvindo no celular antes de virar padrão fechado.
4. **Busca interna em português:** acrescentar palavras-chave PT nas
   descrições das skills de vídeo mais usadas para a busca achar pelo termo
   que o Sr. Wendell usa.
5. **Pausa × tela na demo do painel:** testar o cruzamento numa gravação real
   de tela do sistema antes de usar em peça de cliente.

## GitHub

- Conferido em 2026-12-20: `zenyaia/Zenya-agentes-skills-` head
  `55a502fdf7d3e3beb6b29d4e4583b123202592c4` (15/12), **78 skills** remotas.
- Local: **83 skills**. Só-local além desta leva: 4 skills de aprendizado
  anterior (`advertising_policy_limited_diagnosis`,
  `evaluate_marketing_tool_against_incumbent`,
  `meta_ads_measurement_draft_setup`, `social_visibility_engagement`) —
  fora do pacote desta leva para não misturar decisões.
- Pacote desta leva montado em
  `~/workspace/agent-skills-import/pacote-github-edicao-video-kit/`:
  `skills/spoken_take_marker_cutting/SKILL.md` (nova),
  `skills/speech_transcription_srt/SKILL.md`,
  `skills/spoken_video_finishing/SKILL.md`,
  `skills/ffmpeg_video_operations/SKILL.md` (melhoradas) e
  `relatorios/RELATORIO-EDICAO-VIDEO-KIT.md`. Sem originais, sem segredos,
  sem `.write-lock`.
