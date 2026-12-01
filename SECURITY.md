# Security Policy

## Versões suportadas

| Versão | Suporte |
|---|---|
| `main` (pré-release) | correções de segurança |
| tags `v0.x` | melhor esforço |

O projeto está em fase de especificação. APIs e permissões podem mudar antes da v1.

## Como reportar

**Não abra issue pública para vulnerabilidades.**

Use o **[GitHub Security Advisory](../../security/advisories/new)** deste repositório. Isso mantém o relato privado até a correção.

Inclua:

- versão do projeto, navegador e sistema operacional
- passos para reproduzir
- impacto esperado (ex.: exfiltração de dados, bypass de permissão por site)
- prova de conceito, se houver, sem dados reais de terceiros

Você recebe confirmação em até **72 horas** e um retorno sobre a correção em até **10 dias úteis**.

## Escopo

Fazem parte do escopo:

- bypass da allowlist por site
- execução de ação sem confirmação em domínio protegido
- injeção de comandos pelo conteúdo da página (prompt injection com efeito real)
- exposição de credenciais, cookies ou dados de sessão
- escalada via native messaging (extensão ou host não autorizado)
- upload/download fora das pastas permitidas
- execução de código remoto na extensão (violação de MV3)

Fora do escopo:

- falhas do próprio Chrome, do modelo ou do cliente MCP
- engenharia social sem componente técnico
- ataques que exigem acesso físico desbloqueado ao computador
- decisões do modelo baseadas em prompt injection **sem** ação executada (são tratadas como qualidade, não segurança)

## Modelo de ameaças (resumo)

| Ator | Capacidade | Mitigação |
|---|---|---|
| Página maliciosa | esconder instruções no texto | conteúdo delimitado como dado, confirmação determinística |
| Site comprometido | induzir clique perigoso | allowlist por origem, confirmação de ação destrutiva |
| Processo local | conectar no socket do bridge | permissões `0600`, token de pareamento, socket por usuário |
| Extensão não autorizada | falar com o native host | `allowed_origins` fixo no manifest nativo |
| Cliente MCP comprometido | emitir tool calls arbitrárias | a extensão valida origem, ref e política; o cliente não concede permissão |
| Vazamento de dados | enviar conteúdo ao provedor | usuário escolhe o provedor; mascaramento de campos sensíveis; sem telemetria |

Detalhes completos em [docs/security.md](docs/security.md).

## Credenciais no repositório

O projeto **não requer chaves de API**. Se você encontrar qualquer segredo commitado, trate como vulnerabilidade e reporte pelo canal acima. O CI roda `gitleaks` em todo push e pull request.
