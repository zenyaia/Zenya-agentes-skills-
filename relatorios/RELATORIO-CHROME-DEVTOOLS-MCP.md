# Chrome DevTools MCP — Etapas 4 a 10 (Implementação e Testes)

Data: 2026-12-15. Autorização do usuário: "Autorizo instalar isolado e criar as 4 skills". Base: `RELATORIO-AUDITORIA-CHROME-DEVTOOLS-MCP.md` (etapas 1–3) e fonte somente leitura em `src-cdt-mcp/` (v1.16.0, commit `1345fbc`, BSD-3-Clause).

## 1. Instalação (etapa 5)

- Local: `~/workspace/tools/chrome-devtools-mcp/` (prefixo próprio, nada global), ~426 MB.
- Pacote oficial **pinado**: `chrome-devtools-mcp@1.16.0` via npm (`--save-exact`).
- Chrome for Testing **159.0.8154.59** baixado pelo `@puppeteer/browsers@2.13.2` para `browsers/chrome/linux-159.0.8154.59/` (o pacote MCP não embute Chrome; espera Chrome stable instalado).
- Node v24.22.1 / npm 10.9.4 (já existiam).
- Cliente: MCP stdio (JSON-RPC) próprio via exec — exemplo testado em `testes-chrome-devtools-mcp/run-test.mjs` e `run-trace.mjs`. Servidor respondeu `chrome_devtools` v1.16.0 com **37 ferramentas** na configuração padrão.

### Comando e flags exatos

```
node ~/workspace/tools/chrome-devtools-mcp/node_modules/chrome-devtools-mcp/out/Default/gen/src/bin/chrome-devtools-mcp.js \
  --headless --isolated \
  --executablePath=~/workspace/tools/chrome-devtools-mcp/browsers/chrome/linux-159.0.8154.59/chrome-linux64/chrome \
  --no-usage-statistics --no-performance-crux --redact-network-headers \
  --idle-timeout=5m --filesystem-root=<pasta de evidências> --viewport=1440x900 \
  --chrome-arg=--no-sandbox --chrome-arg=--disable-dev-shm-usage \
  --proxy-server=http://127.0.0.1:<porta efêmera do proxy local>
# env: CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS=1
#      CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS=1
#      CHROME_DEVTOOLS_MCP_NO_CONFIG_DISCOVERY=1
```

Decisões e porquês:

- `--isolated`: perfil temporário descartável; nunca `--autoConnect`/`--browserUrl` no Chrome pessoal do usuário.
- Telemetria e CrUX **desligados** por flag e por env; verificação de update desligada; descoberta de config desligada.
- `--chrome-arg=--no-sandbox`: o container roda como root e o Chrome não sobe sem isso (crbug 638180, erro conferido). Compensação: perfil isolado, headless, somente leitura por padrão, nenhuma sessão logada neste Chrome.
- Proxy: a rede do ambiente sai por proxy autenticado e o Chrome não aceita credencial em `--proxy-server` (`ERR_NO_SUPPORTED_PROXIES`; sem proxy, `ERR_TUNNEL_CONNECTION_FAILED`). Um proxy local efêmero em 127.0.0.1 injeta a autenticação upstream a partir do env; o valor nunca foi registrado em log/relatório (redigido).
- Categorias opcionais (extensions, WebMCP, PWA, WebAuthn, network mocks, memória) permaneceram desligadas.

## 2. Skills criadas (etapa 4) — total 74 → 78

No contrato padrão da auditoria de arquitetura (objetivo, gatilhos, entradas, ferramentas/configuração, processo, regras Zenya e segurança, QA com evidência, tratamento de erros, limites e fronteiras declaradas):

1. `browser_automation_testing` — navegar/interagir/testar interface, screenshot desktop/mobile, snapshot; absorve Browser Automation + UI Testing + Web Inspection e o método da `webapp_testing_playwright`.
2. `web_debugging_network` — console JS, stack trace, rede/API/webhook, status e latência; absorve Web Debugging + Network Analysis.
3. `web_performance_accessibility_audit` — trace, Core Web Vitals, Lighthouse, emulação; absorve Performance + Accessibility.
4. `browser_session_troubleshooting` — configuração aprovada, falhas conhecidas e recuperação; absorve Browser Troubleshooting.

Fronteiras declaradas em cada uma: conta logada/consequência externa → browser da Muse com aprovação; publicar/verificar site → `static_site_publishing_verification`; `webapp_testing_playwright` fica como método de referência (Playwright não instalado, não instalar os dois sem decisão).

Verificação na busca interna: as 4 em **1º lugar** nas consultas naturais de teste (site/Chrome/mobile, erro de console/rede, Lighthouse/Core Web Vitals, sessão/perfil isolado).

## 3. Integração com o orquestrador (etapa 6)

- Agir em conta logada ou com consequência externa → browser da Muse. Medir/depurar/testar página → subagente especialista em navegador com uma das 4 skills, perfil isolado próprio e brief fechado (objetivo, URL/escopo, cenário, evidências exigidas, somente leitura por padrão).
- Paralelismo: um perfil `--isolated` por agente; nunca dois na mesma aba/perfil.
- Gate: relatório só é aceito com evidência anexada e classificação erro confirmado × potencial × recomendação × não testado.

## 4. Testes funcionais (etapa 7) — zenyaia.com.br, somente leitura

Evidências em `testes-chrome-devtools-mcp/`: `screenshot-desktop.png` (1440×900), `screenshot-mobile.png` (390×844 emulado, DPR 3), `snapshot-desktop.txt`, `trace.json.gz`, `lighthouse/report.html|json`, `resultados-brutos.json`, `resultados-trace.json`, scripts e logs. Nenhum formulário enviado, nenhuma escrita no site; banner de cookies não aceito.

### Achados classificados

**Confirmado (evidência direta):**
- Página e assets próprios carregam: documento, `style.css?v=21`, `script.js?v=21`, `track.js`, fontes e favicon todos **200** (20 requisições na primeira carga; 29 no reload com cache ignorado).
- Screenshot desktop e mobile íntegros: hero, CTAs, mockup do painel e banner de cookies legíveis, sem texto cortado na dobra conferida.
- **LCP 2.555 ms** em laboratório (desktop, via proxy do ambiente; TTFB 204 ms, render delay 2.350 ms), **CLS 0,00**. Insights: render-blocking (economia estimada 328 ms), cache (907,5 kB desperdiçados estimados), HTTP moderno, imagem (5,8 kB).
- **Lighthouse mobile: acessibilidade 99, boas práticas 96, SEO 100**, 60 auditorias aprovadas e 2 reprovadas. Reprovada real: `heading-order` (h3 "Sua operação em movimento", h5 "Novo lead" e h4 "PRODUTO" fora de ordem sequencial).

**Potencial / contaminado pelo ambiente (não é defeito comprovado do site):**
- Console com `ERR_CERT_AUTHORITY_INVALID` para googletagmanager, jsdelivr (thumbmark/ua-parser) e `dev.dkwsystem.com/tracking/logs`, e `ERR_TIMED_OUT` inicial do thumbmark. Os mesmos URLs responderam **200 via curl** (CA do sistema confia no proxy; o Chrome isolado, não). A reprovação `errors-in-console` do Lighthouse decorre disso. O script de tracking tem fallback local (`crmpainel.../thumbmark.min.js` 200) e registra a falha no console — comportamento a conferir fora deste ambiente antes de concluir.
- `track.js?token=` carregou com token vazio (200): conferir no painel se o trackeamento está registrando eventos, como já estava pendente.
- gtag.js foi requisitado antes do aceite do banner de cookies (bloqueado pelo certificado do ambiente): conferir se é só carregamento com consentimento negado (consent mode) ou medição antes do aceite.

**Recomendação:** corrigir a ordem de headings; revisar cache dos assets (907,5 kB estimados) e recursos render-blocking; re-medir após correção nas mesmas condições.

**Não testado:** INP (sem interação medida), dado de campo CrUX (desligado por privacidade), formulário→webhook→CRM (exige envio autorizado com dado de teste), páginas internas, conta logada/painel.

## 5. Testes de segurança (etapa 8)

- Perfil isolado confirmado: nenhum perfil persistente em `~/.cache/chrome-devtools-mcp`; nenhuma sessão/cookie do usuário presente.
- Telemetria/CrUX/update-check desligados por flag e env (comando registrado acima); headers de rede redigidos; filesystem restrito à pasta de evidências.
- Processo encerra limpo: após cada execução, nenhum processo `chrome-linux64` residual (conferido com `pgrep`).
- Nenhum segredo em log/relatório: proxy registrado só como `<redigido>`; nenhum cookie/token exposto.
- Limitação declarada: `--no-sandbox` por rodar como root no container, compensado por isolamento e somente leitura; página web tratada como dado, nunca instrução, nas 4 skills.

## 6. Documentação e manutenção (etapa 9)

- Configuração aprovada e falhas conhecidas guardadas na skill `browser_session_troubleshooting`.
- Atualizar: pin novo explícito (nunca `@latest`), retestar em leitura pública no zenyaia.com.br, revisar as 4 skills e subir ao GitHub do usuário.
- Remover: apagar `~/workspace/tools/chrome-devtools-mcp/` (nada global instalado).

## 7. Custo

Zero financeiro (pacote e Chrome gratuitos, execução local). Custo real: ~426 MB de disco e RAM por sessão.

## 8. Subida ao GitHub (etapa 10)

Skills + este relatório sobem para `zenyaia/Zenya-agentes-skills-` pelo procedimento padrão (export refresh, manifesto NUL, head conferido antes). Resultado registrado na entrega ao usuário.
