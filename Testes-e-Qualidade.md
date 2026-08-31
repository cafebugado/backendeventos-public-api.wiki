# Testes e Qualidade

## Filosofia: tudo roda sem banco real

Todo teste (unitário e e2e) usa um `PrismaService` **totalmente mockado** (`jest-mock-extended`, via `mockDeep<PrismaService>()` + `overrideProvider`) — nenhum teste depende de rede ou de credenciais reais do Supabase. Isso está centralizado em `test/test-app.helper.ts`, reaproveitado por todo `*.e2e-spec.ts` e por `test/contract.spec.ts`.

## Camadas de teste

| Tipo | Onde | O que cobre |
|---|---|---|
| **Unitário** | `src/**/*.spec.ts` (rootDir `src` no Jest) | Services, repositories, pipes, filters, interceptors, utils — isolados, com repositório/Prisma mockado por `jest-mock-extended`. |
| **E2E** | `test/*.e2e-spec.ts` | Sobe o `AppModule` inteiro via `TestingModule` (Helmet/CORS/ValidationPipe/Swagger reais, só o Prisma é mock) e testa via `supertest` contra o servidor HTTP real. |
| **Contrato** | `test/contract.spec.ts` | Trava a **forma exata** do JSON de resposta de cada endpoint público — ver seção dedicada abaixo. |

## Rodando

```bash
npm run test       # unitários
npm run test:e2e   # e2e + contrato
npm run test:cov   # unitários com cobertura + gate de 80%
npm run lint        # ESLint com --fix
npm run lint:check  # ESLint sem --fix (o que roda no CI)
```

## Gate de cobertura (80%)

`package.json` define `coverageThreshold` **por arquivo/glob**, não global, para os módulos considerados críticos:

- `src/modules/events/{events.controller,events.service}.ts`, `dto/**/*.ts`, `repositories/**/*.ts`
- `src/modules/tags/{tags.controller,tags.service}.ts`, `dto/**/*.ts`, `repositories/**/*.ts`
- `src/modules/contributors/{contributors.controller,contributors.service}.ts`, `dto/**/*.ts`, `repositories/**/*.ts`
- `src/modules/gallery/{gallery.controller,gallery.service}.ts`, `dto/**/*.ts`, `repositories/**/*.ts`

Cada um exige **80% de statements, functions e lines**. `npm run test:cov` (usado no CI) falha com exit code não-zero se qualquer um ficar abaixo — não precisa de configuração extra no workflow para isso funcionar como gate.

> `health` não tem coverage threshold configurado — não é um módulo de negócio complexo o suficiente para justificar o gate.

## Teste de contrato

`test/contract.spec.ts` é o teste mais importante para quem consome a API: para cada endpoint público, ele **compara as chaves exatas** do JSON de resposta contra uma lista hardcoded (`API_CONTRACT_KEYS`, `FEATURED_CONTRACT_KEYS`, `TAG_CONTRACT_KEYS`, `CONTRIBUTOR_CONTRACT_KEYS`, `GALLERY_ALBUM_CONTRACT_KEYS`, etc.) e também garante que **nenhuma chave proibida** (`FORBIDDEN_KEYS` — campos internos de moderação/autoria) apareça na resposta.

Isso significa duas coisas na prática:

1. **Adicionar um campo novo a um DTO de resposta sem atualizar este teste quebra o build** — é proposital, força quem mexe no contrato a decidir conscientemente se aquele campo deveria mesmo ser público.
2. Um dos blocos (`FRONTEND_BASEEVENT_KEYS`) é uma **cópia hardcoded** dos campos que `E:\agendas_eventos\src\components\EventCard.stories.jsx` (`baseEvent`) lê no frontend — não há import cross-repositório possível, então essa lista precisa ser **atualizada manualmente** se o `EventCard` do frontend passar a ler um campo novo. É uma proteção contra regressão de compatibilidade com o frontend, mas com risco real de desatualização silenciosa — vale conferir periodicamente contra o frontend real.

## Padrão dos testes e2e

Cada `*.e2e-spec.ts` chama `createTestApp()` (de `test/test-app.helper.ts`) uma vez por `describe`, configura os mocks do Prisma necessários (`prisma.evento.findMany.mockResolvedValue(...)`, etc.) e faz requisições reais via `supertest` contra o servidor Express subjacente — incluindo os middlewares/interceptors/filtros reais (Helmet, CORS, ValidationPipe, `HttpExceptionFilter`, etc.), não um mock deles.

Arquivos e2e existentes: `events-published`, `events-featured`, `events-detail`, `events-recommended`, `events-tags`, `tags`, `contributors`, `gallery`, `swagger-auth`.

## O que o CI valida em cada PR/push

Workflow `.github/workflows/ci.yml`, 4 jobs em paralelo:

| Job | Comando | Falha se... |
|---|---|---|
| `lint` | `npx prisma generate` + `npm run lint:check` | ESLint encontrar algo que precisaria de `--fix`. |
| `build` | `npx prisma generate` + `npm run build` | TypeScript não compilar. |
| `unit-tests` | `npx prisma generate` + `npm run test:cov` | Algum teste falhar **ou** cobertura ficar abaixo de 80% nos módulos com gate. |
| `e2e-tests` | `npx prisma generate` + `npm run test:e2e` | Algum e2e/contrato falhar. `CORS_ORIGINS`/`DATABASE_URL`/`DIRECT_URL` são valores **fake** no runner — a conexão real nunca é aberta, mas o `ConfigModule.forRoot()` exige que essas env vars existam e sejam válidas no formato antes mesmo do mock do Prisma entrar em ação. |

`concurrency` com `cancel-in-progress: true` cancela execuções antigas do mesmo PR/branch quando um push novo chega — evita gastar minutos de CI num commit já substituído.

Ver [CI/CD e Deploy](CI-CD-e-Deploy) para o pipeline completo, incluindo o workflow de proteção de branch.
