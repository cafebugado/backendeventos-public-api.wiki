# Débito Técnico e Divergências

Esta página existe porque documentar "o que o README diz" e documentar "o que o código faz" **não é a mesma coisa**. Tudo abaixo foi verificado no código-fonte da branch `development` em **08/12/2026**.

## Em aberto

### 1. `/docs` aberto em produção

`SWAGGER_USER`/`SWAGGER_PASSWORD` não estão configuradas na Vercel, então a documentação de produção não pede autenticação. Item B10 da Sprint 8 em `SPRINT.md`.

### 2. Rate limit só em memória

O `ThrottlerGuard` conta requisições na memória de cada instância serverless; o limite não é compartilhado entre instâncias. A proteção principal por IP no Firewall da Vercel está em discussão na [#39](https://github.com/cafebugado/backendeventos-public-api/issues/39).

### 3. Sem timeout de query

O pooler do Supabase ignora `statement_timeout` na connection string, e a aplicação não implementa timeout próprio. Ver [Configuração e Setup Local](Configuração-e-Setup-Local#nota-sobre-o-pooler-do-supabase-e-timeout).

### 4. Lista de campos do frontend copiada à mão

`FRONTEND_BASEEVENT_KEYS` em `test/contract.spec.ts` é uma cópia dos campos que o `EventCard` do frontend lê. Se o frontend passar a ler um campo novo, o teste não percebe sozinho. Ver [Testes e Qualidade](Testes-e-Qualidade#teste-de-contrato).

### 5. Caminhos de máquina local em comentários e no Swagger

Comentários de código, o `SPRINT.md` e a descrição do Swagger citam `E:\agendas_eventos` e `D:\backendeventos`, nomes de pastas locais de quem começou o projeto. Os repositórios equivalentes são [`cafebugado/eventos`](https://github.com/cafebugado/eventos) e [`cafebugado/eventosBackend`](https://github.com/cafebugado/eventosBackend). O README e esta wiki já usam os nomes dos repositórios.

### 6. Versões fixadas de propósito (não atualizar sem análise)

- **Prisma 6.19.3**: o Prisma 7 muda a configuração da conexão (driver adapter). Ver [Arquitetura](Arquitetura#nota-sobre-prisma-7).
- **`chokidar` 5**: declarado só para alinhar o lock do npm 10 e do 11, e precisa acompanhar a versão do `@nestjs/cli`. O 6 quebrou o `npm ci` (#120). Liberar quando o `@nestjs/cli` usar o `@angular-devkit` 22.3+.
- **TypeScript < 7**: o `typescript-eslint` e o `@nestjs/swagger` ainda não aceitam o 7.
- **`conventional-changelog-conventionalcommits` < 10**: o preset 10 quebra as notas de release com o `release-notes-generator` atual (#102).

## Resolvidos

- **[Resolvido em 08/12/2026]** *O README dizia que a galeria estava bloqueada (Sprint 5).* A galeria está em produção, e o README lista `GET /gallery/albums/public`.
- **[Resolvido em 08/12/2026]** *`GET /events/stats/public` e `GET /gallery/albums/public` não estavam na tabela do README.* Os dois foram incluídos.
- **[Resolvido em 08/12/2026]** *`prisma/setup-readonly-role.sql` não existia no repositório.* É intencional: o script fica fora do Git (`.gitignore`), porque só o mantenedor cria a role de produção. Quem contribui usa o banco local do Docker, que já cria a role.
- **[Resolvido em 08/12/2026]** *`SPRINT.md` não existia.* Ele existe na raiz e guarda o histórico das sprints.
- **[Resolvido em 08/12/2026]** *Nenhum workflow de deploy versionado.* Confirmado: o deploy é pela integração nativa da Vercel com o GitHub. Ver [CI/CD e Deploy](CI-CD-e-Deploy#vercel).
- **[Resolvido em 08/12/2026]** *`GET /events/:eventoId/tags` respondia 500 com slug.* A rota passou a ser `/events/:slugOrId/tags` e aceita slug ou UUID (#127, v0.0.3).
- **[Resolvido em 08/12/2026]** *Versão do Swagger UI no CDN desatualizada (5.32.8), e `/docs` em branco em produção.* A constante passou a 5.35.0, a mesma do `swagger-ui-dist` do `@nestjs/swagger`. As fontes do CSP agora terminam em `/`: sem a barra, o CSP só liberava a URL exata da pasta e bloqueava os scripts do CDN, o que deixava o `/docs` de produção em branco (`SwaggerUIBundle is not defined`). Dois testes e2e travam a versão e o CSP (#148, v0.0.4).

## O que **não** é divergência, apesar de parecer

- `data_evento` como texto livre `"DD/MM/YYYY"` em vez de `DateTime`: decisão deliberada de compatibilidade com dado legado (comentário no `schema.prisma`).
- `periodo` e `modalidade` como `String` no Prisma em vez de enum nativo, mesmo `periodo` tendo um CHECK CONSTRAINT no banco: decisão deliberada para não divergir de um `prisma db pull` real.
- Preview de PR na Vercel respondendo 500: intencional, previews de PR não recebem credencial de banco.

## Como manter esta página útil

Sempre que o código divergir da documentação (README, esta wiki ou o Swagger), registre aqui: o que a documentação diz, o que o código faz e o risco prático. Quando for corrigido, mova o item para **Resolvidos** com `[Resolvido em <data>]`, em vez de apagar.
