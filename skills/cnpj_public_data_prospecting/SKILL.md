# CNPJ Public Data Prospecting — qualificação de leads pela base pública de CNPJ da Receita Federal

Origem: adaptado em 2026-12-15 de aphonsoar/Receita_Federal_do_Brasil_-_Dados_Publicos_CNPJ, commit 2d753bf, 476 estrelas, licença MIT (arquivo LICENSE conferido). O original é um ETL em Python que baixa os arquivos públicos de CNPJ da Receita Federal, descompacta, trata e carrega num PostgreSQL (tabelas empresa, estabelecimento, sócios, simples/MEI, cnae e tabelas de apoio). Método reescrito em palavras próprias a partir de leitura do original em `~/workspace/agent-skills-import/src16/`; nenhum código de terceiros foi copiado para esta skill nem para o GitHub da Zenya, o ETL não foi executado e a base não foi baixada. Combina com `google_maps_lead_mining` (canal e intenção), `cold_prospecting_guardrails` (teto, opt-out, registro) e `marketing_growth_playbook` (posicionamento e copy); esta skill cuida só de qualificar quem vale abordar, nunca de enviar mensagem.

Use quando o usuário pedir para qualificar empresas de um nicho/cidade antes da prospecção, enriquecer uma lista que já tem CNPJ, ou decidir se vale montar a base completa.

## O que a base pública entrega
Mesmos dados do cartão de CNPJ, em massa e oficiais: razão social, nome fantasia, CNAE principal e secundários, município/UF, endereço do estabelecimento, situação cadastral, porte, capital social, data de início de atividade, matriz ou filial, opção pelo Simples/MEI, telefone e e-mail do estabelecimento e quadro de sócios. Não entrega Instagram, avaliação, nota nem sinal de anúncio — isso é o papel da skill do Maps.

## Qualificação (critérios da Zenya)
1. **CNAE do nicho:** filtrar pelo CNAE principal (e secundário só quando o nicho costuma entrar como atividade acessória); CNAE errado é o maior gerador de lead fora do ramo.
2. **Município/UF:** recorte geográfico da rodada, conferindo o município do estabelecimento, não só o da matriz.
3. **Situação cadastral ativa:** fora baixada, suspensa, inapta e nula; empresa inativa não entra em fila nenhuma.
4. **Porte e capital social:** priorizar porte compatível com quem paga sistema (ME/EPP para cima no nicho); capital social é sinal fraco, usar só como desempate, nunca como promessa de orçamento.
5. **Data de abertura:** empresa nova (meses, não anos) é sinal quente — ainda está montando atendimento; empresa muito antiga sem presença digital tende a ser resistente, vai para o fim da fila.
6. **Simples/MEI:** MEI costuma ser operação de uma pessoa, geralmente fora do perfil; Simples não desqualifica.
7. **Matriz/filial:** abordar a unidade certa; rede com muitas filiais é decisão da matriz, não da loja.
8. **Telefone/e-mail do estabelecimento:** tratar como pista, não como canal confirmado — costumam ser do contador ou estar desatualizados. Nunca abordar por esse e-mail/telefone sem validar que é da empresa; telefone fixo não é WhatsApp.
9. **Sócio/dono real — nome sim, telefone pessoal não:** pelo layout oficial dos dados abertos, a tabela de sócios traz nome, qualificação, data de entrada na sociedade, faixa etária e CPF descaracterizado (três primeiros dígitos e dígitos verificadores ocultos) — **não traz telefone nem e-mail do sócio**. Telefone e e-mail da base são do estabelecimento (empresa, muitas vezes do contador). Portanto: nada de comprar ou enriquecer telefone pessoal de sócio/dono via corretor de dados ou base vazada — é dado pessoal sem base legal para prospecção fria, risco direto de LGPD. O caminho certo é usar o nome do sócio/administrador para personalizar e pedir a pessoa certa pelos canais públicos da empresa (Instagram comercial, WhatsApp comercial público, site), conferindo antes se o número é da empresa e não pessoal; se o canal público cair numa pessoa física que não é o canal da empresa, não abordar por ali. Minimização: guardar só nome e qualificação do sócio necessários à abordagem, nunca CPF (mesmo mascarado), faixa etária ou dado além da finalidade.

## Rota leve — consulta pontual por CNPJ (padrão)
Para enriquecer lista que já tem CNPJ, sem baixar gigabytes: API pública gratuita sem chave, ex. BrasilAPI, `GET https://brasilapi.com.br/api/cnpj/v1/{cnpj}` (só dígitos), que serve os dados abertos da Receita em JSON. Limites honestos: é projeto da comunidade, sem SLA e sem limite numérico publicado — uso razoável, com cache local e pausa entre consultas, nada de varredura em loop; dado mensal, não tempo real (empresa aberta ou alterada nas últimas semanas pode não aparecer); consulta é só por número, não existe busca gratuita por nome. Se a rota cair ou limitar, parar e reportar, sem trocar para raspagem de site de consulta.

## Rota pesada — base completa em PostgreSQL (só com decisão do usuário)
Desenho do repo original: baixar os arquivos mensais da Receita, descompactar, tratar e carregar no PostgreSQL com índices por CNPJ básico, e então filtrar por CNAE/município/porte/idade em SQL. Custo explícito antes de qualquer passo: já em 2021 eram 4,68 GB compactados e 17,1 GB abertos, com muitas horas de carga; hoje é maior, e a atualização é mensal (refazer ou atualizar a carga todo mês). Só montar com decisão expressa do usuário ciente de disco e tempo; nunca baixar a base nem instalar banco por iniciativa própria.

## Pipeline combinado com o Maps
A Receita diz **quem vale abordar** (nicho, porte, idade, cidade, situação ativa); o Maps entrega **como abordar** (Instagram, nota/avaliações, pixel de anúncio). Fluxo: qualificar pela base pública (ou enriquecer os CNPJs da lista), cruzar com a lista do Maps por nome normalizado, telefone e endereço, deduplicar, e só então aplicar a prioridade A/B/C da skill do Maps — empresa ativa, nova ou de porte certo, que já anuncia e tem Instagram, é o topo da fila. Divergência entre as fontes (telefone, endereço, nome) marca a linha para conferência manual antes de abordar.

## Proteções da Zenya (por cima de qualquer lista)
- Dado público não é dado livre: telefone, e-mail e nome de sócio são dado pessoal — LGPD vale igual (base legal, finalidade definida, direito de oposição e opt-out antes de qualquer abordagem).
- A lista não autoriza envio: prospecção no Instagram dentro do teto de 12 envios/dia contando abordagens, follow-ups e mensagens da automação da conta, intervalo de 2 minutos, parar no primeiro sinal de limite/spam.
- WhatsApp só com ordem expressa do usuário para aquela rodada; lista qualificada não é ordem.
- Opt-out definitivo vale em qualquer canal e para sempre; cruzar sempre com a planilha de opt-outs e o log de prospecção, nunca repetir empresa.
- Lista com telefone/e-mail/sócio é dado pessoal: fica só local, fora do GitHub e de relatório público. Relatório e resumo só com contagens agregadas e, no máximo, nome da empresa.
- Mensagem sempre personalizada por nome/nicho, só com funções reais do sistema Zenya, sem preço e sem promessa de resultado.

## Saída padrão de uma rodada
Pasta própria em `~/workspace/zenya-ia/prospeccao/<rodada>/` com a lista local e um resumo .md agregado: total qualificado, cortes por CNAE/município/porte/idade, quantas cruzaram com o Maps, quantas já abordadas/opt-out e a fila priorizada (sem telefone/e-mail/sócio no resumo).

## Limits
- Não baixar a base completa, não executar ETL de terceiros e não instalar PostgreSQL sem decisão expressa do usuário.
- Não revender nem compartilhar a lista; é insumo interno de prospecção com finalidade definida.
- Cadastro não é presença digital: empresa ativa na Receita pode estar fechada na prática, e vice-versa; validar no Maps/perfil antes de abordar.
