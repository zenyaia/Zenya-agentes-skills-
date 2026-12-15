# Relatório — Google Maps Scraper Kit incorporado (2026-12-15)

Fonte: Mahanaicoach/google-maps-scraper-kit, commit afd698e, 2.819 estrelas, licença AGPL-3.0 atual (MIT até a v2.3.2; arquivo LICENSE conferido). Clone raso só para leitura em `~/workspace/agent-skills-import/src15/google-maps-scraper-kit/`. Nenhum código de terceiros copiado para a skill nem para o GitHub da Zenya; custo zero; nenhuma mensagem enviada a lead. Comparação pedida pelo usuário com severoads3/apex-gmaps-extractor (extensão de Chrome, MIT, 5 estrelas): o kit principal venceu por entregar Instagram, e-mail e sinal de anúncio; do Apex entraram só ideias de método.

## Inventário do original
- Motor local em Python (biblioteca padrão) com Chrome headless, sem chave de API e sem créditos; interface web local e CLI em lote.
- Saída CSV com nome, telefone, e-mail, site, categoria, endereço, nota e nº de avaliações, mais Instagram/Facebook/LinkedIn/TikTok/YouTube/X quando o site da empresa mostra.
- Profundidade em passos de ~20 lugares (teto de ~120 por busca), grade de tiles e varredura profunda para passar do teto, deduplicação por lugar.
- Enriquecimento: e-mails a partir do site (só quando a empresa publica), verificação de domínio de e-mail, detecção de pixel Meta/Google Ads e outras tags com pontuação de intenção.
- Filtros: sem site, nota/avaliações mínimas, só com telefone/e-mail, limite e exclusão de arquivo anterior (rodada nova só com empresas novas). Proxies opcionais para rodadas grandes.
- Números medidos pelo próprio repo: 100 empresas com telefones/e-mails/redes em 44s num teste; 2.068 lugares em 27 buscas em 19 minutos sem bloqueio naquele IP.

## O que entrou
Skill própria `google_maps_lead_mining` em `~/workspace/custom-skills/` (total local: 73 skills). Método de mineração por nicho/cidade no rodízio da Zenya, coleta leve (uma busca, profundidade baixa), enriquecimento e filtros, limpeza com deduplicação e cruzamento com log de prospecção + opt-outs definitivos, trava de que telefone fixo não é WhatsApp, e priorização A/B/C (A = já anuncia ou muitas avaliações, com Instagram). Ideias de método do Apex incorporadas sem código: filtro de raio da cidade, link wa.me normalizado só para celular válido e prioridade A/B/C. Proteções da Zenya por cima: teto de 12 envios/dia no Instagram contando a automação da conta, opt-out definitivo em qualquer canal, WhatsApp só com ordem expressa, LGPD (base legal, finalidade, opt-out) e CSV com dado pessoal só local, nunca no GitHub nem em relatório público.

## Teste em João Pessoa — bloqueado antes da execução
O usuário autorizou "incorporar e testar com clínicas" (cidade corrigida para João Pessoa/PB) e já tinha sido avisado dos riscos (Termos do Google, LGPD, limite de IP). O teste planejado era uma única busca leve de clínicas em João Pessoa, profundidade 2 (~40 lugares), com e-mails/redes e detecção de pixel, sem proxies e sem contornar verificação. Porém, ao clonar o repositório para leitura, o sistema emitiu um aviso de segurança: o conteúdo clonado falhou numa checagem de risco de execução e não deve ser executado sem nova confirmação explícita do usuário já ciente desse aviso. Por isso o motor NÃO foi executado e nenhum dado de clínica foi coletado nesta rodada; a pasta `~/workspace/zenya-ia/prospeccao/teste-clinicas-joao-pessoa/` guarda só o resumo do bloqueio. Com a confirmação do usuário, o teste roda nos mesmos termos e o resumo passa a trazer as contagens agregadas (total, com telefone/e-mail/Instagram/pixel, já abordadas/opt-out), com o CSV apenas local.

## Ficou de fora
Executar o motor sem a nova confirmação acima; copiar código do original (AGPL-3.0 — embutir em produto/serviço fechado exigiria publicar código ou licença comercial); proxies e qualquer contorno de limite/captcha; grade/varredura profunda neste primeiro teste; revenda ou compartilhamento de lista; qualquer envio de mensagem a lead (a lista não autoriza abordagem).
