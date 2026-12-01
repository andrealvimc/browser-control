# browser-control

**Seu Chrome real, controlado por agentes de IA via MCP.**

[![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-blue.svg)](LICENSE)
[![Chrome](https://img.shields.io/badge/Chrome-MV3-4285F4.svg)](https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3)
[![MCP](https://img.shields.io/badge/MCP-stdio-6E56CF.svg)](https://modelcontextprotocol.io)
[![Status](https://img.shields.io/badge/status-especifica%C3%A7%C3%A3o-orange.svg)](docs/roadmap.md)

> **Status:** este repositório está na fase de **especificação (v0.1)**. A arquitetura e o contrato das ferramentas estão fechados; a implementação começa no marco [M0](docs/roadmap.md).

---

## O problema

Agentes que controlam o navegador por **computer use** (screenshot + coordenada) são lentos e frágeis: cada passo envia uma imagem, o modelo adivinha onde clicar, erra por causa de um overlay, tira outra foto. Em aplicações densas como ClickUp, Notion ou CRMs, isso vira dezenas de segundos por tarefa e um custo alto de tokens.

A diferença não está no modelo. Está na **camada de percepção**.

| | Computer use | browser-control |
|---|---|---|
| O que o modelo recebe | screenshot (1k–4k tokens) | árvore DOM/acessibilidade com refs (200–800 tokens) |
| Como age | coordenada `x, y` | `click(ref="e42")` |
| Erro típico | overlay, scroll, zoom, tema | ref expirada → novo snapshot |
| Latência por passo | 2–6 s | 0,3–1 s |
| Custo por tarefa | alto | centavos |
| Login e sessão | depende de configuração | usa o perfil que já está aberto |

O `browser-control` não é um agente. É o **braço** do navegador: um servidor MCP que expõe snapshot, clique, digitação, abas, upload e download. O cérebro — DeepSeek, Claude, GPT, o que você quiser — roda no cliente, onde você já trabalha.

## Como funciona

```mermaid
flowchart LR
    A["OpenCode / Claude Code<br/>+ DeepSeek"] -- "MCP (stdio)" --> B["bridge<br/>servidor MCP + socket"]
    B -- "Unix socket / named pipe" --> C["native host<br/>lançado pelo Chrome"]
    C -- "native messaging" --> D["Extensão<br/>service worker"]
    D -- "mensagens" --> E["Content script<br/>snapshot + ações"]
    E -- "DOM + a11y tree" --> F["Página"]
    D -. "chrome.debugger (opcional)" .-> F
```

1. O cliente MCP inicia o **bridge** e descobre as ferramentas.
2. A extensão chama `chrome.runtime.connectNative()` e o Chrome lança o **native host**.
3. O native host conecta no socket do bridge e vira um cano JSON.
4. Cada `tools/call` percorre o caminho inverso até o content script.
5. O content script gera um snapshot com **refs** estáveis e executa a ação.

Detalhes em [docs/architecture.md](docs/architecture.md) e [docs/native-messaging.md](docs/native-messaging.md).

## Ferramentas

O contrato segue os nomes e a semântica do Playwright MCP para que os modelos reconheçam o padrão sem prompt adicional.

| Ferramenta | O que faz |
|---|---|
| `browser_snapshot` | Snapshot da página com refs, modo `interactive`/`content`/`full` |
| `browser_click` | Clica em um elemento por ref |
| `browser_type` | Digita em um campo (compatível com React/Vue) |
| `browser_press_key` | Pressiona uma tecla, opcionalmente focando um ref |
| `browser_select_option` | Seleciona opções em `<select>` nativo |
| `browser_hover` | Move o mouse sobre um elemento |
| `browser_scroll` | Rola a página ou um container |
| `browser_navigate` | Abre uma URL na aba atual ou em outra |
| `browser_navigate_back` | Volta no histórico |
| `browser_tabs` | Lista, cria, fecha, seleciona e agrupa abas |
| `browser_wait_for` | Espera texto, seletor, URL ou tempo |
| `browser_file_upload` | Anexa arquivos a um `<input type="file">` |
| `browser_take_screenshot` | Captura visível ou página inteira |
| `browser_console_messages` | Lê o console da página |
| `browser_network_requests` | Lê requisições de rede |
| `browser_handle_dialog` | Aceita ou dispensa `alert`/`confirm`/`prompt` |
| `browser_batch` | Executa várias ações em um único round-trip |

Referência completa, parâmetros e códigos de erro: [docs/tools.md](docs/tools.md).

## Segurança

- **Permissão por site.** A extensão só age em origens aprovadas pelo usuário; o modelo não consegue conceder acesso.
- **Ações destrutivas exigem confirmação.** Pagar, enviar, deletar e postar passam por um diálogo determinístico, não pela boa vontade do modelo.
- **Sem chave de API na extensão.** Nenhuma credencial de modelo fica no navegador.
- **Nada de stealth.** A aba controlada fica visível e agrupada; você vê o que está acontecendo.
- **Auditoria.** Toda ação registra ferramenta, ref, URL e horário — sem armazenar conteúdo de página.
- **Conteúdo de página é dado não confiável.** Proteção contra prompt injection em [docs/security.md](docs/security.md).

## Requisitos

- Chrome, Edge, Brave, Arc, Vivaldi ou Opera (base Chromium, MV3)
- Node.js 20+
- Um cliente MCP: [OpenCode](https://opencode.ai), Claude Code, Cursor ou outro
- Um modelo com tool calling (o alvo principal é `deepseek-flash`)

## Instalação

> A v0.1 ainda não foi publicada. O fluxo abaixo é o alvo do marco M0.

```bash
# 1. instala o manifest nativo e aponta para o binário estável
npx browser-control install

# 2. valida manifest, ID da extensão, socket e versões
npx browser-control doctor

# 3. reinicie o Chrome e recarregue a extensão
```

No `opencode.json`:

```jsonc
{
  "mcp": {
    "servers": {
      "chrome": {
        "type": "local",
        "command": ["npx", "-y", "browser-control"],
        "codemode": false
      }
    }
  }
}
```

Guia completo (macOS, Linux, Windows, Edge, Brave): [docs/install.md](docs/install.md).

## Roadmap

| Marco | Entrega | Status |
|---|---|---|
| **M0** | Monorepo, ID fixo, instalação + `doctor`, `browser_tabs` no OpenCode | 🟡 em andamento |
| **M1** | Snapshot, click, type, navigate, scroll, refs e erros tipados | ⚪ planejado |
| **M2** | Multi-abas, tab groups, wait, console, network, batch | ⚪ planejado |
| **M3** | CDP opcional: screenshot full-page, upload, teclas reais, dialogs | ⚪ planejado |
| **M4** | UX de permissões, confirmações, auditoria, docs, Edge/Brave | ⚪ planejado |

Critérios de aceite em [docs/roadmap.md](docs/roadmap.md).

## Estrutura planejada

> Nenhum código de runtime existe ainda neste repositório — os pacotes abaixo são criados no M0. Por enquanto, `docs/` é o conteúdo real.

```
browser-control/
├── docs/                 # arquitetura, protocolo, ferramentas, segurança
├── packages/
│   ├── extension/        # MV3 + WXT + TypeScript
│   ├── bridge/           # servidor MCP + socket
│   ├── native-host/      # framing e ponte com o Chrome
│   └── shared/           # schemas zod e tipos
├── CONTRIBUTING.md
├── SECURITY.md
└── LICENSE
```

## FAQ

**Preciso de uma chave de API do DeepSeek?**  
Não na extensão. O modelo roda no seu cliente MCP (OpenCode, Claude Code etc.), que já tem a própria configuração de provedor.

**Funciona com Claude Code?**  
Sim. Qualquer cliente MCP compatível consegue usar. A configuração muda, o contrato é o mesmo.

**Usa o meu perfil logado?**  
Sim — é o ponto principal. A extensão age na sua janela normal, com as sessões que você já tem.

**Por que não usar `chrome-devtools-mcp`?**  
Ele é ótimo, mas trabalha via CDP e/ou instância própria de navegador. Aqui a extensão roda no seu perfil, sem porta de debug, com permissão por site e sem o aviso de "controle remoto".

**A extensão vê minhas senhas?**  
Ela consegue ler o DOM das páginas permitidas. Campos de senha são mascarados no snapshot, e o conteúdo vai para o provedor de modelo que você escolher. Veja [docs/security.md](docs/security.md).

**Funciona em iframe e shadow DOM?**  
Sim para iframes com permissão na origem e shadow roots abertos. Shadow roots fechados exigem CDP.

## Licença

[MIT](LICENSE) © 2026 André Alvim

Este projeto não é afiliado ao Google, à Anthropic ou à DeepSeek. "Chrome" é uma marca do Google LLC.
