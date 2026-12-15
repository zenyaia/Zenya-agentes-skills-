# Google Maps Lead Mining — mineração de leads locais, lista de empresas por nicho e cidade, prospecção B2B

Origem: adaptado em 2026-12-15 de Mahanaicoach/google-maps-scraper-kit, commit afd698e, licença AGPL-3.0 atual (MIT até a v2.3.2; arquivo LICENSE conferido). O original é um motor local em Python (biblioteca padrão) com Chrome headless, sem chave de API, que extrai empresas do Google Maps para CSV: nome, telefone, e-mail, site, categoria, endereço, nota e nº de avaliações, mais links de Instagram/Facebook/LinkedIn/TikTok/YouTube/X quando o site da empresa os mostra. Método reescrito em palavras próprias a partir de leitura do original em `~/workspace/agent-skills-import/src15/google-maps-scraper-kit/`; nenhum código de terceiros foi copiado para esta skill nem para o GitHub da Zenya. Ideias complementares de método (sem código) vieram da comparação com severoads3/apex-gmaps-extractor (extensão de Chrome, MIT): filtro de raio da cidade, link wa.me normalizado e prioridade A/B/C. Combina com `cnpj_public_data_prospecting` (qualificação pela base pública de CNPJ da Receita Federal), `cold_prospecting_guardrails` (teto, opt-out, registro) e `marketing_growth_playbook` (posicionamento e copy); esta skill cuida só de montar e priorizar a lista, nunca de enviar mensagem.

Use quando o usuário pedir lista de empresas de um nicho numa cidade para prospecção, quando a fila de abordagens do Instagram estiver acabando, ou para mapear um território antes de uma rodada.

## Antes de rodar qualquer motor de terceiros
1. O original fica só para leitura na pasta de importação. Executar código de terceiros exige inspeção prévia do que vai rodar (exfiltração, telemetria, download inesperado, comando destrutivo) e ordem expressa do usuário para aquela execução; aviso de segurança do sistema sobre o conteúdo clonado bloqueia a execução até o usuário confirmar de novo, já ciente do aviso.
2. Avisar sempre, antes: raspar o Google Maps fere os Termos do Google; telefone e e-mail são dado pessoal (LGPD — base legal, finalidade e opt-out antes de qualquer abordagem); uso pesado pode limitar o IP temporariamente.
3. Uso leve e único por vez: uma busca, profundidade baixa primeiro. Sem proxy para contornar limite, sem tentar passar por captcha/verificação: se o Google limitar ou pedir verificação, parar e reportar o que saiu até ali.

## Coleta (método)
1. Definir nicho + cidade no rodízio vigente (clínicas → imobiliárias → lojas/comércio → serviços locais) e termo de busca em português, país br.
2. Profundidade: cada passo carrega ~20 lugares; profundidade 2 ≈ 40 empresas, 5 ≈ até 100, teto de ~120 por busca (limite do Maps). Grade de tiles e varredura profunda só com ordem expressa — são mais lentas e mais propensas a limite.
3. Enriquecimento ligado quando custar só tempo: e-mails e redes sociais a partir do site da empresa (e-mail só existe se a empresa publica; esperar fração das linhas, não todas), verificação de domínio de e-mail e detecção de pixel de anúncio (Meta/Google Ads) com pontuação de intenção.
4. Filtros na coleta ou na limpeza: nota mínima, nº mínimo de avaliações, só com telefone, só com e-mail, sem site (para oferta de presença digital) e exclusão de arquivo anterior para a rodada nova trazer só empresas novas.
5. Filtro de raio da cidade (ideia do Apex): descartar empresa fora do raio da cidade-alvo — o Maps expande a busca sozinho e mistura cidade vizinha; conferir endereço/cidade de cada linha antes de abordar.

## Limpeza e priorização
1. Deduplicar por identificador do lugar, com reserva nome+telefone; cruzar com o log de prospecção e com a planilha de opt-outs definitivos, marcando quem já foi abordado e quem nunca pode ser abordado em nenhum canal (hoje: Clínica Orali, Studio Sorrir e @colnaghiimoveis). Nunca repetir empresa.
2. Telefone fixo não é WhatsApp: número com cara de fixo (sem o 9 de celular) não vira link wa.me nem entra em fila de WhatsApp sem verificação. Link wa.me só normalizado (DDI+DDD+número, só dígitos) e só para celular válido — ideia do Apex, aplicada com essa trava.
3. Prioridade A/B/C (ideia do Apex, critérios da Zenya):
   - **A:** já anuncia (pixel Meta/Google Ads) ou muitas avaliações com nota boa, e tem Instagram — quem paga anúncio e tem volume é quem perde lead no atendimento.
   - **B:** tem Instagram e telefone de celular, sem sinal de anúncio.
   - **C:** sem Instagram, só telefone/e-mail, ou poucas avaliações — reserva, abordar por último ou não abordar.
4. Instagram vindo do site pode estar errado ou desatualizado: conferir o perfil (nome, cidade, atividade) antes de abordar; perfil de outra empresa ou parado sai da fila.

## Pipeline combinado com a base de CNPJ da Receita
Com `cnpj_public_data_prospecting`, a prospecção vira um pipeline único: a base pública de CNPJ da Receita Federal diz **quem vale abordar** (CNAE do nicho, município/UF, situação cadastral ativa, porte, capital social, data de abertura — empresa nova é sinal quente —, Simples/MEI, matriz/filial e nome do sócio como provável decisor); o Maps entrega **como abordar** (Instagram, nota/avaliações, telefone comercial, pixel de anúncio com intenção). Fluxo: qualificar pela Receita (rota leve de consulta por CNPJ ou, só com decisão do usuário, base completa) e/ou minerar pelo Maps, cruzar as duas listas por nome normalizado, telefone e endereço, deduplicar e marcar divergências para conferência manual. A prioridade A/B/C acima ganha o reforço cadastral: ativa + nova ou de porte certo + já anuncia + tem Instagram é o topo da fila; baixada/inapta ou MEI fora do perfil sai antes de qualquer abordagem. Telefone/e-mail vindos do cadastro da Receita são do estabelecimento (muitas vezes do contador), não do sócio — a base não traz telefone pessoal de sócio/dono, e comprar esse dado de corretor é proibido (LGPD); o nome do sócio serve para personalizar e chegar ao decisor pelos canais públicos da empresa. As proteções abaixo valem para a lista combinada inteira.

## Proteções da Zenya (por cima de qualquer lista)
- A lista não autoriza envio: prospecção no Instagram dentro do teto de 12 envios/dia contando abordagens, follow-ups e mensagens da automação da conta, intervalo de 2 minutos, parar no primeiro sinal de limite/spam.
- WhatsApp só com ordem expressa do usuário para aquela rodada; lista minerada não é ordem.
- Opt-out definitivo vale em qualquer canal e para sempre; recusa nova entra na planilha e sai de todas as filas.
- CSV com telefone/e-mail é dado pessoal: fica só local, fora do GitHub e de relatório público. Relatório e resumo só com contagens agregadas e, no máximo, nome da empresa + nota/avaliações.
- Mensagem sempre personalizada por nome/nicho, só com funções reais do sistema Zenya, sem preço e sem promessa de resultado.

## Saída padrão de um teste/rodada
Pasta própria em `~/workspace/zenya-ia/prospeccao/<rodada>/` com o CSV bruto local e um resumo .md agregado: total de empresas, quantas com telefone, e-mail, Instagram e pixel de anúncio, quantas já abordadas/opt-out, e a fila A/B/C pronta (sem telefone/e-mail no resumo).

## Limits
- Não copiar código do original (AGPL-3.0: embutir o motor em produto/serviço fechado exigiria publicar o código ou licença comercial; uso interno como ferramenta é outro caso, sempre com a inspeção e a ordem acima).
- Não revender nem compartilhar a lista; é insumo interno de prospecção com finalidade definida.
- Cobertura não é censo: o que existe é o que o Maps mostra naquela busca, naquele IP, naquela hora.
