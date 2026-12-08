# Segurança

## Isolamento de escrita — a garantia central deste projeto

Esta API é somente-leitura por design, garantido em **duas camadas independentes**:

1. **Código**: nenhuma camada (repository, service, controller) implementa `create`/`update`/`delete`/`insert`. Auditável com uma busca simples no repositório por esses termos.
2. **Banco**: a role de conexão `public_api_readonly` só tem `GRANT SELECT` no schema `public`. Um `INSERT`/`UPDATE` manual com essa role falha com erro de permissão do Postgres — **a prova real de isolamento não depende do código estar correto**.

Essa é a diferença estrutural em relação à API Python ([`eventosBackend`](https://github.com/cafebugado/eventosBackend), FastAPI): mesma base de dados, credenciais diferentes, e só ela tem permissão de escrita (`GRANT` completo, bypassa RLS). O banco local do Docker usa a mesma role, então um código que tente escrever falha também localmente (`permission denied for table ...`).

## Cabeçalhos HTTP — Helmet

Configurado em `src/app.setup.ts`. Usa os defaults do Helmet (já bem restritivos) com uma exceção pontual no CSP:

```
script-src: 'self' https://cdn.jsdelivr.net/npm/swagger-ui-dist@5.35.0/
img-src:    'self' data: https://cdn.jsdelivr.net/npm/swagger-ui-dist@5.35.0/
```

Necessária apenas porque o Swagger UI é servido via CDN (ver [Swagger e OpenAPI](Swagger-e-OpenAPI)). A **barra final** é obrigatória: no CSP, uma fonte com caminho sem barra libera só aquela URL exata, e os arquivos da pasta (`swagger-ui-bundle.js` etc.) seriam bloqueados. Todo o resto do CSP permanece no default do Helmet. As respostas também são comprimidas (`compression`, gzip quando o cliente aceita).

## CORS

`app.enableCors({ origin: <lista de CORS_ORIGINS> })`: só as origens explicitamente listadas na env var `CORS_ORIGINS` podem consumir a API a partir do navegador. Ver [Configuração e Setup Local](Configuração-e-Setup-Local#variáveis-de-ambiente) para a armadilha de barra final que já causou bloqueios silenciosos em produção.

## Rate limiting

`@nestjs/throttler`, configurado globalmente via `APP_GUARD` em `src/app.module.ts`:

```ts
ThrottlerModule.forRoot([{ ttl: 60_000, limit: 60 }])
```

- **60 requisições por 60 segundos, por IP.** Acima disso: **429** com `Retry-After`. As respostas trazem `X-RateLimit-Limit`, `X-RateLimit-Remaining` e `X-RateLimit-Reset`.
- Depende de `trust proxy: 1` (ver [Arquitetura](Arquitetura#appsetupts-por-que-existe-separado-de-maints)) para que o IP considerado seja o do cliente real, não o do proxy da Vercel, e para que um `X-Forwarded-For` forjado por um cliente além do proxy imediato não seja aceito.
- O contador fica **na memória de cada instância serverless**, então não é compartilhado entre instâncias. Uma regra de rate limit no Firewall da Vercel, como proteção principal por IP, está em discussão na [#39](https://github.com/cafebugado/backendeventos-public-api/issues/39).
- Compressão, rate limit e `trust proxy` têm testes e2e dedicados (`test/http-protections.e2e-spec.ts`).

## Validação de entrada

`ValidationPipe` global (`src/app.setup.ts`):

```ts
new ValidationPipe({ whitelist: true, transform: true, forbidNonWhitelisted: true })
```

- `whitelist: true` — remove do payload/query qualquer propriedade que não esteja decorada no DTO.
- `forbidNonWhitelisted: true` — em vez de só remover silenciosamente, **rejeita com 400** se houver propriedade não reconhecida. Isso vale para query params também: chamar `/events/published?foo=bar` retorna 400, não ignora `foo`.
- `transform: true` — converte automaticamente tipos primitivos (string da query → number/int, respeitando `@Type(() => Number)` nos DTOs).

## Variáveis de ambiente validadas no boot

`src/config/env.validation.ts` usa `class-validator`/`class-transformer` para validar todas as env vars **antes** da aplicação subir. Se `DATABASE_URL`, `DIRECT_URL` ou `CORS_ORIGINS` estiverem ausentes ou em formato inválido, o boot falha imediatamente com uma mensagem clara, em vez de a aplicação subir "quebrada" e falhar de forma obscura na primeira requisição.

## Proteção do Swagger

Ver [Swagger e OpenAPI](Swagger-e-OpenAPI#protegendo-docs-e-docs-json-basic-auth): Basic Auth opcional via `SWAGGER_USER`/`SWAGGER_PASSWORD`, comparação com `timingSafeEqual` para evitar timing attack. Hoje (08/12/2026) o `/docs` de produção está **aberto**, sem as duas variáveis configuradas. Exigir autenticação em produção é um item em aberto da Sprint 8 (`SPRINT.md`, B10).

## Credenciais no repositório

O repositório é **público**. Credenciais de produção existem só nas variáveis de ambiente da Vercel.

- `.gitignore` ignora todo `.env*`, exceto o `.env.example`, e o `prisma/setup-readonly-role.sql`.
- `scripts/check-secrets.mjs` roda no hook `pre-commit` (Husky) e no job `lint` do CI. Ele recusa um `.env*` versionado (mesmo com `git add -f`) e URLs de conexão do Supabase com senha de verdade. Para rodar no repositório todo: `npm run check:secrets`.
- No GitHub: **secret scanning** e **push protection** ligados.
- Se uma credencial chegar a ser commitada, tirá-la do arquivo não basta, porque ela fica no histórico. Avise quem administra o banco para **trocar a senha**.

## Proteção do repositório no GitHub

Configuração em vigor desde 08/12/2026:

| Proteção | Como está |
|---|---|
| Branch `development` | PR obrigatório com **1 aprovação** (push novo invalida), checks `lint`/`build`/`unit-tests`/`e2e-tests`/`pr-title`, branch atualizada, conversas resolvidas, vale para admins, sem force push nem exclusão |
| Branch `production` | Igual, com **aprovação do CODEOWNER** (`.github/CODEOWNERS`) e o check `verify-pr-source` |
| Workflows de PR de fora | Todo PR de quem não é colaborador precisa de aprovação para rodar os workflows |
| Actions permitidas | Só as do GitHub (`actions/*`, `github/*`) e `amannn/action-semantic-pull-request`. Para usar uma action nova, inclua-a antes em Settings → Actions → General |
| `pull_request_target` | Bloqueado por padrão pelo GitHub em repositórios públicos desde 02/12/2026. Só o workflow do Discord é liberado, pela política do Actions `permite-pull-request-target-discord` |
| `GITHUB_TOKEN` dos workflows | Só leitura por padrão; não aprova PRs |
| Dependabot | Alertas de vulnerabilidade e security updates ligados (ver [CI/CD e Deploy](CI-CD-e-Deploy#dependabot)) |
| Relato de vulnerabilidade | **Private vulnerability reporting** ligado: avise uma falha pela aba **Security → Report a vulnerability**, não por issue pública |

## Análise estática de segurança — CodeQL

Workflow `.github/workflows/codeql.yml`: roda análise CodeQL (`javascript-typescript`) em todo push/PR para `production`/`development`, e **semanalmente** (segunda-feira, 03:30 UTC). Não bloqueia PRs, mas gera alertas na aba **Security** do repositório.

## O que esta API explicitamente **não** faz

- Não implementa autenticação de usuário final (não há login, não há JWT de usuário). É uma API pública, sem dado sensível de usuário individual nas respostas.
- Não expõe nenhum identificador de usuário cru (`created_by`, `uploaded_by`): sempre resolvido para nome ou omitido. Ver [Modelo de Dados](Modelo-de-Dados#campos-nunca-expostos-na-api-pública).
- Não implementa timeout de query customizado. Ver a nota sobre `statement_timeout` não respeitado pelo pooler em [Configuração e Setup Local](Configuração-e-Setup-Local#nota-sobre-o-pooler-do-supabase-e-timeout).
