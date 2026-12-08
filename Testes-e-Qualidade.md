# Testes e Qualidade

## Filosofia: testes rápidos sem banco, e um smoke contra banco de verdade

Os testes unitários e e2e usam um `PrismaService` **totalmente mockado** (`vitest-mock-extended`, via `mockDeep<PrismaService>()` + `overrideProvider`). Nenhum deles depende de rede, de Docker ou de credenciais. Isso está centralizado em `test/test-app.helper.ts`, reaproveitado por todo `*.e2e-spec.ts` e por `test/contract.spec.ts`.

O **smoke** (`npm run test:smoke`) completa o quadro: chama a API rodando contra o Postgres local do Docker, com o schema real e dados fictícios.

### Por que Vitest e não Jest

O NestJS 12 é publicado só em ESM, e o projeto é CommonJS. O Jest não consegue carregar esses pacotes (#88). O Vitest compila com SWC (`unplugin-swc`), porque o esbuild padrão dele não emite os metadados de decorators de que a injeção de dependências do Nest precisa. Configuração em `vitest.config.ts` (unitários) e `vitest.config.e2e.ts` (e2e).

## Camadas de teste

| Tipo | Onde | O que cobre |
|---|---|---|
| **Unitário** | `src/**/*.spec.ts` | Services, repositories, DTOs, pipes, filters, interceptors, middleware, utils, isolados, com repositório/Prisma mockado. |
| **E2E** | `test/*.e2e-spec.ts` | Sobe o `AppModule` inteiro via `TestingModule` (Helmet/CORS/ValidationPipe/Swagger reais, só o Prisma é mock) e testa via `supertest` contra o servidor HTTP real. |
| **Contrato** | `test/contract.spec.ts` | Trava a **forma exata** do JSON de resposta de cada endpoint público. Ver seção abaixo. |
| **Smoke** | `scripts/smoke-local.mjs` | Chamadas reais à API rodando contra o Postgres local: health, listagens, detalhe, tags, recomendações, galeria, contribuidores, Swagger, e que nada de evento em rascunho vaza. |
| **Schema** | `scripts/db-schema.mjs --check` | Confere se o schema do banco local (`docker/postgres/init/01-schema.sql`) está em dia com o `prisma/schema.prisma`. |

Arquivos e2e: `events-published`, `events-upcoming`, `events-featured`, `events-detail`, `events-recommended`, `events-tags`, `events-stats`, `tags`, `contributors`, `gallery`, `swagger-auth`, `http-protections` (compressão, rate limit e `trust proxy`).

## Rodando

```bash
npm run test         # unitários
npm run test:e2e     # e2e + contrato
npm run test:cov     # unitários com cobertura + gate de 80%
npm run lint:check   # ESLint sem --fix (o que roda no CI); `npm run lint` corrige
npm run db:up && npm run start:dev   # e, em outro terminal:
npm run test:smoke
```

Se o smoke falhar em `upcoming` (menos eventos futuros que o esperado), o banco local é antigo e as datas do seed já passaram: `npm run db:reset`.

## Gate de cobertura (80%)

Definido em `vitest.config.ts`, **por arquivo** (`perFile: true`), para os módulos de negócio `events`, `tags`, `contributors` e `gallery`. Em cada um, valem os globs:

- `src/modules/<módulo>/<módulo>.controller.ts` e `<módulo>.service.ts`
- `src/modules/<módulo>/dto/**/*.ts`
- `src/modules/<módulo>/repositories/**/*.ts`

Cada arquivo exige **80% de statements, functions e lines**. `npm run test:cov` (usado no CI) falha se qualquer um ficar abaixo.

> `health` não tem gate: não é um módulo de negócio complexo o suficiente para justificar.

## Teste de contrato

`test/contract.spec.ts` é o teste mais importante para quem consome a API: para cada endpoint público, ele **compara as chaves exatas** do JSON de resposta contra uma lista hardcoded (`API_CONTRACT_KEYS`, `FEATURED_CONTRACT_KEYS`, `TAG_CONTRACT_KEYS`, `CONTRIBUTOR_CONTRACT_KEYS`, `GALLERY_ALBUM_CONTRACT_KEYS`, `GALLERY_FOTO_CONTRACT_KEYS`) e também garante que **nenhuma chave proibida** (`FORBIDDEN_KEYS`, campos internos de moderação/autoria) apareça na resposta.

Na prática:

1. **Adicionar um campo novo a um DTO de resposta sem atualizar este teste quebra o build.** É proposital: força quem mexe no contrato a decidir conscientemente se aquele campo deveria mesmo ser público.
2. Um dos blocos (`FRONTEND_BASEEVENT_KEYS`) é uma **cópia hardcoded** dos campos que o `EventCard` do frontend ([`cafebugado/eventos`](https://github.com/cafebugado/eventos), `src/components/EventCard.stories.jsx`, export `baseEvent`) lê. Não há import entre repositórios, então essa lista precisa ser **atualizada manualmente** se o `EventCard` passar a ler um campo novo. Vale conferir periodicamente.

## Padrão dos testes e2e

Cada `*.e2e-spec.ts` chama `createTestApp()` (de `test/test-app.helper.ts`) uma vez por `describe`, configura os mocks do Prisma necessários (`prisma.evento.findMany.mockResolvedValue(...)`, etc.) e faz requisições reais via `supertest` contra o servidor Express, incluindo os middlewares, interceptors e filtros reais (Helmet, CORS, compressão, ValidationPipe, `HttpExceptionFilter`, throttler).

## O que o CI valida em cada PR/push

Workflow `.github/workflows/ci.yml`. Os seis primeiros jobs rodam em paralelo; `release` só roda em push, depois deles:

| Job | Comando | Falha se... |
|---|---|---|
| `lint` | `npm run lint:check` + `npm run check:secrets` + `npm run check:release-notes` | ESLint encontrar algo a corrigir, houver credencial versionada, ou as notas de release deixarem de ser geradas. |
| `build` | `npm run build` | TypeScript não compilar. |
| `unit-tests` | `npm run test:cov` | Algum teste falhar **ou** a cobertura ficar abaixo de 80% nos módulos com gate. |
| `e2e-tests` | `npm run test:e2e` | Algum e2e/contrato falhar. As env vars do banco são **fake** no runner: a conexão nunca é aberta, mas a validação de env exige que existam. |
| `db-schema` | `npm run db:schema:check` | O `01-schema.sql` do banco local estiver desatualizado. |
| `smoke-local` | `npm run db:up` + `npm run build` + API + `npm run test:smoke` | Alguma verificação do smoke falhar contra o Postgres local. |
| `release` | semantic-release | Só em push para `development`/`production`. Ver [CI/CD e Deploy](CI-CD-e-Deploy#releases). |

O `npm ci` já gera o Prisma Client (`postinstall`). Em PR, um push novo cancela a execução anterior (`concurrency`); em push para `development`/`production`, não cancela, para não interromper o `release`.

Além do `CI`, todo PR roda o `PR title` (título em Conventional Commits) e, se o destino for `production`, o `Verify PR Source Branch`. Ver [CI/CD e Deploy](CI-CD-e-Deploy).
