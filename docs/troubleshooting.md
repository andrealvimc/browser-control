# Troubleshooting

## Diagnóstico rápido

```bash
npx browser-control doctor
```

Se o `doctor` não resolver, siga a ordem: **manifesto → token → socket → extensão → cliente MCP**.

## Sintomas e correções

### `Specified native messaging host not found`

O Chrome não achou o manifesto do host.

- Rode `install` de novo e confirme o caminho do JSON.
- Reinicie o Chrome (ele lê manifestos só na inicialização).
- Verifique se o nome no manifesto é exatamente `com.andrelvimc.browser_control`.
- No Windows, confira a chave `HKCU\Software\Google\Chrome\NativeMessagingHosts\com.andrelvimc.browser_control`.

### `Access to the specified native messaging host is forbidden`

O `allowed_origins` não corresponde ao ID da extensão carregada.

- Abra `chrome://extensions` e copie o ID.
- Compare com o `allowed_origins` do manifesto.
- Se você carregou uma build sem o campo `key`, o ID é aleatório. Use a build oficial ou rode o `install --extension-id <id>`.

### `Native host has exited`

O host subiu e morreu.

- O bridge está rodando? `opencode mcp list` deve mostrar `connected`.
- Veja `~/.browser-control/logs/native-host.log`.
- Se aparecer `ENOENT` ou `ECONNREFUSED`, o socket não existe: o cliente MCP não iniciou o bridge.
- Verifique permissões do token (`0600`).

### `BRIDGE_DISCONNECTED`

A extensão não fala com o bridge.

- Confirme o comando no `opencode.json` (caminho do `node`/`npx`).
- Rode o bridge manualmente para ver o erro:

```bash
npx browser-control --verbose
```

- Em macOS, verifique se `${TMPDIR}` é muito longo; o bridge cai para `/tmp` automaticamente, mas confirme no log.

### `EXTENSION_DISCONNECTED` / `Receiving end does not exist`

O service worker dormiu ou a extensão foi recarregada.

- Abra o popup e clique em **Reconectar**.
- Recarregue a extensão em `chrome://extensions`.
- O cliente MCP pode precisar ser reiniciado para reabrir a sessão.

### Ferramentas não aparecem no cliente

- `opencode mcp list` mostra `chrome`?
- Com Code Mode ativo, as ferramentas ficam em `tools.chrome.*`; com `codemode: false`, diretas.
- Reinicie o cliente após mudar a configuração.
- Confira se o servidor não está `disabled`.

### `STALE_REF`

A página mudou depois do snapshot.

- Gere um novo `browser_snapshot`.
- Em SPA, prefira `browser_wait_for` antes de agir.
- Não reutilize refs entre navegações.

### `PERMISSION_DENIED` / `ORIGIN_NOT_ALLOWED`

- A origem não está na allowlist. Abra o popup e libere o site.
- Para iframes, a origem do frame também precisa de permissão.
- Upload: confira a pasta permitida e a lista de extensões bloqueadas.

### `UNSUPPORTED` no upload

`browser_file_upload` exige `chrome.debugger`.

- Ative **Controle avançado (CDP)** no popup.
- Aceite o aviso do Chrome.
- Feche o DevTools: ele pode impedir a anexação do debugger.

### `DIALOG_OPEN`

Há um `alert`, `confirm` ou `prompt` bloqueando a página.

```json
{ "tool": "browser_handle_dialog", "args": { "accept": true } }
```

Se o diálogo for de outra origem ou de um iframe, ele pode não ser interceptável; feche manualmente.

### `PAGE_BLOCKED`

`chrome://`, `chrome-extension://`, Chrome Web Store e `file://` são bloqueados por política.

- Use uma URL `http(s)`.
- Para arquivos locais, sirva por `http://localhost`.

### Página não carrega / `NAV_TIMEOUT`

- Verifique a URL e a conexão.
- Aumente o timeout com `browser_wait_for`.
- Sites com anti-bot podem exigir intervenção humana; o agente deve pausar.

### Ação clica no lugar errado

- Gere um snapshot novo e confira a ref.
- Verifique overlay, modal ou cookie banner.
- Use `browser_scroll` para trazer o elemento à viewport.
- Em último caso, use `browser_hover` para revelar o elemento.

### Chrome mostra “está sendo controlado”

É o aviso normal do `chrome.debugger`. Ele só aparece quando o CDP está ativo. Feche o DevTools e/ou desative o controle avançado no popup.

### Funciona no Chrome, mas não no Edge/Brave

Cada navegador tem seu próprio diretório de manifestos. Rode:

```bash
npx browser-control install --browser all
```

E reinicie o navegador em questão.

### macOS: instalação não persiste após reiniciar

- Confirme que o manifesto está em `~/Library/Application Support/Google/Chrome/NativeMessagingHosts/`.
- O binário em `~/.browser-control/bin/` não pode ser movido nem apagado.
- iCloud Drive e pastas sincronizadas podem alterar permissões; mantenha fora delas.

## Coletando informações para abrir uma issue

```bash
npx browser-control doctor --json > doctor.json
npx browser-control --version
```

Inclua:

- sistema operacional e versão do navegador;
- versões de bridge, host e extensão;
- trecho relevante do log (sem conteúdo de página);
- passos para reproduzir.

**Nunca** anexe cookies, tokens, dumps de perfil ou capturas com dados sensíveis.

## Reset completo

```bash
npx browser-control install --uninstall --browser all
rm -rf ~/.browser-control
# recarregue a extensão em chrome://extensions
npx browser-control install --browser chrome
# reinicie o Chrome
```
