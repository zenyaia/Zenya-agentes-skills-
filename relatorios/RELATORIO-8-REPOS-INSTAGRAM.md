# Relatório — 8 repositórios do carrossel do Instagram (@gut1n)

Data: 2026-12-15. Método permanente: originais só para leitura em `~/workspace/agent-skills-import/src7/` (clone raso/esparso), nenhum script, instalador, npx ou modelo pesado executado/baixado, reescrita como skill adaptada própria em `~/workspace/custom-skills/` com as regras da Zenya por cima (#030316/#C783FE/branco, slim/clean, sistema real, sem preço/resultado inventado, custo zero, gasto só com decisão do usuário). Nada publicado. Subida ao GitHub fica para o agente principal.

## Já tínhamos (não duplicado)

- **Herk Edit Kit** (nateherkai/herk-edit-kit) — já incorporado como `herk_review_gated_editing` na leva de motion. É o 8º item do post.

## Incorporados — 7 skills novas (total local: 60)

| Fonte | Commit | Licença | Skill criada | O que acrescenta |
|---|---|---|---|---|
| 0xsline/OpenChatCut | bd3c5f1 | AGPL-3.0 | `conversational_timeline_editing` | Editar conversando numa timeline multi-track real e editável, edição por transcrição, legenda que evita rosto/interface, operações reversíveis |
| zhouxiaoka/autoclip | a25bc27 | MIT | `ready_to_post_clip_packaging` | Corte escolhido vira pacote pronto: capa + variações, título, legenda de post, CTA e fila/calendário (não duplica `shorts_extraction`, que pontua/extrai) |
| tmoroney/auto-subs | 849bb38 | MIT | `editor_caption_bridge` | Legenda automática local com diarização e estilo por locutor, ponte Resolve/Premiere/AE e SRT/VTT/JSON por palavra (não duplica `speech_transcription_srt` nem `caption_localization_delivery`) |
| octimot/StoryToolkitAI | 91ab42b | GPL-3.0 | `searchable_footage_archive` | Acervo de gravações pesquisável por sentido, com transcrição, locutores, cenas e seleção exportável (EDL/XML/lista de trechos) |
| linyqh/NarratoAI | 29a11b6 | MIT | `narrated_video_assembly` | Pipeline roteiro aprovado → trechos que provam cada frase → narração brasileira → montagem ancorada nas pausas |
| nadermx/backgroundremover | fa48062 | MIT (modelos u2net com termos próprios) | `background_removal_cutout` | Recorte com alfa e borda limpa para compor sobre fundo da marca, caminho local sem baixar modelo primeiro |
| bytedance/LatentSync | a229c39 | Apache-2.0 no código; pesos com termos próprios | `lipsync_dubbing_workflow` | Só método/fluxo: requisitos GPU/VRAM, consentimento de imagem/voz, preparação e QA frame a frame da boca. Nenhum modelo baixado |

## Verificação e testes

- As 7 skills aparecem em 1º lugar na busca interna (`muse.skill_search`) nas consultas dos seus temas.
- Testes locais em `~/workspace/agent-skills-import/testes-8-repos/`, só com ferramentas próprias e material sintético: EDL de timeline multi-track + prévia renderizada com ffmpeg (540x960, 30fps, 3,0s), pacote de corte com capas/título/CTA/horário, legenda SRT+VTT com locutores + tempos por palavra em JSON, índice de acervo com busca por termo retornando o trecho certo, plano de narração frase→visual, recorte chroma sintético com alfa conferido (fundo transparente, sujeito opaco) e pré-voo de lip-sync parando na preparação sem GPU/modelo.

## Ficou de fora, aguardando decisão do usuário

- Instalar/rodar qualquer ferramenta original (editor OpenChatCut e seu MCP/desktop, app AutoClip, app AutoSubs, StoryToolkitAI, NarratoAI, BackgroundRemover) e os instaladores/npx deles.
- Modelos pesados: pesos do LatentSync (GPU com VRAM alta; treino documentado em 20–30 GB), modelos u2net do BackgroundRemover, modelos de transcrição grandes do AutoSubs/StoryToolkitAI.
- Serviços pagos/nuvem embutidos: geração de imagem/vídeo/voz/música por crédito no OpenChatCut, LLM/TTS pagos no NarratoAI e StoryToolkitAI, clipping pago.
- Licenças: AGPL-3.0 (OpenChatCut) e GPL-3.0 (StoryToolkitAI) valem para o código deles — por isso só método reescrito, nenhum código copiado; pesos de modelo (LatentSync, u2net) pedem conferência de termos antes de qualquer uso comercial.
- Lip-sync e voz clonada só com autorização registrada da pessoa; nunca fala nova na boca de terceiro sem consentimento.
