# Roadmap

Legenda: 🟢 concluído · 🟡 em andamento · ⚪ planejado · 🔴 bloqueado

## Visão

Chegar a uma v1 em que um agente com `deepseek-flash` consiga executar tarefas reais em aplicações web densas (ClickUp, Notion, CRMs, ERPs) com latência baixa, sem computer use e sem credenciais no navegador.

O escopo é **somente o controle do navegador**. Agente, chat, memória e prompt ficam no cliente MCP.

## M0 — Fundação

**Status:** 🟡 em andamento

- [x] Especificação de arquitetura, protocolo e ferramentas
- [x] README, docs e política de segurança
- [ ] Monorepo (`extension`, `bridge`, `native-host`, `shared`)
- [ ] ID fixo da extensão via `manifest.key`
- [ ] Instalador do native host (Chrome, Edge, Brave)
- [ ] `doctor` com diagnóstico de manifest, token, socket e handshake
- [ ] `browser_tabs` funcionando de ponta a ponta no OpenCode
- [ ] CI de lint, testes e gitleaks

**Aceite:** no OpenCode, `chrome_browser_tabs` lista as abas abertas e cria uma nova; `doctor` passa em macOS e Linux.

## M1 — Núcleo de interação

**Status:** ⚪ planejado

- [ ] Snapshot com refs (DOM + a11y, viewport-first, poda e cap)
- [ ] `browser_click`, `browser_type`, `browser_press_key`
- [ ] `browser_navigate`, `browser_navigate_back`, `browser_scroll`
- [ ] Refs por frame (`f2:e12`) e roteamento
- [ ] Shadow DOM aberto
- [ ] Erros tipados com `hint`
- [ ] Invalidação de refs em navegação e novo snapshot
- [ ] Página de fixtures e testes e2e

**Aceite:** criar uma tarefa no ClickUp usando apenas snapshot, click, type e wait; nenhum clique em elemento errado; `STALE_REF` sempre com dica útil.

## M2 — Fluxos reais

**Status:** ⚪ planejado

- [ ] Multi-abas: `list`, `new`, `close`, `select`, `group`
- [ ] Tab group por sessão, visível ao usuário
- [ ] `browser_wait_for` com `MutationObserver`
- [ ] `browser_select_option`, `browser_hover`
- [ ] `browser_console_messages` e `browser_network_requests`
- [ ] `browser_batch` (até 25 ações, um round-trip)
- [ ] Fila por aba e cancelamento
- [ ] Snapshot `diff`

**Aceite:** preencher um formulário de 10 campos em um único `browser_batch`; ler erros de console de uma SPA; alternar entre duas abas sem perder refs.

## M3 — CDP opcional

**Status:** ⚪ planejado

- [ ] Permissão `debugger` como opcional, ativada no popup
- [ ] `browser_take_screenshot` (viewport e full-page)
- [ ] `browser_file_upload` com `DOM.setFileInputFiles`
- [ ] Teclas reais via `Input.dispatchKeyEvent`
- [ ] `browser_handle_dialog` via `Page.javascriptDialogOpening`
- [ ] Shadow roots fechados e `canvas`
- [ ] Tratamento de políticas corporativas que bloqueiam o debugger

**Aceite:** anexar um PDF a um formulário real; capturar full-page; fechar um `confirm()` sem travar o loop.

## M4 — Robustez e distribuição

**Status:** ⚪ planejado

- [ ] Popup de permissões por site, pastas de upload e confirmações
- [ ] Fluxo de confirmação de ações destrutivas
- [ ] Auditoria local com exportação
- [ ] Reconexão automática com backoff e estados claros
- [ ] Suporte a Edge, Brave, Arc, Vivaldi e Opera
- [ ] Empacotamento e publicação (Web Store + npm)
- [ ] Documentação em inglês completa
- [ ] Benchmarks de latência, tokens e taxa de sucesso

**Aceite:** instalar em uma máquina limpa em menos de 5 minutos; nenhuma ação destrutiva sem confirmação; reconexão após suspensão do notebook.

## Depois da v1

- Bridge remoto (SSH/container) com autenticação
- Suporte a múltiplos perfis simultâneos
- Gravação de sessão em GIF para depuração
- Integração com WebMCP, quando estável
- Contrato de ferramentas versionado (`v1`, `v2`)

## Não-objetivos

- Interface de chat dentro do navegador
- Execução de código arbitrário por padrão
- Automação oculta, spoofing ou bypass de captcha
- Suporte a Firefox

## Versionamento

- `0.x`: contrato pode mudar; mudanças comunicadas no changelog.
- `1.0`: contrato estável; quebra de compatibilidade exige nova versão de protocolo (`protocol: 2`).
- Bridge, host e extensão compartilham a mesma versão de protocolo e recusam handshake incompatível.
