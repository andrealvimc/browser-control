# Native messaging

Este documento define o transporte entre a extensão, o native host e o bridge. É o ponto mais frágil da instalação — quase todo problema de "não conecta" nasce aqui.

## 1. Por que o fluxo é invertido

O Chrome só permite que a **extensão** inicie um host nativo (`chrome.runtime.connectNative`). Um cliente MCP, por outro lado, inicia o servidor como processo **stdio**. Não dá para ter os dois no mesmo processo:

- o host nativo usa `stdin`/`stdout` para falar com o Chrome;
- o servidor MCP usa `stdin`/`stdout` para falar com o cliente.

Por isso existem dois processos e um socket no meio:

```
OpenCode ──stdio──> bridge ──socket──> native host ──stdin/stdout──> extensão
```

## 2. Framing do native messaging

Cada mensagem é JSON UTF-8 precedido por **4 bytes little-endian** com o tamanho do corpo.

```
┌────────────┬─────────────────────────┐
│ uint32 LE  │ JSON UTF-8              │
│ length     │ {"id":"1","type":...}   │
└────────────┴─────────────────────────┘
```

Regras obrigatórias do host:

- Ler `stdin` em modo binário, acumulando até completar o tamanho declarado.
- Escrever em `stdout` **somente** mensagens do protocolo.
- Nunca usar `console.log` — qualquer byte extra corrompe o stream. Logs vão para `~/.browser-control/logs/native-host.log`.
- Encerrar quando `stdin` fechar (Chrome matou o processo).

Limites do Chrome:

| Direção | Limite |
|---|---|
| host → extensão | 1 MB por mensagem |
| extensão → host | até 4 GB por mensagem |

## 3. Manifesto do host

```json
{
  "name": "com.andrelvimc.browser_control",
  "description": "browser-control native bridge",
  "path": "/Users/voce/.browser-control/bin/native-host.cjs",
  "type": "stdio",
  "allowed_origins": ["chrome-extension://abcdefghijklmnopabcdefghijklmnop/"]
}
```

- `path` precisa ser **absoluto** e apontar para um arquivo estável — nunca para o cache do `npx`, que é limpo.
- `allowed_origins` contém o ID fixo da extensão.
- O Chrome lê os manifestos na inicialização: **reinicie o navegador** após instalar ou atualizar.

### Locais do manifesto

| Navegador | macOS | Linux | Windows |
|---|---|---|---|
| Chrome | `~/Library/Application Support/Google/Chrome/NativeMessagingHosts/` | `~/.config/google-chrome/NativeMessagingHosts/` | Registro `HKCU\Software\Google\Chrome\NativeMessagingHosts\` |
| Edge | `~/Library/Application Support/Microsoft Edge/NativeMessagingHosts/` | `~/.config/microsoft-edge/NativeMessagingHosts/` | Registro `HKCU\Software\Microsoft\Edge\NativeMessagingHosts\` |
| Brave | `~/Library/Application Support/BraveSoftware/Brave-Browser/NativeMessagingHosts/` | `~/.config/BraveSoftware/Brave-Browser/NativeMessagingHosts/` | Registro `HKCU\Software\BraveSoftware\Brave-Browser\NativeMessagingHosts\` |
| Arc | `~/Library/Application Support/Arc/User Data/NativeMessagingHosts/` | — | — |
| Vivaldi | `~/Library/Application Support/Vivaldi/NativeMessagingHosts/` | `~/.config/vivaldi/NativeMessagingHosts/` | Registro `HKCU\Software\Vivaldi\NativeMessagingHosts\` |

No Windows, o valor da chave é o caminho do JSON do manifesto, não do binário.

## 4. ID fixo da extensão

O `allowed_origins` exige um ID que só existe depois de carregar a extensão. Para não depender disso, fixamos o ID com o campo `key` no `manifest.json`:

```json
{
  "manifest_version": 3,
  "name": "browser-control",
  "key": "${EXTENSION_PUBLIC_KEY}",
  "permissions": ["nativeMessaging", "tabs", "scripting", "storage", "tabGroups"]
}
```

- `key` é a chave **pública** (SPKI em base64). Pode ser commitada.
- No arquivo real, `${EXTENSION_PUBLIC_KEY}` é substituído pela chave gerada no build (`pnpm keygen`).
- O ID é derivado dela e fica igual em dev, em outro computador e na Web Store.
- A chave **privada** correspondente (`*.pem`) nunca entra no repositório: só é usada para empacotar `.crx` localmente.

O instalador lê o ID da extensão a partir do `key` e escreve o `allowed_origins` correto.

## 5. Socket local

| Plataforma | Endereço padrão |
|---|---|
| macOS / Linux | `${TMPDIR}/browser-control-${USER}.sock` (fallback `/tmp/browser-control-${UID}.sock`) |
| Windows | `\\.\pipe\browser-control-<user>` |

- O bridge cria o socket com permissão `0600` (somente o usuário).
- macOS limita o caminho de socket a ~104 bytes; se `${TMPDIR}` for longo, o bridge usa `/tmp`.
- Se o socket já existir e estiver morto, o bridge remove antes de criar.
- O native host conecta com retry curto (5 × 250 ms); se falhar, encerra e o Chrome reabre na próxima tentativa da extensão.

### Handshake

Toda conexão começa com:

```json
{ "type": "hello", "protocol": 1, "role": "native-host", "version": "0.1.0", "token": "..." }
```

O bridge responde:

```json
{ "type": "hello-ok", "protocol": 1, "version": "0.1.0" }
```

- Versões incompatíveis encerram a conexão com `PROTOCOL_MISMATCH`.
- O `token` é gerado no install, salvo em `~/.browser-control/token` (`0600`) e lido pelo host e pelo bridge. Ele impede que outro processo local se passe pelo host.
- O token **não** é credencial de modelo e não deve ser commitado.

## 6. Envelope interno (socket)

```jsonc
// bridge → host
{ "id": "req_01", "type": "call", "tool": "browser_snapshot", "args": { "mode": "interactive" } }

// host → bridge
{ "id": "req_01", "type": "result", "ok": true, "data": { "tabId": 42, "text": "..." } }
{ "id": "req_01", "type": "result", "ok": false, "error": { "code": "STALE_REF", "message": "ref e42 não existe mais", "hint": "gere um novo snapshot" } }
```

Mensagens de controle: `hello`, `hello-ok`, `ping`, `pong`, `cancel` (com `id` alvo).

## 7. Instalação

```bash
npx browser-control install
```

O comando:

1. copia o native host para `~/.browser-control/bin/native-host.cjs` (versão estável);
2. gera o token e grava com permissão `0600`;
3. descobre o ID da extensão a partir do `key` do manifest;
4. escreve o manifesto nativo no diretório do navegador escolhido;
5. no Windows, grava a chave de registro;
6. imprime a instrução de reiniciar o Chrome.

Opções:

```
--browser chrome|edge|brave|arc|vivaldi|all
--extension-id <id>       # sobrescreve o ID detectado
--uninstall               # remove manifesto, token e binário
```

## 8. Diagnóstico

`npx browser-control doctor` verifica:

- manifesto presente e JSON válido;
- `path` existe, é absoluto e tem permissão de execução;
- `allowed_origins` bate com o ID da extensão carregada;
- token existe e tem modo `0600`;
- bridge responde no socket;
- handshake e versões;
- extensão conectada (`ping` pelo native messaging).

Saída esperada:

```
✓ manifest encontrado (Chrome)
✓ native host executável
✓ token com permissão 0600
✓ bridge escutando no socket
✓ extensão conectada (v0.1.0)
```

## 9. Erros comuns

| Erro | Causa | Correção |
|---|---|---|
| `Specified native messaging host not found` | manifesto ausente, nome errado ou Chrome não reiniciado | rodar `install` e reiniciar o navegador |
| `Access to the specified native messaging host is forbidden` | `allowed_origins` não bate com o ID | conferir o `key` e rodar `doctor` |
| `Native host has exited` | host crashou ou não achou o socket | ver log do host; confirmar que o bridge está rodando |
| `BRIDGE_DISCONNECTED` | cliente MCP não iniciou o bridge | revisar `opencode.json` |
| `PROTOCOL_MISMATCH` | versões diferentes | atualizar bridge, host e extensão juntos |

Mais casos em [troubleshooting.md](troubleshooting.md).
