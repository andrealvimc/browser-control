# browser-control

**Your real Chrome, driven by AI agents over MCP.**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Chrome](https://img.shields.io/badge/Chrome-MV3-4285F4.svg)](https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3)
[![MCP](https://img.shields.io/badge/MCP-stdio-6E56CF.svg)](https://modelcontextprotocol.io)

> **Status:** design specification (v0.1). Architecture and tool contract are settled; implementation starts at milestone [M0](docs/roadmap.md).

[Documentação em português](README.md) · [Full docs](docs/architecture.md)

`browser-control` gives MCP clients DOM-level control of the Chrome profile you already use. No screenshots, no coordinate guessing, no remote debugging port, no separate browser.

## Why

| | Computer use | browser-control |
|---|---|---|
| What the model sees | screenshot (1k–4k tokens) | accessibility tree with refs (200–800 tokens) |
| How it acts | `x, y` coordinate | `click(ref="e42")` |
| Typical failure | overlay, scroll, zoom | stale ref → fresh snapshot |
| Latency per step | 2–6 s | 0.3–1 s |
| Session | needs configuration | your logged-in profile |

## Architecture

```mermaid
flowchart LR
    A["MCP client<br/>+ model"] -- "MCP (stdio)" --> B["bridge<br/>MCP server + socket"]
    B -- "Unix socket / named pipe" --> C["native host<br/>launched by Chrome"]
    C -- "native messaging" --> D["Extension<br/>service worker"]
    D -- "messages" --> E["Content script<br/>snapshot + actions"]
    E -- "DOM + a11y tree" --> F["Page"]
    D -. "chrome.debugger (optional)" .-> F
```

The extension never talks to a model and holds no API keys. It exposes browser tools; the agent runtime stays in your client.

## Tools

`browser_snapshot`, `browser_click`, `browser_type`, `browser_press_key`, `browser_select_option`, `browser_hover`, `browser_scroll`, `browser_navigate`, `browser_navigate_back`, `browser_tabs`, `browser_wait_for`, `browser_file_upload`, `browser_take_screenshot`, `browser_console_messages`, `browser_network_requests`, `browser_handle_dialog`, `browser_batch`.

Names and semantics follow Playwright MCP so models recognize the contract out of the box. See [docs/tools.md](docs/tools.md).

## Install

```bash
npx browser-control install
npx browser-control doctor
# restart Chrome and reload the extension
```

`opencode.json`:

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

## Security

- Per-site permissions enforced by the extension, not by the model
- Deterministic confirmation for destructive actions (pay, send, delete, post)
- No API keys in the browser
- No stealth mode; controlled tabs stay visible and grouped
- Action audit log without page content

See [docs/security.md](docs/security.md).

## Requirements

Chrome/Edge/Brave (MV3), Node.js 20+, an MCP client, and a model with tool calling (target: `deepseek-flash`).

## License

[MIT](LICENSE) © 2026 André Alvim

Not affiliated with Google, Anthropic or DeepSeek. "Chrome" is a trademark of Google LLC.
