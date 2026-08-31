# Configuração e Setup Local

## Pré-requisitos

- Node.js **>= 22** (`engines.node` no `package.json`; veja também `.nvmrc`)
- Acesso a um projeto Supabase (Postgres) com uma role somente-leitura já criada — **você não deve usar a credencial privilegiada da API privada aqui**

## Passo a passo

```bash
npm install
cp .env.example .env   # preencha DATABASE_URL, DIRECT_URL e CORS_ORIGINS
npx prisma generate
npm run start:dev
```

A API sobe em `http://localhost:3000`. Swagger em `http://localhost:3000/docs`.

## Variáveis de ambiente

Todas validadas no boot por `src/config/env.validation.ts` (`class-validator`) — a aplicação **não sobe** se uma variável obrigatória estiver ausente ou em formato inválido.

| Variável | Obrigatória | Descrição |
|---|---|---|
| `PORT` | não (default `3000`) | Porta local da API. |
| `CORS_ORIGINS` | **sim** | Origens do frontend liberadas no CORS, separadas por vírgula, **sem barra final** (o header `Origin` do navegador nunca tem trailing slash — `"https://x.com/"` na env var nunca bateria com o `"https://x.com"` real; causa já confirmada de origens que pareciam certas mas eram bloqueadas silenciosamente). O parser (`src/config/configuration.ts`) já remove barras finais como proteção extra. |
| `DATABASE_URL` | **sim** | Pooler transacional do Supabase, porta `6543`. **Usada em runtime pela aplicação.** Requer `pgbouncer=true&connection_limit=1` (obrigatório nesse modo, serverless-friendly). |
| `DIRECT_URL` | **sim** | Conexão direta ao Postgres, porta `5432`. Usada **apenas** por `npx prisma db pull`/`migrate`, nunca pela aplicação em runtime. |
| `SWAGGER_USER` | não | Se definida **junto com** `SWAGGER_PASSWORD`, exige HTTP Basic Auth em `/docs` e `/docs-json`. |
| `SWAGGER_PASSWORD` | não | Ver acima. Se qualquer uma das duas faltar, a documentação Swagger fica **aberta** (comportamento default). |

### ⚠️ Antes de preencher `DATABASE_URL`/`DIRECT_URL`

Crie a role dedicada somente-leitura no SQL Editor do Supabase (script `prisma/setup-readonly-role.sql`, referenciado no README do projeto — o script inclui uma query de verificação de que a role não é superusuário/bypass-RLS, e um `INSERT` comentado pra você provar manualmente que a role realmente não escreve). Use as credenciais dessa role — **nunca** a role privilegiada da API privada — nas duas connection strings.

> **Nota de divergência**: no snapshot do código analisado para este wiki (branch `production`, commit `1021eb3`), o arquivo `prisma/setup-readonly-role.sql` citado no README não está presente na pasta `prisma/` do repositório. Confirme com o time se o script vive em outro lugar (talvez só localmente, ou num histórico anterior) antes de seguir esse passo — ver [Débito Técnico e Divergências](Débito-Técnico-e-Divergências).

### Nota sobre o pooler do Supabase e timeout

Testado em produção (2026-08): o parâmetro `statement_timeout` na connection string **não é respeitado** pelo pooler (Supavisor/pgbouncer em modo transaction) — uma query de teste com `pg_sleep(10)` rodou os 10s inteiros mesmo com `statement_timeout=5000` na URL. Proteção real de timeout exigiria implementação na aplicação (ex.: `Promise.race` no `PrismaService`) — **não implementada** no código atual.

## Scripts disponíveis

| Script | Comando | Uso |
|---|---|---|
| `build` | `prisma generate && nest build` | Gera o client Prisma e compila. |
| `start` / `start:dev` / `start:debug` | `nest start [--watch|--debug --watch]` | Sobe a aplicação localmente. |
| `start:prod` | `node dist/main` | Roda o build já compilado. |
| `lint` | `eslint ... --fix` | Corrige automaticamente o que der. |
| `lint:check` | `eslint ...` (sem `--fix`) | O que roda no CI — falha se houver algo a corrigir. |
| `test` / `test:watch` | `jest` | Testes unitários. |
| `test:cov` | `jest --coverage` | Unitários + gate de cobertura de 80% (events/tags/contributors/gallery). |
| `test:e2e` | `jest --config ./test/jest-e2e.json` | Testes end-to-end + contrato. |
| `format` | `prettier --write` | Formata `src/` e `test/`. |

## Rodando os testes

```bash
npm run test       # unitários — mockam Prisma, não dependem de rede/credenciais
npm run test:e2e   # e2e + teste de contrato — Prisma mockado via overrideProvider
npm run test:cov   # cobertura, com gate de 80% para modules/events, tags, contributors, gallery
npm run lint
```

**Nenhum teste (unitário ou e2e) precisa de um banco real ou de credenciais do Supabase** — todos usam um `PrismaService` mockado (`jest-mock-extended`). Ver [Testes e Qualidade](Testes-e-Qualidade) para detalhes.
