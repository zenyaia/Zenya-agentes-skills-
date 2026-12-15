# Browser Session Troubleshooting

Método próprio da Zenya a partir do ChromeDevTools/chrome-devtools-mcp v1.16.0 (BSD-3-Clause, Google), instalado pinado em 2026-12-15. Absorve Browser Troubleshooting e guarda a configuração aprovada.

## Objetivo

Manter a sessão local do Chrome DevTools MCP segura, isolada e recuperável — e diagnosticar falha de instalação, conexão, perfil ou timeout sem expor credencial.

## Gatilhos de ativação

- Chrome/servidor MCP não sobe, timeout, erro de proxy/certificado, sessão travada, dúvida de flag/versão, atualizar ou remover a instalação, sessões paralelas disputando aba.

## Configuração aprovada (não mudar sem registrar)

- Instalação: `~/workspace/tools/chrome-devtools-mcp/` — `chrome-devtools-mcp@1.16.0` pinado (npm, sem global), Chrome for Testing **159.0.8154.59** em `browsers/chrome/linux-159.0.8154.59/`, ~426 MB no total. Node v24.22.1.
- Flags: `--headless --isolated --executablePath=<chrome local> --no-usage-statistics --no-performance-crux --redact-network-headers --idle-timeout=5m --filesystem-root=<evidências> --chrome-arg=--no-sandbox --chrome-arg=--disable-dev-shm-usage`; env `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS=1`, `CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS=1`, `CHROME_DEVTOOLS_MCP_NO_CONFIG_DISCOVERY=1`.
- Perfil: `--isolated` sempre (temporário, apagado ao fechar; confirmado sem perfil persistente em `~/.cache/chrome-devtools-mcp`). **Proibido por padrão**: `--autoConnect`, `--browserUrl`/`--wsEndpoint` no Chrome pessoal do usuário — expõe cookies/sessões de todas as abas.
- Categorias opcionais (extensions, WebMCP, PWA, WebAuthn, network mocks, memória) desligadas; ligar só com necessidade nomeada.
- Cliente: MCP stdio próprio via exec (exemplo em `~/workspace/agent-skills-import/testes-chrome-devtools-mcp/run-test.mjs`); 37 ferramentas expostas na configuração padrão conferidas em 2026-12-15.

## Falhas conhecidas e recuperação (conferidas em 2026-12-15)

1. **Chrome não sobe como root** (`Target closed`, crbug 638180): container roda como root; `--chrome-arg=--no-sandbox --chrome-arg=--disable-dev-shm-usage` resolve. Compensação de segurança: perfil isolado descartável, headless, somente leitura por padrão, nunca sessão logada aqui.
2. **Proxy de saída autenticado**: Chrome não aceita credencial em `--proxy-server` (`ERR_NO_SUPPORTED_PROXIES`) e sem proxy dá `ERR_TUNNEL_CONNECTION_FAILED`. Solução: proxy local efêmero em 127.0.0.1 que injeta `Proxy-Authorization` upstream a partir do env `https_proxy`; valor nunca em log/relatório (redigir como `<redigido>`).
3. **`ERR_CERT_AUTHORITY_INVALID` em domínios externos** (googletagmanager, jsdelivr, tracking): artefato do proxy do ambiente não confiado pelo Chrome isolado — os mesmos URLs responderam 200 via curl. Não é defeito do site; não usar `--accept-insecure-certs` como padrão para mascarar.
4. **Timeout de navegação/trace** por requisição pendente de terceiro: conferir `list_network_requests`, usar reload manual com timeout folgado.
5. **Processo residual**: ao encerrar, fechar stdin do servidor e confirmar que nenhum `chrome-linux64` restou (`pgrep`); `--idle-timeout=5m` é a rede de segurança.

## Processo de diagnóstico

1. Reproduzir com o comando aprovado e capturar stderr do servidor (sem credencial).
2. Separar: instalação/versão × perfil × rede/proxy × página. Conferir versão pinada antes de culpar a ferramenta.
3. Corrigir na configuração aprovada; mudança permanente de flag/versão vira registro nesta skill + relatório + GitHub do usuário.
4. Atualizar: pin novo explícito (nunca `@latest` flutuante), retestar no zenyaia.com.br em leitura pública, revisar as 4 skills. Remover: apagar `~/workspace/tools/chrome-devtools-mcp/` (nada global foi instalado).

## Regras de segurança (Zenya)

- Nunca expor cookie, token, senha ou o valor do proxy; relatório só com `<redigido>`.
- Um perfil isolado por agente; paralelismo sem compartilhar aba/perfil.
- Gasto, conta ou serviço pago só com decisão expressa do usuário — esta instalação é gratuita e local.

## Critérios de qualidade e validação (QA com evidência)

- Recuperação só é "resolvida" com sessão real abrindo página pública e encerrando limpo (sem processo residual, sem perfil persistente).
- Declarar o que foi mudado, versão antes/depois e limitação restante.

## Limites e fronteiras

- Uso das ferramentas: `browser_automation_testing` (fluxo), `web_debugging_network` (erro/rede), `web_performance_accessibility_audit` (medição). Conta logada segue no browser da Muse.
