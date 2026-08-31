# Arquitetura

## Fluxo de uma requisição

```
Cliente HTTP
   │
   ▼
Helmet + trust proxy + compression + CORS   (src/app.setup.ts)
   │
   ▼
ThrottlerGuard (global, APP_GUARD)          (src/app.module.ts)
   │
   ▼
Controller (NestJS)                          @Controller, @Get, decorators do Swagger
   │
   ▼
ValidationPipe global (whitelist, transform, forbidNonWhitelisted)
   │
   ▼
Service (regra de negócio)
   │
   ▼
Repository (interface + implementação Prisma, injetada por Symbol/token)
   │
   ▼
PrismaService → Postgres (Supabase), role somente-leitura
   │
   ▼
DTO de resposta (class-transformer / @ApiProperty) ── nunca a entidade Prisma crua
   │
   ▼
LoggingInterceptor + CacheControlInterceptor (por controller)
   │
   ▼
HttpExceptionFilter (global, formata erros)
   │
   ▼
Resposta JSON
```

Cada módulo de domínio (`events`, `tags`, `contributors`, `gallery`) segue o mesmo padrão em 3 camadas:

1. **Controller** — só orquestra: recebe a requisição, delega para o service, decora a resposta para o Swagger. Nenhuma regra de negócio aqui.
2. **Service** — regra de negócio pura (filtros, ranking, agregação, tratamento de erro parcial). Depende de uma **interface** de repositório, nunca da implementação Prisma diretamente.
3. **Repository** — uma interface (`I*Repository`) + uma implementação concreta (`Prisma*Repository`). A interface é o contrato; a implementação é a única camada que conhece o Prisma Client. Injeção via `Symbol` (ex.: `EVENTO_REPOSITORY`), não pela classe concreta — permite trocar a implementação (ou mockar em teste) sem tocar no service.

## Organização de pastas

```
src/
├── app.module.ts        # composição raiz: ConfigModule, ThrottlerModule, PrismaModule, módulos de domínio
├── app.setup.ts          # Helmet, CORS, ValidationPipe, filtros/interceptors globais, Swagger — compartilhado entre main.ts e os testes e2e
├── main.ts                # bootstrap (NestFactory.create + configureApp + listen)
├── config/
│   ├── configuration.ts    # carrega e normaliza env vars (porta, CORS origins, credenciais do Swagger)
│   └── env.validation.ts   # valida env vars obrigatórias com class-validator (falha o boot se faltar algo)
├── prisma/
│   ├── prisma.service.ts   # extends PrismaClient, conecta/desconecta no ciclo de vida do Nest
│   └── prisma.module.ts    # módulo @Global — PrismaService disponível em qualquer módulo sem import explícito
├── common/
│   ├── filters/http-exception.filter.ts     # formata toda exceção HTTP num envelope JSON padrão
│   ├── interceptors/logging.interceptor.ts   # loga método+rota+duração com um requestId por requisição
│   ├── interceptors/cache-control.interceptor.ts  # injeta Cache-Control em respostas de listagem
│   ├── pipes/parse-optional-int.pipe.ts      # parse de int opcional fora de um DTO completo
│   ├── middleware/swagger-basic-auth.middleware.ts  # Basic Auth manual (sem dependência externa) para /docs
│   ├── constants/pagination.ts                # SAFE_LIST_LIMIT = 100
│   └── utils/event-date.util.ts                # parse de "DD/MM/YYYY" e cálculo de semana ISO
└── modules/
    ├── health/
    ├── events/
    │   ├── dto/            # *-response.dto.ts (saída) e *-query.dto.ts (entrada, validada)
    │   └── repositories/
    ├── tags/
    ├── contributors/
    └── gallery/
```

## Por que interface + injeção por token em todo repositório?

Todos os módulos de domínio seguem o mesmo padrão:

```ts
export interface IEventoRepository { ... }
export const EVENTO_REPOSITORY = Symbol('EVENTO_REPOSITORY');
```

```ts
providers: [
  EventsService,
  { provide: EVENTO_REPOSITORY, useClass: PrismaEventoRepository },
],
```

```ts
constructor(@Inject(EVENTO_REPOSITORY) private readonly eventoRepository: IEventoRepository) {}
```

O service nunca importa `PrismaEventoRepository` diretamente, só a interface. Isso permite trocar a implementação (outro ORM, outra fonte de dados) sem tocar no service, e é o que permite mockar o repositório inteiro nos testes unitários de service sem subir um Prisma real.

## DTOs de saída nunca são a entidade Prisma

Cada DTO de resposta tem um método estático `fromEntity`/`from` que mapeia campo a campo a partir da entidade Prisma (ou de um `Pick` reduzido dela). Isso é deliberado, não incidental: é a camada que garante que campos internos de moderação (`status`, `motivo_recusa`, `created_by`, `github_username`, etc. — ver [Modelo de Dados](Modelo-de-Dados#campos-nunca-expostos-na-api-pública)) nunca vazem na resposta HTTP, mesmo que alguém adicione uma coluna nova no `schema.prisma` no futuro. Um teste de contrato (`test/contract.spec.ts`) trava isso automaticamente — ver [Testes e Qualidade](Testes-e-Qualidade#teste-de-contrato).

## `app.setup.ts`: por que existe separado de `main.ts`

`configureApp(app)` (Helmet, CORS, ValidationPipe, filtros, interceptors, Swagger) é extraído do `main.ts` para ser reaproveitado literalmente pelos testes e2e (`test/test-app.helper.ts`), garantindo que os testes rodem contra o mesmo pipeline de middlewares da aplicação real — e não apenas um `AppModule` "nu" sem Helmet/CORS/Validation.

Dois detalhes de infraestrutura HTTP que só existem aqui:

- **`trust proxy: 1`** — sem isso, `req.ip` seria sempre o IP do load balancer da hospedagem, e o `ThrottlerGuard` (rate limit) acabaria limitando a API inteira como se fosse um único cliente, em vez de por IP real. `1` confia só no hop imediato à frente (o proxy da própria hospedagem), o que evita que um `X-Forwarded-For` forjado por um cliente malicioso mais além na cadeia seja aceito.
- **CSP do Helmet libera só `cdn.jsdelivr.net`** em `script-src`/`img-src` — necessário porque o Swagger UI é servido via CDN (ver [Swagger e OpenAPI](Swagger-e-OpenAPI)), o resto do CSP fica no default restrito do Helmet.

## Independência de `backendeventos` (a API privada)

Este repositório **não importa nenhum arquivo, pacote ou configuração** da API privada (Python/FastAPI, CRUD + RBAC completo). A única coisa compartilhada entre os dois projetos é o Postgres do Supabase (schema `public`), acessado com **credenciais diferentes**:

| | Credencial | Pode escrever? |
|---|---|---|
| API privada (FastAPI) | privilegiada, bypassa RLS | sim — CRUD completo |
| Esta API (NestJS) | `public_api_readonly` | não — só `GRANT SELECT` |

O `schema.prisma` deste projeto foi escrito à mão a partir dos models SQLAlchemy da API privada e depois **validado campo a campo contra o banco real** via `information_schema.columns`/`pg_constraint` (não veio de um `prisma db pull` automático — a role somente-leitura não tem acesso a `auth.*`, necessário para resolver a FK de `audit_log`). Isso já revelou divergências reais entre o model SQLAlchemy e o banco de produção (ver comentários em `prisma/schema.prisma`, por exemplo `periodo` é `NOT NULL` no banco real mas o SQLAlchemy sugeria nullable, e o inverso para `status`) — o **banco é sempre a fonte de verdade** nesses casos, não o model Python.

## Nota sobre Prisma 7

O Prisma 7 removeu o suporte a `url`/`directUrl` diretamente no bloco `datasource` do `schema.prisma` — a conexão passa a ser configurada via um `prisma.config.ts` novo, e o `PrismaClient` passa a exigir um "driver adapter" explícito (`@prisma/adapter-pg`). Isso é uma mudança arquitetural grande e, à época deste projeto, pouco madura/documentada em produção. Para manter o padrão clássico (`url`/`directUrl` inline no schema, como o pooler + conexão direta do Supabase recomenda) com o mínimo de risco, o projeto está fixado em `prisma@6.19.3` (`--save-exact`, sem `^`) — e o Dependabot está configurado para **nunca** propor o salto de major (ver `.github/dependabot.yml`). Reavaliar só quando o modelo de driver-adapter estiver mais maduro.
