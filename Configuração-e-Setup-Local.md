# Configuração e Setup Local

## Pré-requisitos

- Node.js **22** (`.nvmrc`; `engines.node >= 22.12.0`)
- Docker Desktop (ou Docker Engine) rodando

**Ninguém precisa de credencial do Supabase para desenvolver.** O `docker compose` sobe um Postgres na sua máquina com o mesmo schema da produção, dados fictícios e a mesma role somente-leitura (`public_api_readonly`). O banco de produção nunca é tocado.

## Passo a passo

```bash
git clone https://github.com/cafebugado/backendeventos-public-api.git
cd backendeventos-public-api
cp .env.example .env     # já aponta para o banco local, não precisa editar
npm install              # o postinstall já roda o prisma generate
npm run db:up            # Postgres em localhost:5433 com schema + seed
npm run start:dev        # API em http://localhost:3000, Swagger em /docs
```

Para conferir tudo contra o banco de verdade, com a API rodando, em outro terminal:

```bash
npm run test:smoke
```

## Banco local (Docker)

| Comando | O que faz |
|---|---|
| `npm run db:up` | Sobe o banco (cria e popula na primeira vez). |
| `npm run db:down` | Para o banco, mantendo os dados. |
| `npm run db:reset` | Apaga tudo e recria do zero (schema + seed). |
| `npm run db:logs` | Logs do Postgres (erros de init aparecem aqui). |
| `npm run db:psql` | `psql` como superusuário dentro do container. |
| `npm run db:schema` | Regenera `docker/postgres/init/01-schema.sql` a partir do `schema.prisma`. |
| `npm run db:schema:check` | Confere se o `01-schema.sql` está em dia (o que o CI roda). |

- Os scripts de `docker/postgres/init/` (schema, role, seed) rodam **só quando o volume está vazio**.
- O seed calcula as datas a partir do dia em que o banco foi criado. **Banco antigo = eventos futuros que já passaram**: se `/events/upcoming` vier vazio ou o smoke reclamar de `upcoming`, rode `npm run db:reset`.
- A solução de problemas completa (porta 5433 ocupada, `P1000`, `P1001`, Docker fechado) está no [CONTRIBUTING.md › Problemas comuns](https://github.com/cafebugado/backendeventos-public-api/blob/development/CONTRIBUTING.md#problemas-comuns).

## Variáveis de ambiente

Todas validadas no boot por `src/config/env.validation.ts` (`class-validator`). A aplicação **não sobe** se uma variável obrigatória estiver ausente ou em formato inválido.

| Variável | Obrigatória | Local (`.env.example`) | Produção |
|---|---|---|---|
| `PORT` | não (default `3000`) | `3000` | a Vercel ignora |
| `CORS_ORIGINS` | **sim** | `localhost:3000` + domínios do frontend | origens do frontend |
| `DATABASE_URL` | **sim** | banco local, `127.0.0.1:5433` | pooler transacional do Supabase, porta `6543`, `pgbouncer=true&connection_limit=1` |
| `DIRECT_URL` | **sim** | o mesmo banco local | conexão direta, porta `5432`, usada **só** por tooling (`prisma db pull`/`migrate`) |
| `SWAGGER_USER` / `SWAGGER_PASSWORD` | não | — | se **as duas** existirem, `/docs` e `/docs-json` exigem Basic Auth |
| `NODE_OPTIONS` | só na Vercel | — | `--experimental-require-module` (NestJS 12 é ESM-only) |

**`CORS_ORIGINS` sem barra final.** O header `Origin` do navegador nunca tem barra no fim, então `"https://x.com/"` nunca bateria com `"https://x.com"`. Isso já causou bloqueios silenciosos. O parser (`src/config/configuration.ts`) remove barras finais como proteção extra.

Use `127.0.0.1` em vez de `localhost` nas URLs do banco local: em algumas máquinas Windows o Prisma não alcança o container pelo nome `localhost` (`P1001`).

### Credenciais de produção

Existem **só** nas variáveis de ambiente da Vercel (ver [CI/CD e Deploy](CI-CD-e-Deploy#vercel)). A role de produção é criada pelo mantenedor com `prisma/setup-readonly-role.sql`, que fica **fora do Git de propósito** (está no `.gitignore`). Esse script não faz parte do setup de quem contribui.

O repositório tem duas proteções contra credencial commitada: o `.gitignore` ignora todo `.env*` (exceto `.env.example`), e o `scripts/check-secrets.mjs` roda no hook `pre-commit` e no CI. Ver [Segurança](Segurança#credenciais-no-repositório).

### Nota sobre o pooler do Supabase e timeout

Testado em produção (2026-08): o parâmetro `statement_timeout` na connection string **não é respeitado** pelo pooler (Supavisor/pgbouncer em modo transaction). Uma query de teste com `pg_sleep(10)` rodou os 10s inteiros mesmo com `statement_timeout=5000` na URL. Proteção real de timeout exigiria implementação na aplicação (ex.: `Promise.race` no `PrismaService`), **ainda não implementada**.

## Scripts disponíveis

| Script | Comando | Uso |
|---|---|---|
| `build` | `prisma generate && nest build` | Gera o client Prisma e compila. |
| `start` / `start:dev` / `start:debug` | `nest start [--watch \| --debug --watch]` | Sobe a aplicação localmente. |
| `start:prod` | `node dist/main` | Roda o build já compilado. |
| `lint` | `eslint ... --fix` | Corrige automaticamente o que der. |
| `lint:check` | `eslint ...` (sem `--fix`) | O que roda no CI. |
| `format` | `prettier --write` | Formata `src/` e `test/`. |
| `test` / `test:watch` | `vitest run` / `vitest` | Testes unitários. |
| `test:cov` | `vitest run --coverage` | Unitários + gate de cobertura de 80% (events/tags/contributors/gallery). |
| `test:e2e` | `vitest run --config ./vitest.config.e2e.ts` | End-to-end + contrato. |
| `test:smoke` | `node scripts/smoke-local.mjs` | Chama a API rodando contra o banco local e confere as respostas. |
| `db:*` | `docker compose ...` | Banco local (tabela acima). |
| `check:secrets` | `node scripts/check-secrets.mjs --all` | Procura `.env` versionado ou URL do Supabase com senha. |
| `check:release-notes` | `node scripts/check-release-notes.mjs` | Confere se as notas de release continuam sendo geradas. |

## Rodando os testes

```bash
npm run test         # unitários: mockam o Prisma, não dependem de rede nem de banco
npm run test:e2e     # e2e + teste de contrato: Prisma mockado via overrideProvider
npm run test:cov     # cobertura, com gate de 80% em events, tags, contributors e gallery
npm run lint:check
```

Unitários e e2e usam um `PrismaService` mockado (`vitest-mock-extended`). O único teste contra um Postgres de verdade é o `test:smoke`, com o banco local. Ver [Testes e Qualidade](Testes-e-Qualidade).
