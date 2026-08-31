# backendeventos-public-api — Wiki

API pública e **somente-leitura** dos eventos do Café Bugado. Implementada em NestJS 11 (TypeScript), consumida exclusivamente pelo frontend `agendas_eventos`.

Este wiki documenta a aplicação com base no código real da branch `production` (commit `1021eb3`, 2026-08-31). Onde a documentação divergir do código no futuro, **o código é a fonte de verdade** — veja [Débito Técnico e Divergências](Débito-Técnico-e-Divergências) para os pontos já identificados.

## Por onde começar

| Se você quer... | Vá para... |
|---|---|
| Rodar o projeto localmente | [Configuração e Setup Local](Configuração-e-Setup-Local) |
| Entender as camadas e o fluxo de uma requisição | [Arquitetura](Arquitetura) |
| Ver todas as rotas, parâmetros e respostas | [Endpoints da API](Endpoints-da-API) |
| Usar o Swagger/OpenAPI interativo | [Swagger e OpenAPI](Swagger-e-OpenAPI) |
| Entender as tabelas do banco e o que nunca é exposto | [Modelo de Dados](Modelo-de-Dados) |
| Entender CORS, rate limit, isolamento de escrita | [Segurança](Segurança) |
| Rodar/entender os testes e o gate de cobertura | [Testes e Qualidade](Testes-e-Qualidade) |
| Entender o pipeline de CI e o deploy | [CI/CD e Deploy](CI-CD-e-Deploy) |
| Abrir uma PR | [Contribuindo](Contribuindo) |

## O essencial em 60 segundos

- **Stack**: NestJS 11 + TypeScript (strict) · Prisma 6.19.3 (fixado, ver nota abaixo) · Postgres do Supabase · `class-validator`/`class-transformer` · `@nestjs/swagger` · `@nestjs/throttler` · Jest + Supertest.
- **Único propósito**: servir dados de eventos, tags, contribuidores e galeria para o frontend público. **Nunca escreve no banco** — nem por acidente.
- **Isolamento de escrita em duas camadas independentes**: (1) no código, nenhuma camada implementa `create`/`update`/`delete`; (2) no banco, a role de conexão (`public_api_readonly`) só tem `GRANT SELECT` — um `INSERT` manual falharia por permissão do Postgres, mesmo que houvesse um bug no código.
- **Irmã, não parte de**, `backendeventos` (a API Python/FastAPI privada que tem o CRUD completo e RBAC). Os dois projetos leem o mesmo Postgres do Supabase, com credenciais diferentes.
- **Swagger** disponível em `/docs` (UI) e `/docs-json` (spec OpenAPI crua), em qualquer ambiente incluindo produção — protegido por HTTP Basic Auth quando `SWAGGER_USER`/`SWAGGER_PASSWORD` estão configuradas.

### Nota sobre a versão do Prisma

O projeto está deliberadamente fixado em `prisma@6.19.3` (`--save-exact`), a última série estável antes do Prisma 7 remover o suporte a `url`/`directUrl` diretamente no `datasource` do schema. Ver [Arquitetura](Arquitetura#nota-sobre-prisma-7) para o raciocínio completo.

## Módulos implementados

| Módulo | Responsabilidade |
|---|---|
| `health` | `GET /health` — liveness da aplicação + `SELECT 1` no banco. |
| `events` | Listagem, busca, destaque, recomendação e estatística pública de eventos. |
| `tags` | Listagem de tags e mapa evento→tags. |
| `contributors` | Listagem de contribuidores do projeto. |
| `gallery` | Álbuns e fotos públicas de eventos/comunidades. |

## Repositório e branches

- Repositório: [`cafebugado/backendeventos-public-api`](https://github.com/cafebugado/backendeventos-public-api)
- `production`: branch protegida, reflete produção. Só aceita PR vindo de `development` ou `hotfix/*`.
- `development`: branch de integração do dia a dia.

Veja [Contribuindo](Contribuindo) para o fluxo completo.
