# Segurança

## Isolamento de escrita — a garantia central deste projeto

Esta API é somente-leitura por design, garantido em **duas camadas independentes**:

1. **Código**: nenhuma camada (repository, service, controller) implementa `create`/`update`/`delete`/`insert`. Auditável com uma busca simples no repositório por esses termos.
2. **Banco**: a role de conexão `public_api_readonly` só tem `GRANT SELECT` no schema `public`. Um `INSERT`/`UPDATE` manual com essa role falha com erro de permissão do Postgres — **a prova real de isolamento não depende do código estar correto**.

Essa é a diferença estrutural em relação à API privada (`backendeventos`, FastAPI): mesma base de dados, credenciais diferentes, e só a API privada tem permissão de escrita (`GRANT` completo, bypassa RLS).

## Cabeçalhos HTTP — Helmet

Configurado em `src/app.setup.ts`. Usa os defaults do Helmet (já bem restritivos) com uma exceção pontual no CSP:

```
script-src: 'self' https://cdn.jsdelivr.net/npm/swagger-ui-dist@5.32.8
img-src:    'self' data: https://cdn.jsdelivr.net/npm/swagger-ui-dist@5.32.8
```

Necessária apenas porque o Swagger UI é servido via CDN (ver [Swagger e OpenAPI](Swagger-e-OpenAPI)) — todo o resto do CSP permanece no default do Helmet.

## CORS

`app.enableCors({ origin: <lista de CORS_ORIGINS> })` — só as origens explicitamente listadas na env var `CORS_ORIGINS` podem consumir a API a partir do navegador. Ver [Configuração e Setup Local](Configuração-e-Setup-Local#variáveis-de-ambiente) para a armadilha de barra final que já causou bloqueios silenciosos em produção.

## Rate limiting

`@nestjs/throttler`, configurado globalmente via `APP_GUARD` em `src/app.module.ts`:

```ts
ThrottlerModule.forRoot([{ ttl: 60_000, limit: 60 }])
```

**60 requisições por 60 segundos, por IP.** Depende de `trust proxy: 1` estar corretamente configurado (ver [Arquitetura](Arquitetura#apps-etup-ts-por-que-existe-separado-de-main-ts)) para que o IP considerado seja o do cliente real, não o do load balancer da hospedagem — e para que um `X-Forwarded-For` forjado por um cliente além do proxy imediato não seja aceito.

## Validação de entrada

`ValidationPipe` global (`src/app.setup.ts`):

```ts
new ValidationPipe({ whitelist: true, transform: true, forbidNonWhitelisted: true })
```

- `whitelist: true` — remove do payload/query qualquer propriedade que não esteja decorada no DTO.
- `forbidNonWhitelisted: true` — em vez de só remover silenciosamente, **rejeita com 400** se houver propriedade não reconhecida. Isso vale para query params também: chamar `/events/published?foo=bar` retorna 400, não ignora `foo`.
- `transform: true` — converte automaticamente tipos primitivos (string da query → number/int, respeitando `@Type(() => Number)` nos DTOs).

## Variáveis de ambiente validadas no boot

`src/config/env.validation.ts` usa `class-validator`/`class-transformer` para validar todas as env vars **antes** da aplicação subir — se `DATABASE_URL`, `DIRECT_URL` ou `CORS_ORIGINS` estiverem ausentes ou em formato inválido, o boot falha imediatamente com uma mensagem clara, em vez de a aplicação subir "quebrada" e falhar de forma obscura na primeira requisição.

## Proteção do Swagger em produção

Ver [Swagger e OpenAPI](Swagger-e-OpenAPI#protegendo-docs-e-docs-json-basic-auth) — Basic Auth opcional via `SWAGGER_USER`/`SWAGGER_PASSWORD`, comparação com `timingSafeEqual` para evitar timing attack.

## Análise estática de segurança — CodeQL

Workflow `.github/workflows/codeql.yml`: roda análise CodeQL (`javascript-typescript`) em todo push/PR para `production`/`development`, e **semanalmente** (segunda-feira, 03:30 UTC). Não bloqueia PRs, mas gera alertas na aba **Security** do repositório no GitHub — vale conferir periodicamente, já que não há gate automático de merge associado.

## O que esta API explicitamente **não** faz

- Não implementa autenticação de usuário final (não há login, não há JWT de usuário) — é uma API pública, sem dado sensível de usuário individual nas respostas.
- Não expõe nenhum identificador de usuário cru (`created_by`, `uploaded_by`) — sempre resolvido para nome ou omitido. Ver [Modelo de Dados](Modelo-de-Dados#campos-nunca-expostos-na-api-pública).
- Não implementa timeout de query customizado — ver a nota sobre `statement_timeout` não respeitado pelo pooler em [Configuração e Setup Local](Configuração-e-Setup-Local#nota-sobre-o-pooler-do-supabase-e-timeout).
