# Instalação

## Requisitos

| Item | Versão |
|---|---|
| Chrome, Edge, Brave, Arc, Vivaldi ou Opera | base Chromium com MV3 |
| Node.js | 20 ou superior |
| Cliente MCP | OpenCode, Claude Code, Cursor ou equivalente |
| Modelo com tool calling | alvo: `deepseek-flash` |

> A v0.1 ainda não está publicada no npm nem na Web Store. Até lá, use a instalação a partir do código-fonte na seção [Desenvolvimento](#desenvolvimento).

## 1. Instalar o bridge

```bash
npx browser-control install --browser chrome
```

O instalador:

- copia o native host para `~/.browser-control/bin/native-host.cjs`;
- gera o token local em `~/.browser-control/token` (modo `0600`);
- escreve o manifesto nativo com o ID fixo da extensão;
- no Windows, grava a chave de registro.

Para vários navegadores:

```bash
npx browser-control install --browser all
```

## 2. Carregar a extensão

1. Abra `chrome://extensions`.
2. Ative **Modo do desenvolvedor**.
3. Clique em **Carregar sem compactação**.
4. Selecione `packages/extension/.output/chrome-mv3`.
5. Fixe o ícone na barra.

O ID exibido deve ser o mesmo do `allowed_origins`. Se não for, rode:

```bash
npx browser-control doctor
```

## 3. Reiniciar o navegador

O Chrome lê manifestos nativos apenas na inicialização. **Feche todas as janelas e abra de novo.**

## 4. Configurar o OpenCode

`opencode.json` (global ou do projeto):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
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

- `codemode: false` expõe as ferramentas diretamente. Com o padrão (`true`), elas aparecem agrupadas em `tools.chrome.*`.
- As ferramentas passam a ser chamadas `chrome_browser_snapshot`, `chrome_browser_click`, etc.

Verifique:

```bash
opencode mcp list
# ✓ chrome  connected
```

## 5. Configurar o Claude Code

```bash
claude mcp add chrome -- npx -y browser-control
```

Ou no `.mcp.json` do projeto:

```json
{
  "mcpServers": {
    "chrome": {
      "command": "npx",
      "args": ["-y", "browser-control"]
    }
  }
}
```

## 6. Primeiro uso

1. Abra um site que queira controlar.
2. Clique no ícone da extensão e **libere o site**.
3. No OpenCode/Claude Code, peça algo simples:

> “Abra o ClickUp, gere um snapshot e me diga quais tarefas estão na lista.”

4. Aprove a primeira ação se for pedido.
5. Confira o status no popup: `Conectado`.

## 7. Verificação

```bash
npx browser-control doctor
```

```
✓ manifest encontrado (Chrome)
✓ native host executável
✓ token com permissão 0600
✓ bridge escutando no socket
✓ extensão conectada (v0.1.0)
```

## Desenvolvimento

```bash
git clone https://github.com/andrealvimc/browser-control.git
cd browser-control
pnpm install
pnpm build
pnpm dev          # extensão com HMR (WXT)
pnpm test
```

Para registrar o host apontando para o build local:

```bash
node packages/bridge/dist/index.js install --dev
```

## Atualização

```bash
npx browser-control install --browser chrome   # atualiza o host
# recarregue a extensão em chrome://extensions
# reinicie o Chrome
```

Bridge, host e extensão devem ter a **mesma versão de protocolo**. O handshake recusa combinações incompatíveis (`PROTOCOL_MISMATCH`).

## Desinstalação

```bash
npx browser-control install --uninstall --browser all
```

Depois remova a extensão em `chrome://extensions`. O diretório `~/.browser-control` (token, binário e logs) pode ser apagado.

## Windows

- O manifesto é registrado em `HKCU\Software\Google\Chrome\NativeMessagingHosts\com.andrelvimc.browser_control`.
- O valor aponta para o **JSON**, não para o `.cjs`.
- Se o PowerShell bloquear scripts, rode o install em um terminal comum (`cmd`) ou ajuste a Execution Policy.
- O socket é um named pipe: `\\.\pipe\browser-control-<usuario>`.

## Linux

- O Chrome pode exigir `--no-sandbox` em alguns ambientes corporativos; isso é uma decisão sua e reduz isolamento.
- `~/.config/google-chrome/NativeMessagingHosts/` precisa existir; o instalador cria.
- Flatpak/Snap têm diretórios próprios — instale o host dentro do sandbox correspondente ou use a versão nativa do navegador.

## Privacidade

O conteúdo das páginas que você liberar é enviado ao provedor de modelo configurado **no seu cliente MCP**. O `browser-control` não envia dados para nenhum servidor próprio e não coleta telemetria. Veja [security.md](security.md).
