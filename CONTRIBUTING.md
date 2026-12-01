# Contribuindo

Obrigado pelo interesse. Este projeto está em fase de especificação — discussões de arquitetura são tão valiosas quanto código.

## Antes de abrir uma issue

- Procure uma issue existente com o mesmo tema.
- Para vulnerabilidades, **não** abra issue: use [SECURITY.md](SECURITY.md).
- Para mudanças grandes (novas ferramentas, transporte, permissões), abra uma issue de proposta primeiro. Evita retrabalho.

## Fluxo

```bash
git clone https://github.com/andrealvimc/browser-control.git
cd browser-control
pnpm install
pnpm build
pnpm test
```

1. Crie um branch: `feat/<tema>`, `fix/<tema>` ou `docs/<tema>`.
2. Faça commits pequenos e com mensagem no padrão [Conventional Commits](https://www.conventionalcommits.org/):
   - `feat(extension): snapshot de shadow DOM aberto`
   - `fix(bridge): timeout ao reconectar o socket`
   - `docs(security): política de confirmação de upload`
3. Abra o PR descrevendo **o que muda**, **por que** e **como testar**.
4. Preencha o checklist do PR.

## Padrões

- TypeScript estrito (`strict: true`), sem `any` novo sem justificativa.
- Schemas de ferramentas em `packages/shared` com zod; o bridge e a extensão importam o mesmo schema.
- Nada de dependência pesada na extensão: ela é carregada a cada aba.
- O native host deve continuar sem dependências de runtime e nunca escrever log em `stdout`.
- Mensagens de erro para o modelo devem ser curtas, com código tipado e dica de próximo passo.
- Código e comentários em inglês; documentação em português (com espelho em inglês no README).

## Segurança no desenvolvimento

- Nunca commite `.env`, chaves `.pem`, tokens ou dumps de perfil.
- O campo `key` do `manifest.json` é a chave **pública** — pode ser commitado.
- Teste sempre em um perfil de Chrome separado quando for mexer em permissões.
- Não implemente bypass de confirmação, stealth, nem execução de código remoto (proibido em MV3).

## Testes

- `pnpm test` — unitários (snapshot, refs, parsers de erro).
- `pnpm test:e2e` — extensão carregada em Chromium via Playwright, contra a página de fixtures em `fixtures/`.
- Todo bug de ref ou de ação deve ganhar um teste de regressão.

## Checklist do PR

- [ ] `pnpm lint` e `pnpm test` passam
- [ ] Nenhum segredo novo (gitleaks passou)
- [ ] Documentação atualizada quando o contrato mudar
- [ ] Permissões novas justificadas no PR
- [ ] Testado em Chrome e pelo menos um Chromium alternativo quando aplicável
