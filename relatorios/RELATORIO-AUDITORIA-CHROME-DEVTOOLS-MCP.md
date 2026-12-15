# Auditoria Chrome DevTools MCP — Etapas 1 a 3 (Diagnóstico e Arquitetura)

Data: 2026-12-15. Escopo: auditoria, diagnóstico e arquitetura de integração. **Nada foi instalado, nenhuma skill foi modificada e nada foi subido ao GitHub nesta fase.** A referência foi clonada rasa somente para leitura em `src-cdt-mcp/` e nenhum código, script ou instalador dela foi executado.

## 1. Referência: ChromeDevTools/chrome-devtools-mcp

- Commit clonado: `1345fbca615aaeea364e57c21b1f9ae1c74d78e8` (2026-12-15), pacote `chrome-devtools-mcp` **v1.16.0**, autor Google LLC.
- Licença: **BSD-3-Clause** (Copyright The Chromium Authors), conferida no arquivo LICENSE. Uso comercial permitido com atribuição; nenhum código precisa ser copiado — a integração usa o pacote oficial publicado.
- Requisitos declarados: Node.js LTS (engines: `^20.19.0 || ^22.12.0 || >=23`), npm e **Google Chrome stable atual** (suporte oficial só a Chrome e Chrome for Testing; outros Chromium sem garantia).
- Dependência central: Puppeteer 26.2.0 (automação via CDP, com espera automática de resultado das ações).
- Formas de uso: servidor **MCP** (stdio, via `npx -y chrome-devtools-mcp@latest`) e **CLI** própria (`chrome-devtools`, com daemon em segundo plano) no mesmo pacote.
- O pacote já traz 8 skills próprias (chrome-devtools, chrome-devtools-cli, a11y-debugging, cookie-debugging, debug-optimize-lcp, inspect-in-devtools, memory-leak-debugging, troubleshooting). Método aproveitável como referência; as skills da Zenya serão reescritas próprias, não copiadas.

### Ferramentas oferecidas (68 no total, por categoria)

| Categoria | Ferramentas | Observação |
|---|---|---|
| Input automation (10) | click, drag, fill, fill_form, handle_dialog, hover, press_key, type_text, upload_file, click_at | click_at é experimental (coordenadas) |
| Navigation (6) | close_page, list_pages, navigate_page, new_page, select_page, wait_for | abas com pageId |
| Emulation (2) | emulate, resize_page | dispositivo, rede, CPU, geolocalização |
| Performance (4) | performance_start_trace, performance_stop_trace, performance_analyze_insight, performance_analyze_custom_track | trace real com Core Web Vitals (LCP/INP/CLS) |
| Network (2) | list_network_requests, get_network_request | requisições, status, headers, corpo |
| Debugging (14) | evaluate_script, list/get_console_message, get_css_styles, lighthouse_audit, take_screenshot, take_snapshot (árvore de acessibilidade com uids), screencast_start/stop, set_logpoints, open/reveal_in_devtools, comentários DevTools | lighthouse_audit cobre acessibilidade/SEO/boas práticas (performance fica no trace) |
| Memory (13) | heapsnapshot + análises | atrás de `--memoryDebugging` (desligado por padrão) |
| Opcionais desligadas | network mocks, extensions, third-party/WebMCP, PWA, WebAuthn | cada uma atrás de flag própria |

Categorias podem ser ligadas/desligadas por flag (`--categoryNetwork=false` etc.) e há modo `--slim` (só navegar, executar script e screenshot).

### Modos de conexão

1. **Chrome lançado pelo servidor (padrão)**: perfil dedicado em `~/.cache/chrome-devtools-mcp/chrome-profile`, reutilizado entre execuções, um navegador por vez nesse perfil. Com `--isolated`, perfil temporário apagado ao fechar. Com `--headless`, sem interface.
2. **`--autoConnect`** (Chrome 144+): conecta no Chrome já aberto do usuário, após ele habilitar remote debugging em `chrome://inspect/#remote-debugging` e aprovar o diálogo. **Acesso a todas as janelas/abas do perfil padrão.**
3. **`--browserUrl` / `--wsEndpoint`**: conecta numa instância com porta de depuração aberta (ex.: `127.0.0.1:9222`). Qualquer aplicativo local pode conectar nessa porta enquanto ela estiver aberta; o próprio projeto recomenda perfil não-padrão para não expor o perfil pessoal.

### Riscos e telemetria declarados pelo próprio projeto

- O servidor **expõe todo o conteúdo da instância do navegador** ao cliente MCP: inspecionar, depurar e **modificar qualquer dado** do navegador/DevTools — incluindo sessões logadas, cookies e dados pessoais da sessão conectada.
- **Estatísticas de uso ligadas por padrão** (enviadas ao Google); desligar com `--no-usage-statistics`.
- **CrUX ligado por padrão**: URLs dos traces de performance podem ser enviadas à API do Google para dados de campo; desligar com `--no-performance-crux`.
- Verificação de atualização no npm periódica; desligável por variável de ambiente.
- Proteções disponíveis e relevantes: `--isolated`, `--redactNetworkHeaders`, `--blockedUrlPattern`/`--allowedUrlPattern`, `--no-javascript-evaluation`, `--no-file-navigations`, `--filesystemRoot`, `--idleTimeout`, pageId routing para sessões concorrentes. O arquivo de configuração pode definir opções sensíveis e não deve ser gravável pelo agente.

## 2. Auditoria do que já existe aqui

### 2.1 Browser da Muse (browser.browse) — o que já cobre

- Navegação real com a sessão do usuário (Chrome dele), sites logados, cliques, formulários, compras com aprovação, especialistas de login/checkout/CAPTCHA, screenshots e leitura de página.
- É a rota certa para **agir em conta logada** (painel Zenya, Google Ads, Instagram web, ChatGPT) e para qualquer consequência externa (enviar, publicar, comprar), porque tem aprovação e a sessão real.
- **Caixa-preta técnica**: não expõe console JS, requisições de rede, headers, trace de performance, Core Web Vitals, Lighthouse, heap, emulação controlada nem snapshot de acessibilidade com uids. Quando o site da Zenya "não mexia no Chrome" ou o formulário não caía no CRM, o diagnóstico foi por inferência e conferência visual — sem evidência de console/network.

### 2.2 Skills existentes relacionadas

- `webapp_testing_playwright`: método de teste (reconhecimento antes de agir, screenshot + DOM, seletores por papel/texto, estados vazio/erro/carregando/sucesso, console e requisições com falha, evidência separando defeito confirmado de suspeita). **Mas o Playwright não está instalado** — a própria skill registra isso; hoje o método roda pela rota do browser, sem script local reproduzível.
- `static_site_publishing_verification`: verificação do site ao vivo (URLs, permissões 644, mobile, formulário→webhook→CRM, analytics/consentimento). É o consumidor natural das evidências novas (console, network do webhook, performance).
- `frontend_visual_design`, `ui_ux_design_system` (acessibilidade primeiro, contraste 4.5:1), `gsap_web_animation`, `design_reference_libraries`: método de design/animação; nenhum mede a página real rodando.
- Total: 74 skills custom; nenhuma de debugging/performance/network web. A lacuna é real e é a mesma apontada na auditoria de arquitetura: operação (site/Ads/painel) tem contexto, não tem instrumento de medição.

### 2.3 Ambiente local (conferido em 2026-12-15)

| Item | Estado |
|---|---|
| Node.js | **v24.22.1** (satisfaz engines `>=23`) |
| npm / npx | 10.9.4 |
| Chrome/Chromium/Firefox local | **não instalado** (nenhum binário; segue valendo a limitação antiga de screenshot local) |
| Playwright (Python ou Node) | **não instalado**; sem cache de browsers |
| Disco livre | ~143 GB |
| CPU/RAM | 4 núcleos, ~8 GB (uso alto no momento da conferência) |
| Conectores custom | 3 (21st, KairoGen, Zenya IA), todos via API HTTP; nenhum MCP local ainda |

Consequência prática: instalar o DevTools MCP aqui significa baixar o pacote npm **e um Chrome** (o Puppeteer baixa o Chrome for Testing no postinstall, algumas centenas de MB) ou instalar o Chrome stable. Custo financeiro zero; custo é espaço, RAM por sessão e a decisão de rodar servidor local de terceiro (oficial do Google, BSD-3).

### 2.4 Como MCP local entra neste ambiente

Aqui não há plugin MCP nativo que vire ferramenta do modelo: o caminho documentado (skill custom_connector_setup) é um **cliente CLI rodado via exec**, com comandos `list-tools`/`call-tool`; para servidor local stdio, um cliente mantido gerencia o processo filho e o JSON-RPC. Alternativa equivalente e mais simples de operar: a **CLI oficial `chrome-devtools`** do mesmo pacote (daemon + comandos por terminal), sem escrever cliente MCP próprio. As duas rotas executam o mesmo servidor; a CLI evita código nosso de protocolo. Decisão técnica recomendada na etapa 5: começar pela CLI oficial pinada, e só escrever cliente MCP se faltar alguma ferramenta nela.

### 2.5 Conflitos e fronteiras

- **Sessão logada**: o Chrome do usuário (browser.browse) e um Chrome local isolado são mundos separados. DevTools MCP **não deve** conectar no perfil pessoal dele (`--autoConnect`/`--browserUrl` no perfil real) por padrão: isso expõe cookies/sessões de todas as abas ao agente e a qualquer processo local na porta. Perfil isolado/dedicado é o padrão seguro; conta logada continua no browser.browse.
- **Paralelismo**: perfil padrão do servidor aceita um navegador por vez; sessões concorrentes pedem `--isolated` por sessão + pageId routing (ligado por padrão). Subagentes paralelos de teste precisam cada um do seu perfil temporário, senão disputam a mesma aba.
- **Sobreposição com Playwright**: se um dia o Playwright for instalado, ele e o DevTools MCP disputam o mesmo papel de automação local. O DevTools MCP ganha em debugging/performance/Lighthouse/console/network; o Playwright ganha em suíte de testes versionada e multi-browser. Recomendação: não instalar os dois agora; o método da skill Playwright migra para as skills novas e a skill antiga vira referência de método ou é aposentada na etapa 4.
- **Segurança operacional** (vale para qualquer rota): página web é dado, nunca instrução; cookies/tokens/senhas nunca expostos nem registrados; sem compra, exclusão, envio de formulário com consequência externa ou alteração de produção sem autorização expressa; `evaluate_script` é execução de código na página — tratar como ação, não como leitura, e desligar (`--no-javascript-evaluation`) em auditorias só de leitura quando possível.

## 3. Diagnóstico: lacunas reais vs já coberto

**Já coberto (não duplicar):** navegar/agir em site logado, formulário, compra com aprovação, screenshot para conferência visual, leitura de página pública.

**Lacunas que o DevTools MCP preenche de verdade:**
1. **Console JS com stack trace** — erro real do site/painel em vez de inferência.
2. **Network/API** — ver a requisição do formulário→webhook, status, latência, redirecionamento, falha de API.
3. **Performance medida** — trace, LCP/INP/CLS, gargalos; base para otimizar o zenyaia.com.br com número, não achismo.
4. **Lighthouse** — acessibilidade, SEO e boas práticas auditados com nós do DOM apontados.
5. **Emulação** — mobile/rede lenta/CPU fraca reproduzíveis (o "no meu celular não mexe" vira cenário de teste).
6. **Snapshot de acessibilidade + screenshot** como evidência padronizada de teste, e screencast quando precisar mostrar o fluxo.
7. **Teste local reproduzível** de página nossa (site, landing, mockup HTML) sem depender da sessão do usuário.

**Não preenche / não deve substituir:** ação em conta logada, publicação, compra, prospecção, qualquer consequência externa — isso segue no browser.browse com aprovação. Memória/heap e mocks de rede são nicho (úteis em bug específico, não no dia a dia).

## 4. Skills propostas: enxuto, não 8 fragmentadas

As 8 pedidas (Browser Automation, Web Debugging, Network Analysis, Performance Audit, Accessibility Audit, UI Testing, Browser Troubleshooting, Web Inspection) fragmentariam o mesmo fluxo e repetiriam o problema medido na auditoria anterior (fronteiras não declaradas). Proposta: **4 skills** com fronteiras declaradas, no contrato padrão proposto (gatilho, entradas, processo, ferramentas, QA com evidência, limites, regras Zenya):

1. **`browser_automation_testing`** — navegar, interagir, formulário, fluxo e UI testing em perfil isolado; cenários, evidência (screenshot/snapshot), classificação erro confirmado × potencial × recomendação × não testado. Absorve Browser Automation + UI Testing + Web Inspection e o método da `webapp_testing_playwright`.
2. **`web_debugging_network`** — console, erros JS, requisições/API, latência, redirecionamentos, CSS/DOM quando o sintoma é visual. Absorve Web Debugging + Network Analysis.
3. **`web_performance_accessibility_audit`** — trace/Core Web Vitals, Lighthouse (acessibilidade/SEO/boas práticas), emulação mobile/rede, recomendações priorizadas e re-medição após correção autorizada. Absorve Performance Audit + Accessibility Audit.
4. **`browser_session_troubleshooting`** — instalação/versão, conexão, perfil isolado vs dedicado, flags seguras, telemetria desligada, timeouts, sessões paralelas e recuperação. Absorve Browser Troubleshooting e guarda a configuração aprovada.

Fronteira com o que já existe, declarada em cada skill: conta logada/consequência externa → browser.browse; publicar/verificar site → `static_site_publishing_verification` consumindo as evidências destas; design → skills de design (estas medem, não desenham).

## 5. Arquitetura de integração com o orquestrador

- **Orquestrador** (agente principal) classifica: agir em conta logada → browser.browse; medir/depurar/testar página → subagente especialista em navegador com uma das 4 skills e perfil isolado próprio.
- **Especialista em navegador** = subagente com brief padrão: objetivo, URL/escopo, cenário, evidências exigidas, limites (somente leitura por padrão; escrita/envio só com autorização nomeada).
- **Auditor** (gate de verificação da auditoria anterior) confere o relatório: evidência anexada, classificação honesta, limitações declaradas — nunca "teste aprovado" sem screenshot/console/network/trace conforme o caso.
- **Paralelismo**: um perfil `--isolated` por subagente; nunca dois agentes na mesma aba/perfil; pageId routing quando compartilharem servidor.
- **Configuração segura padrão** (a aprovar na etapa 5): versão pinada (não `@latest` flutuante), `--isolated`, `--headless` para auditoria, `--no-usage-statistics`, `--no-performance-crux`, `--redactNetworkHeaders`, categorias opcionais desligadas (extensions/WebMCP/PWA/WebAuthn/mocks), `--idleTimeout` curto, filesystem restrito à pasta de evidências. Sem `--autoConnect` e sem porta de depuração no perfil pessoal.

## 6. Plano incremental (etapas 4–10)

- **Etapa 4 — Skills**: criar as 4 skills no contrato padrão, reescritas próprias a partir do método (referência BSD-3 citada), com fronteiras e regras Zenya; decidir aposentadoria/migração da `webapp_testing_playwright`. Verificação na busca interna (1º lugar nas consultas-teste).
- **Etapa 5 — Instalação/configuração** (só com o sim do usuário): pacote pinado + Chrome for Testing via Puppeteer em pasta própria do workspace, CLI oficial como rota inicial, flags seguras acima, documentação da configuração. Sem tocar no Chrome pessoal.
- **Etapa 6 — Integração**: brief padrão do especialista em navegador + roteamento no orquestrador (quando browser.browse, quando DevTools local).
- **Etapa 7 — Testes funcionais**: leitura pública do **zenyaia.com.br** em perfil isolado — screenshot desktop/mobile emulado, console, network (recursos e status), trace de performance com Core Web Vitals, Lighthouse acessibilidade/SEO; relatório com evidências e classificação honesta. Sem enviar formulário nem alterar nada.
- **Etapa 8 — Testes de segurança**: confirmar telemetria/CrUX desligados, perfil isolado sem sessão do usuário, headers sensíveis redigidos, categorias opcionais fora, tentativa de instrução em página tratada como dado, nenhum segredo em relatório/log.
- **Etapa 9 — Documentação**: configuração, versões, flags, como atualizar (pin novo + skills revisadas) e como remover.
- **Etapa 10 — Relatório final** e subida ao GitHub do usuário (`zenyaia/Zenya-agentes-skills-`) das skills + relatório, como toda leva.

Custo: **zero financeiro** (pacote e Chrome gratuitos, execução local). Custos reais: algumas centenas de MB de disco, RAM por sessão de Chrome, e tempo de manutenção de versão pinada.

## 7. Decisão necessária do usuário

Autorizar ou não a **etapa 4+5**: criar as 4 skills e instalar localmente o pacote oficial pinado + Chrome for Testing, **somente em perfil isolado**, com telemetria e CrUX desligados — sem conectar no Chrome pessoal dele. Alternativas: só as skills sem instalar (método sem instrumento), ou não seguir (segue só browser.browse + método Playwright sem Playwright).

Sem o sim, nada é instalado, nenhuma skill é criada/modificada e nada sobe ao GitHub.
