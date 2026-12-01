# Arquitetura

Este documento descreve a arquitetura-alvo do `browser-control`. Ele é normativo para a v0.x: mudanças aqui exigem atualização do contrato em [tools.md](tools.md) e do protocolo em [native-messaging.md](native-messaging.md).

## 1. Princípios

1. **A extensão não pensa.** Nenhum modelo, prompt ou chave de API dentro do navegador. O cérebro fica no cliente MCP.
2. **DOM antes de pixels.** Snapshot semântico com refs é o caminho padrão; screenshot é exceção.
3. **Determinismo nas bordas.** Permissões, confirmações e limites são aplicados por código, não pelo modelo.
4. **Visível por padrão.** Nada de automação oculta ou stealth.
5. **Contrato estável.** Ferramentas seguem os nomes do Playwright MCP para maximizar compatibilidade com modelos e clientes.
6. **Falha explícita.** Erro sempre tem código, mensagem curta e dica de próximo passo.

## 2. Componentes

| Componente | Processo | Responsabilidade |
|---|---|---|
| **Cliente MCP** | OpenCode, Claude Code, Cursor… | roda o modelo, decide as chamadas |
| **bridge** | Node, iniciado pelo cliente | servidor MCP (`tools/list`, `tools/call`), socket local, timeouts, roteamento |
| **native host** | Node, iniciado pelo Chrome | framing do native messaging, ponte stdin/stdout ↔ socket |
| **extensão — service worker** | Chrome | abas, permissões, refs por frame, debugger opcional, reconexão |
| **extensão — content script** | Chrome, por frame | snapshot, ações, observação de mutações |
| **página** | Chrome | alvo |

O bridge e o native host são separados por necessidade: o Chrome só permite que a **extensão** inicie o host nativo, e o host nativo usa stdin/stdout para o protocolo — logo, ele não pode também ser o servidor MCP stdio do cliente.

## 3. Fluxo de uma chamada

```mermaid
sequenceDiagram
    participant M as Modelo (DeepSeek)
    participant C as Cliente MCP
    participant B as bridge
    participant H as native host
    participant S as Service worker
    participant P as Content script

    M->>C: tool_call browser_snapshot
    C->>B: tools/call (stdio)
    B->>H: JSON pelo socket
    H->>S: native messaging
    S->>P: snapshot(frame)
    P-->>S: árvore + refs
    S-->>H: resultado
    H-->>B: resultado
    B-->>C: tools/call result
    C-->>M: snapshot com refs
    M->>C: tool_call browser_click ref=e42
    C->>B: tools/call
    B->>H: JSON pelo socket
    H->>S: native messaging
    S->>P: click(e42)
    P-->>S: ok + diff do DOM
    S-->>H: resultado
    H-->>B: resultado
    B-->>C: result
    C-->>M: "clicado; URL mudou"
```

## 4. Por que um bridge, e não só a extensão

- Clientes MCP iniciam servidores **stdio**; a extensão não pode ser iniciada dessa forma.
- O Chrome inicia o host nativo, não o cliente. O socket desacopla os dois ciclos de vida.
- O bridge é o lugar natural para: validação de schema, timeouts, fila por aba, correlação de requisições e logs.
- O bridge **não** toma decisões de negócio nem guarda estado de página.

## 5. Ciclo de vida e reconexão

```mermaid
stateDiagram-v2
    [*] --> Desconectado
    Desconectado --> Conectando: connectNative()
    Conectando --> Conectado: hello + versão
    Conectando --> Desconectado: host ausente / bridge offline
    Conectado --> Desconectado: SW encerrado / Chrome fechado
    Desconectado --> Desconectado: backoff (1s, 2s, 5s, 10s, 30s)
```

- O service worker pode ser encerrado pelo Chrome a qualquer momento. Ele **não** guarda trabalho pendente.
- Ao acordar, tenta reconectar; o popup mostra `Conectado`, `Bridge offline` ou `Extensão não carregada`.
- Requisições em voo quando a conexão cai retornam `BRIDGE_DISCONNECTED`, nunca ficam penduradas.
- O bridge fecha requisições órfãs após `ACTION_TIMEOUT`.

## 6. Limites e tempos

| Item | Valor |
|---|---|
| Mensagem host → extensão | 1 MB (limite do Chrome) |
| Mensagem extensão → host | até 4 GB (limite do Chrome) |
| Timeout de ação | 10 s |
| Timeout de navegação | 30 s |
| Timeout de `wait_for` | 10 s (configurável até 60 s) |
| Timeout do bridge por tool call | 60 s |
| Tamanho padrão do snapshot | 20 000 caracteres |
| Passos em um `browser_batch` | 25 |

Consequência prática: **nada grande trafega do host para a extensão**. Upload envia apenas caminhos; o CDP lê o arquivo do disco. Screenshot sai da extensão (direção permitida) e é gravada pelo bridge em arquivo temporário.

## 7. Modelo de execução

- **Service worker**: registro de abas, checagem de permissão, mapa `tabId/frameId → refs`, sessões de debugger, handshake e reconexão.
- **Content script**: injetado por `chrome.scripting` em `all_frames`, `run_at: document_idle`, mundo isolado. Mantém um `WeakMap<Element, ref>` e um `Map<ref, Element>` por snapshot.
- **Frames**: refs têm prefixo de frame (`f2:e12`). O SW roteia a ação para o frame correto via `chrome.tabs.sendMessage({frameId})`.
- **Shadow DOM**: roots abertos são percorridos. Roots fechados exigem CDP (`DOM.getDocument` com `pierce: true`).
- **Diálogos JS**: um shim no mundo principal reporta `alert/confirm/prompt` e evita que a página bloqueie o loop.

## 8. Snapshot e refs

O snapshot é uma representação textual podada da árvore de acessibilidade + DOM:

```
# app.clickup.com/9012/home
- navigation "Principal"
  - link "Home" [ref=e3]
  - link "Tarefas" [ref=e4]
- heading "Minhas tarefas" [level=1]
- textbox "Buscar" [ref=e12]
- list "Tarefas"
  - listitem "Corrigir bug do login" [ref=e21]
    - button "Concluir" [ref=e22]
```

Regras:

- Refs são atribuídas apenas a elementos acionáveis ou editáveis.
- Nome acessível vem de `aria-label`, `aria-labelledby`, `<label>`, `alt`, `title` ou texto visível, nessa ordem.
- Estados incluídos: `checked`, `selected`, `disabled`, `expanded`, `pressed`, `required`, `readonly`.
- Valores são incluídos, exceto `input[type=password]` (mascarado).
- Elementos invisíveis (`display:none`, `visibility:hidden`, `opacity:0`, tamanho zero, `aria-hidden`) são omitidos.
- Elementos fora da viewport são mantidos, mas marcados com `[offscreen]`; a ordem prioriza a viewport.
- Listas longas colapsam: `… 42 itens adicionais`.
- Refs expiram no próximo snapshot ou em navegação. Ação com ref expirada retorna `STALE_REF` com dica para gerar novo snapshot.

Modos:

| Modo | Conteúdo | Uso |
|---|---|---|
| `interactive` | só elementos acionáveis + rótulos próximos | clicar e preencher |
| `content` | interativos + texto legível | ler e extrair |
| `full` | tudo, incluindo estrutura | depuração |

## 9. Ações

- **Click**: `scrollIntoView` centralizado, checagem de overlay via `elementFromPoint`, sequência `pointerdown → mousedown → mouseup → click`, fallback para `.click()`.
- **Type**: foco, seleção, setter nativo da classe (`HTMLInputElement.prototype.value`) + eventos `input`/`change`, para funcionar com React e Vue. `contenteditable` usa `InputEvent`/`insertText`.
- **Select**: valor + evento `change`; combobox customizado é tratado como click + escolha no snapshot seguinte.
- **Upload**: `DOM.setFileInputFiles` via CDP; sem debugger, retorna `UNSUPPORTED`.
- **Dialog**: `Page.javascriptDialogOpening` + `Page.handleJavaScriptDialog` via CDP; fallback com shim no mundo principal.
- **Teclas**: eventos sintéticos por padrão; CDP `Input.dispatchKeyEvent` quando disponível.

## 10. Decisões e trade-offs

| Decisão | Alternativa descartada | Motivo |
|---|---|---|
| Extensão no perfil real | navegador próprio com CDP | mantém login, cookies e extensões do usuário |
| Native messaging | WebSocket local | sem porta aberta, host validado por ID de extensão |
| Snapshot com refs | seletores CSS | refs sobrevivem a mudanças de layout e evitam ambiguidade |
| Ferramentas no padrão Playwright MCP | contrato próprio | modelos já conhecem os nomes e a semântica |
| Sem modelo na extensão | side panel com agente | menos superfície, menos custo, menos risco de segurança |
| Screenshot sob demanda | visão sempre | custo e latência menores; DOM é mais preciso para agir |

## 11. Fora de escopo

- Chat ou interface de agente dentro do navegador
- Execução de código arbitrário (`evaluate`) habilitada por padrão
- Automação oculta, fingerprint spoofing ou bypass de captcha
- Sincronização em nuvem de sessões ou histórico
- Suporte a Firefox (o protocolo é específico de Chromium)
