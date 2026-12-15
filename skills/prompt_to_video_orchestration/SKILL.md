# Prompt-to-Video Orchestration

Origem: adaptado em 2026-12-15 de OpenMontageInc/OpenMontage, commit f8caaff, licença AGPL-3.0 (13 pipelines e 158 arquivos de skill inventariados em leitura). Método reescrito em palavras próprias a partir do original em `~/workspace/agent-skills-import/src11/openmontage/`; nenhum código, script ou instalador de terceiros foi executado ou copiado — a AGPL vale para o código deles, aqui entra só o método de orquestração.

Use quando o pedido for "faz um vídeo sobre X" do zero: esta skill é o produtor executivo que roteia cada etapa para as skills locais já existentes, com checkpoint e gate de aprovação entre etapas, em vez de produzir tudo de uma vez sem conferência.

## Pipeline (etapa → quem executa aqui)
1. **Pesquisa/brief** — fato real do sistema Zenya e do nicho; ângulo e dor nomeados. Sem dado inventado: o que não estiver confirmado entra marcado como pendente.
2. **Proposta** — formato, duração, estilo visual (um por peça) e custo estimado (padrão R$ 0 local). **Gate:** em campanha, mostrar copy/roteiro antes de produzir e esperar o "pode".
3. **Roteiro** — frases curtas ancoráveis na fala (`viral_hooks` no hook, `hypit_video_direction` no mapa frase→cena); pronúncia guiada "Zênia", sem sigla CRM na fala.
4. **Plano de cenas/storyboard** — cena por frase com visual que prova a frase (`video_spec_briefing`, `reference_motion_profile` se houver referência).
5. **Assets** — mockup próprio, foto de banco com licença conferida ou ilustração procedural; nunca asset/marca/música de referência.
6. **Narração e legenda** — voz local/aprovada; tempos reais por palavra com faster-whisper (`speech_transcription_srt`, `editor_caption_bridge`).
7. **Animação/edição** — Remotion local (`remotion_video_production`) combinando o estilo da peça (`cinematic_code_motion`, `kinetic_type_motion`, `paper_collage_explainer`, `browser_motion_opener_promo`, `commercial_launch_film`); efeitos sonoros sintetizados no caráter pedido, sem música quando ele mandar tirar.
8. **QA e entrega** — contact sheet conferido (letras inteiras, logo HQ, respiro, safe zone), ffprobe, volume, capa + variações e legenda do post. **Gate:** nada publica sem o "pode publicar" dele.

## Checkpoints
- Ao fim de cada etapa, registrar artefato + decisão em arquivo do projeto (brief, roteiro aprovado, plano de cenas, render, QA) para retomar de onde parou sem refazer o que já foi aprovado.
- Etapa com gate não avança sem aprovação registrada; revisão volta no máximo para a etapa anterior, sem descartar o histórico.
- Custo é linha do checkpoint: qualquer etapa que peça crédito, API paga ou modelo pesado para e pede decisão expressa antes.

## Regras Zenya
- Identidade: DeepPurpura #030316, MagnumPurple #C783FE e branco; slim/clean como padrão, estilo novo só como formato da peça; logo oficial em alta, layouts variando de peça para peça.
- Sistema real, sem preço/setup/resultado/canal/integração não confirmados; CTA de palavra-chave (COMERCIAL) quando for captação.
- Referência é estrutura e ritmo, nunca cópia de fala, imagem, música ou número.

## Limits
- Não instalar o sistema OpenMontage nem rodar scripts/pipelines dele (puxa provedores pagos de vídeo/voz/imagem e dependências GPU); a orquestração aqui roda com as ferramentas locais e custo zero.
- Publicação automática dos pipelines originais fica fora: publicar só com ordem expressa.
