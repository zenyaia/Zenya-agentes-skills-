# Lip-Sync Dubbing Workflow

Origem: adaptado em 2026-12-15 a partir de bytedance/LatentSync, commit a229c39, licença Apache-2.0 do código (pesos do modelo têm termos próprios a conferir antes de qualquer uso). Original só para leitura em `~/workspace/agent-skills-import/src7/latentsync/`; nenhum modelo baixado, nada instalado ou executado.

Use como fluxo de preparação e conferência para sincronizar a boca de um vídeo com áudio novo (dublagem, correção de fala, versão em outro idioma). O que acrescenta: nenhuma skill atual cobre lip-sync; `character_story_continuity` mantém personagem entre cenas e `caption_localization_delivery` localiza legenda, sem mexer na boca.

## Requisitos antes de prometer
- Modelo pesado de difusão: inferência pede GPU com VRAM alta (a referência documenta treino em 20–30 GB; inferência também é pesada) e download de pesos. Sem GPU/serviço aprovado, o fluxo para na preparação — não prometer resultado nem prazo.
- Alternativas entram na decisão: regravar a fala, usar avatar autorizado, ou manter áudio original com legenda localizada. Custo e serviço só com decisão expressa do usuário.

## Preparação e conferência
- Vídeo-fonte: rosto visível e estável, boca sem oclusão, luz uniforme, resolução suficiente para a região da boca; áudio novo limpo, mesmo ritmo aproximado da fala original.
- Autorização registrada de imagem e voz da pessoa; lip-sync em terceiro sem consentimento não se faz, nem "só para teste" publicável. Peça gerada se declara como gerada quando for ao ar.
- QA frame a frame na região da boca: sincronia com fonema, dentes/língua sem artefato, borda do rosto sem tremer, cor combinando com o restante do frame. Artefato visível reprova; não se disfarça com blur.
- Entrega com legenda lateral do áudio novo e registro do que foi alterado.

## Limits
- Só método/fluxo adaptado: não baixar pesos, não instalar o modelo e não usar serviço pago de lip-sync sem decisão expressa do usuário sobre serviço, orçamento e licença dos pesos.
- Nunca colocar fala nova na boca de cliente, parceiro ou figura pública sem autorização expressa e registrada.
- Nada publicado sem aprovação; pronúncia "Zênia" e identidade visual conferidas como em qualquer vídeo da casa.
