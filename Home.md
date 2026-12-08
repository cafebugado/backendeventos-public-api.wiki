# backendeventos-public-api — Wiki

API pública e **somente-leitura** dos eventos do Café Bugado. Implementada em NestJS 12 (TypeScript), consumida exclusivamente pelo frontend [`cafebugado/eventos`](https://github.com/cafebugado/eventos) (<https://eventos.cafebugado.com.br>).

- **Produção:** <https://v3.api.eventoscafebugado.cafebugado.com.br> · Swagger em [`/docs`](https://v3.api.eventoscafebugado.cafebugado.com.br/docs)
- **Versão atual:** [v0.0.3](https://github.com/cafebugado/backendeventos-public-api/releases/tag/v0.0.3)

Esta wiki foi revisada contra o código da branch `development` em **08/12/2026**. Onde ela divergir do código no futuro, **o código é a fonte de verdade**. Os pontos conhecidos ficam em [Débito Técnico e Divergências](Débito-Técnico-e-Divergências).

## Por onde começar

| Se você quer... | Vá para... |
|---|---|
| Rodar o projeto localmente | [Configuração e Setup Local](Configuração-e-Setup-Local) |
| Entender as camadas e o fluxo de uma requisição | [Arquitetura](Arquitetura) |
| Ver todas as rotas, parâmetros e respostas | [Endpoints da API](Endpoints-da-API) |
| Usar o Swagger/OpenAPI interativo | [Swagger e OpenAPI](Swagger-e-OpenAPI) |
| Entender as tabelas do banco e o que nunca é exposto | [Modelo de Dados](Modelo-de-Dados) |
| Entender CORS, rate limit, isolamento de escrita e a proteção do repositório | [Segurança](Segurança) |
| Rodar/entender os testes e o gate de cobertura | [Testes e Qualidade](Testes-e-Qualidade) |
| Entender o CI, as releases, o Dependabot e o deploy | [CI/CD e Deploy](CI-CD-e-Deploy) |
| Abrir uma PR | [Contribuindo](Contribuindo) |

## O essencial em 60 segundos

- **Stack**: NestJS 12 + TypeScript 6 (strict) · Prisma 6.19.3 (fixado) · Postgres do Supabase · `class-validator`/`class-transformer` · `@nestjs/swagger` · `@nestjs/throttler` · Vitest + Supertest · Node 22.
- **Único propósito**: servir dados de eventos, tags, contribuidores e galeria para o frontend público. **Nunca escreve no banco**, nem por acidente.
- **Isolamento de escrita em duas camadas independentes**: (1) no código, nenhuma camada implementa `create`/`update`/`delete`; (2) no banco, a role de conexão (`public_api_readonly`) só tem `GRANT SELECT`. Um `INSERT` manual falharia por permissão do Postgres, mesmo que houvesse um bug no código.
- **Irmã, não parte de**, [`cafebugado/eventosBackend`](https://github.com/cafebugado/eventosBackend) (a API Python/FastAPI com o CRUD completo e RBAC). Os dois projetos leem o mesmo Postgres do Supabase, com credenciais diferentes.
- **Desenvolvimento sem credencial**: `npm run db:up` sobe um Postgres no Docker com o mesmo schema, dados fictícios e a mesma role somente-leitura.
- **Deploy** na Vercel (integração nativa com o GitHub). `development` e `production` têm deploy próprio. **Releases** automáticas com semantic-release.
- **Swagger** em `/docs` (UI) e `/docs-json` (spec OpenAPI), em qualquer ambiente. Fica protegido por HTTP Basic Auth quando `SWAGGER_USER`/`SWAGGER_PASSWORD` estão configuradas.

### Duas notas de versão

- **NestJS 12 é ESM-only**, e o projeto é CommonJS. Funciona porque o Node 22.12+ carrega ESM via `require()`. Na Vercel isso vem desligado, por isso a variável `NODE_OPTIONS=--experimental-require-module` é obrigatória. Detalhes em [CI/CD e Deploy](CI-CD-e-Deploy#vercel).
- **Prisma fixado em 6.19.3** (`--save-exact`), a última série antes do Prisma 7 mudar a forma de configurar a conexão. Ver [Arquitetura](Arquitetura#nota-sobre-prisma-7).

## Módulos implementados

| Módulo | Responsabilidade |
|---|---|
| `health` | `GET /health`: liveness da aplicação + `SELECT 1` no banco. |
| `events` | Listagem, próximos eventos, busca, destaque, recomendação e estatística pública de eventos. |
| `tags` | Listagem de tags e mapa evento→tags. |
| `contributors` | Listagem de contribuidores do projeto. |
| `gallery` | Álbuns e fotos públicas de eventos/comunidades. |

## Repositório e branches

- Repositório: [`cafebugado/backendeventos-public-api`](https://github.com/cafebugado/backendeventos-public-api)
- `development`: branch de integração do dia a dia. PRs entram por **squash**, com 1 aprovação.
- `production`: branch padrão, reflete produção. Só aceita PR vindo de `development` ou `hotfix/*`, por **merge commit**, com aprovação do CODEOWNER.

Veja [Contribuindo](Contribuindo) para o fluxo completo.
