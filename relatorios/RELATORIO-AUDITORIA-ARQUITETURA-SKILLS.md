# Auditoria de Arquitetura das Skills — Fase 1 (Diagnóstico)

Data: 2026-12-15. Escopo: diagnóstico apenas. Nenhuma skill foi modificada, nada foi instalado/executado de terceiro e nada foi subido ao GitHub nesta fase.

## 1. Referência: oh-my-claudecode (yeachan-heo/oh-my-claudecode)

Clone raso somente leitura em `src-omc/omc/` (não executado). Licença: **MIT** (Copyright 2025 Yeachan Heo), conferida no arquivo LICENSE.

O que o projeto é: camada de orquestração multiagente **para o Claude Code** — plugin com agentes especializados (o README fala em 32), modos de execução (Team como pipeline `plan → prd → exec → verify → fix`, Autopilot, Ultrawork/paralelismo, Ralph persistente com loops verify/fix, Pipeline sequencial), delegação automática, roteamento de modelos por complexidade, skills reutilizáveis com gatilhos e auto-injeção quando relevantes, aprendizado de skills a partir de sessões (`/skillify`), HUD de visibilidade e analytics de custo.

### Conceitos aproveitáveis (adaptados, não copiados)
- **Pipeline com verificação**: planejar → executar → verificar → corrigir em loop, com evidência antes de declarar conclusão. Aqui isso vira protocolo de entrega, não software.
- **Papéis especializados como prompts de delegação**: orquestrador/pesquisador/arquiteto/executor/analista/auditor mapeados para os subagentes que já existem aqui, com brief padronizado por papel.
- **Skills com gatilhos explícitos e descoberta automática**: cada skill declarando quando entra, entradas, processo, QA e limites — hoje isso é irregular (ver §3).
- **Execução persistente com critério de parada**: não desistir na primeira falha, mas também não repetir sem evidência nova; loop verify/fix com teto.
- **Aprendizado controlado**: extrair padrão recorrente validado para skill/memória, com revisão e versionamento — nunca automático sem validação.
- **Custo/contexto**: carregar só a skill pertinente, delegar o pesado, resumir estruturado.

### O que NÃO copiar
- Instalação/plugin/marketplace do Claude Code, comandos `/team`, `/omc-setup`, magic keywords, HUD/statusline, workers tmux com CLIs externas (codex/gemini), roteamento Haiku/Opus e analytics de tokens: dependem do Claude Code e não existem neste ambiente.
- Os 32 agentes: especialização em excesso para a operação Zenya; aqui subagentes genéricos com brief de papel resolvem.
- Auto-aprendizado automático sem validação: conflita com a regra de não transformar histórico em conhecimento comprovado e com o controle de versão no GitHub do usuário.
- Nenhum código, prompt ou asset do projeto deve ser copiado; só o método, reescrito (padrão permanente das levas anteriores), com atribuição MIT se algum trecho adaptado for distribuído.

## 2. Estado atual auditado

### 2.1 Inventário (contado em 2026-12-15)
- **74 skills custom** em `~/workspace/custom-skills/`, todas com `SKILL.md`.
- **17 relatórios** de leva em `~/workspace/agent-skills-import/RELATORIO-*.md`.
- Export GitHub sincronizado em contagem: 74 skills + 17 relatórios (`zenya-agent-skills-export/`), repo `zenyaia/Zenya-agentes-skills-`.

Por categoria:
| Categoria | Qtd | Exemplos |
|---|---:|---|
| Vídeo/motion/edição/áudio | 52 | hypit, remotion, vertical_video_editing, animated_caption_styles, keyboard_sound_design, prompt_to_video_orchestration |
| Design/web/documentos | 15 | branded_carousel_design, design_reference_libraries, frontend_visual_design, gsap, ui_ux, pptx, static_site |
| Marketing/prospecção/operação comercial | 5 | marketing_growth_playbook, google_maps_lead_mining, cnpj_public_data_prospecting, cold_prospecting_guardrails, ai_sdr_audio_funnel |
| Estilo de resposta | 2 | caveman_concise_style, focus_friendly_answers |

Leitura: a biblioteca é **70% vídeo**. A operação comercial (prospecção, CRM, atendimento, site, Ads, conteúdo estático) tem poucas skills dedicadas e depende mais de memória + instruções do chat. Isso explica parte do retrabalho: vídeo tem método; o resto tem contexto.

### 2.2 Estrutura dos SKILL.md (medição automática nas 74)
- Tamanho: mediana 29 linhas (mín. 16, máx. 87). Skills enxutas — bom para contexto, mas parte da brevidade é ausência de contrato.
- Frontmatter `name/description`: só **4/74** (as demais dependem do título + descrição externa da busca).
- Seção explícita de gatilho/quando usar: **17/74**.
- Entradas/pré-requisitos explícitos: **17/74**.
- Processo/passos nomeados: **17/74** (muitas descrevem método sem nomear etapas).
- QA/verificação/critérios: **26/74**.
- Limites/não usar: **27/74** como seção nomeada (o heading "Limits" aparece em 47, mas nem sempre com conteúdo de limite real).
- Tratamento de erro/fallback: **18/74**.
- Regras Zenya citadas: **43/74** — ou seja, 31 skills não carregam as proteções da marca/operação no próprio texto e dependem de memória externa.

Conclusão: não há um **contrato padrão de skill**. As mais novas e as aprendidas do uso real (branded_carousel_design 87 linhas, spoken_video_finishing 83, ai_sdr_audio_funnel 69, static_site 67, cold_prospecting_guardrails 61) são as mais completas — prova de que skill nascida de fricção real funciona melhor que skill importada em leva.

### 2.3 Sobreposições reais (pares/grupos)
Não são duplicatas para apagar; são fronteiras não declaradas, que fazem a busca devolver várias candidatas e a escolha depender do humor do momento:
- Legenda: `animated_caption_styles` × `editor_caption_bridge` × `caption_localization_delivery` × `speech_transcription_srt` (4 skills, fronteira transcrever/estilizar/localizar/entregar não escrita num lugar só).
- Corte/clipe: `aggressive_video_cutting` × `raw_take_reel_editor` × `shorts_extraction` × `short_clip_reframing` × `ready_to_post_clip_packaging` × `reel_talking_head_edit`.
- Motion por código: `remotion_video_production` × `html_video_composition` × `hyperframes_launch_compositions` × `browser_motion_opener_promo` × `code_animation_style_pack` × `kinetic_type_motion` × `cinematic_code_motion` × `branded_motion_graphics_pack`.
- Referência→reconstrução: `hypit_video_direction` × `motion_reference_rebuild` × `reference_motion_profile` × `measured_motion_direction`.
- Explainer: `animated_explainer_video` × `paper_collage_explainer` × `visual_html_explainer` × `anatomy_isometric_explainer`.
- YouTube: `youtube_channel_agent` × `youtube_strategy_system`.
- Demo de tela: `product_demo_walkthrough` × `polished_screen_demo` (esta já declara que não duplica a outra — modelo a seguir).
- Orquestração de vídeo: `prompt_to_video_orchestration` × `herk_review_gated_editing` × `video_spec_briefing`.

### 2.4 Lacunas para a operação Zenya
1. **Orquestração geral** (não só de vídeo): interpretar → classificar simples/complexo → escolher skills → delegar → verificar → consolidar. Hoje vive implícito no agente principal.
2. **Verificação/auditoria de entrega**: checklist com evidência por tipo de tarefa (arte, vídeo, prospecção, site, Ads). Hoje cada skill tem seu QA parcial; não há gate único antes de apresentar como pronto.
3. **Aprendizado controlado**: correções do usuário viram memória, mas nem sempre viram regra na skill certa (ex.: som de vídeo aprovado ouvindo antes; transição lenta; sem linha luminosa — aprendidos no Reels v9–v19, ainda não consolidados numa skill de acabamento sonoro/visual única).
4. **Operação comercial**: prospecção tem guardrails, mas falta skill de cadência/follow-up, qualificação de lead, apresentação comercial e leitura de métricas (Ads/GA4/Instagram) com regra de não inventar número.
5. **Publicação e monitoramento**: publicar, conferir ao vivo, acompanhar comentários COMERCIAL — hoje é procedimento de chat, não skill.
6. **Índice/roteador de skills**: um mapa "pedido → skill primária + apoio + o que não usar" para descoberta determinística, em vez de depender só da busca por palavra-chave.

### 2.5 Ferramentas e integrações disponíveis (conferido)
- Locais: FFmpeg/ffprobe 8.1.2, Node, Remotion por projeto, faster-whisper leve (venv, modelo base), yt-dlp (venv, só conteúdo autorizado).
- Conectores: Instagram/Messages, GitHub, Google Drive/Sheets/Docs/Forms, Gmail/Calendar, Figma, Adobe, Meta Ads, Ryze AI, Places, entre outros.
- Runtime: subagentes paralelos, memória persistente, crons, hooks, workflows, busca interna de skills.
- Limites reais: After Effects/Blender/Whisper completo não rodam aqui; geração paga (KairoGen etc.) só com decisão do usuário; publicação e envios têm tetos e aprovações.

### 2.6 Qualidade observada (evidência)
- Reels Ligações v9→v19: 11 versões, maioria por acabamento (som de transição, teclado, linha luminosa, velocidade) — fricção de **gate de conferência antes da entrega** e de preferência sonora não registrada em skill. A correção "ouvir o som isolado antes de fechar" nasceu disso.
- Artes: correções repetidas de layout repetido/letras vazando/logo — parcialmente resolvidas pela skill aprendida `branded_carousel_design`.
- Prospecção: teto estourado pela automação da conta e opt-out furado — resolvido em regra, falta skill de cadência com contagem do total.
- Site/Ads: conferência ao vivo após "fiz/pronto" é o que separa entregue de presumido.

## 3. Diagnóstico priorizado (impacto × esforço)

| # | Problema | Impacto | Esforço |
|---|---|---|---|
| 1 | Sem contrato padrão de skill (gatilho/entradas/QA/limites irregulares) | Alto — escolha e execução inconsistentes | Médio (template + retrofit nas 15 mais usadas) |
| 2 | Sem gate único de verificação com evidência antes de "pronto" | Alto — retrabalho v9–v19 | Baixo (skill nova + checklist) |
| 3 | Fronteiras entre skills de vídeo não declaradas | Médio — busca ambígua, combinação errada | Baixo (mapa roteador) |
| 4 | Aprendizado não consolida na skill certa | Alto — usuário repete correção | Baixo (protocolo pós-correção) |
| 5 | Biblioteca 70% vídeo; operação comercial sub-representada | Médio | Médio (3–4 skills novas) |
| 6 | Regras Zenya ausentes em 31 skills | Médio — risco de promessa/preço/canal inventado | Baixo (bloco padrão) |
| 7 | Sem classificação simples/complexo explícita | Médio — cerimônia demais ou de menos | Baixo (na skill orquestradora) |

## 4. Arquitetura recomendada (sem agente desnecessário)

Nada de 32 agentes. Os seis papéis do pedido mapeiam para o que já existe:

- **Orquestrador** = agente principal + nova skill `task_orchestration_routing` (classifica simples/complexo, escolhe skill primária/apoio, decide delegar ou fazer direto, consolida).
- **Pesquisador** = subagente com brief de pesquisa (fontes, evidência, o que não foi confirmado) usando skills existentes.
- **Arquiteto** = subagente de planejamento para tarefa complexa/nova (dependências, ordem, riscos) — só quando a complexidade pede.
- **Executor** = subagente de produção com skill da área e brief fechado (entradas, regras Zenya, formato de entrega).
- **Analista** = subagente de leitura de resultado/métricas, sem inventar número.
- **Auditor** = nova skill `delivery_verification_gate` aplicada por subagente separado ou pelo principal antes de apresentar: objetivo, requisitos, evidência (arquivo/link/número conferido), pendências declaradas.

Fluxo simples: responder/fazer direto, sem delegar. Fluxo complexo: interpretar → resultado esperado → contexto → dividir → skills → delegar em paralelo o independente → verificar cada entrega → corrigir → consolidar. Persistência: loop verificar/corrigir com teto de tentativas e escalada ao usuário quando a evidência não fecha.

Aprendizado controlado: correção do usuário → registrar em memória → se recorrente ou regra permanente, atualizar a skill dona do tema → testar numa peça → subir ao GitHub dele (versionamento já existente). Nunca auto-editar skill sem esse caminho.

Contexto/custo: carregar skill primária + no máximo 2 de apoio; brief de delegação autossuficiente; resumo estruturado entre etapas; não reler relatório inteiro quando o índice basta.

## 5. Plano incremental proposto (nada executado nesta fase)

**Fase 2A — Contrato e roteador (baixo risco)**
- Criar template padrão de skill (nome, objetivo, gatilhos, entradas, processo, ferramentas, regras, QA, erros, limites).
- Criar `task_orchestration_routing` (mapa pedido→skills, simples×complexo, papéis de delegação).
- Criar `delivery_verification_gate` (checklist com evidência por tipo de entrega).
- Benefício: escolha consistente e menos retrabalho de acabamento.

**Fase 2B — Retrofit das mais usadas**
- Aplicar o contrato nas ~15 skills mais acionadas (carrossel, vídeo falado, legenda, motion, prospecção, site, SDR) e bloco de regras Zenya onde falta.
- Declarar fronteiras nos grupos sobrepostos (legenda, corte, motion, referência, explainer, YouTube).
- Benefício: busca determinística, menos combinação errada.

**Fase 2C — Operação comercial**
- Criar `prospecting_cadence_followup`, `lead_qualification_handoff`, `publishing_and_comment_monitoring`, `metrics_reading_no_invention` (nomes finais a confirmar).
- Benefício: operação fora do vídeo com o mesmo rigor.

**Fase 2D — Aprendizado e regressão**
- Protocolo pós-correção + testes de regressão: peça de arte no padrão, vídeo curto com gate de som, rodada de prospecção simulada dentro do teto, publicação conferida ao vivo; busca interna retornando a skill certa em 1º nas consultas-teste.
- Subida ao GitHub a cada fase aprovada, como nas levas anteriores.

Testes de regressão propostos: consultas-teste de descoberta por categoria; checklist de entrega aplicado a uma peça real; contagem de skills/relatórios export × local; nenhuma skill removida sem substituta declarada.

## 6. Decisão necessária do usuário
Autorizar a **Fase 2A** (template + orquestração/roteador + gate de verificação) — ou ajustar o plano (ex.: começar pelo retrofit, ou priorizar operação comercial). Sem o sim, nada é modificado nem subido.
