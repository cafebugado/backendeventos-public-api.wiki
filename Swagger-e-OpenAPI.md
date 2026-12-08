# Swagger e OpenAPI

A aplicação gera sua especificação OpenAPI automaticamente a partir dos decorators do `@nestjs/swagger` espalhados pelos controllers e DTOs (`@ApiTags`, `@ApiOkResponse`, `@ApiProperty`, `@ApiQuery`, etc. — não é um arquivo YAML/JSON escrito à mão).

## Onde acessar

| Rota | Conteúdo |
|---|---|
| `/docs` | Swagger UI interativo (testar requisições direto no navegador). |
| `/docs-json` | A especificação OpenAPI crua, em JSON — use para importar no Postman/Insomnia, gerar clients tipados, ou como fonte para ferramentas de contrato. |

Configurado em `src/app.setup.ts` via `DocumentBuilder`:

- **Título**: "Eventos Café Bugado — Public API"
- **Descrição**: "API pública read-only de eventos, consumida pelo frontend agendas_eventos. Independente do backendeventos (FastAPI); lê do mesmo Postgres com uma role somente-leitura." (`agendas_eventos` e `backendeventos` são os nomes antigos das pastas do frontend [`cafebugado/eventos`](https://github.com/cafebugado/eventos) e da API [`cafebugado/eventosBackend`](https://github.com/cafebugado/eventosBackend).)
- **Versão**: `1.0`

## Disponível em produção, de propósito

Ao contrário do padrão comum de só habilitar Swagger em dev, esta API mantém `/docs` **disponível em qualquer ambiente, incluindo produção** — o time precisa acessar a doc real em produção para conferir o comportamento efetivo da API. Isso é compensado por proteção opcional via Basic Auth (abaixo). Em produção: <https://v3.api.eventoscafebugado.cafebugado.com.br/docs>.

## Protegendo `/docs` e `/docs-json` (Basic Auth)

Se **ambas** as variáveis `SWAGGER_USER` e `SWAGGER_PASSWORD` estiverem definidas (ver [Configuração e Setup Local](Configuração-e-Setup-Local#variáveis-de-ambiente)), as duas rotas passam a exigir HTTP Basic Auth. Se **qualquer uma** faltar, a documentação fica **aberta** para qualquer visitante — esse é o comportamento default. **Em 08/12/2026, a produção está nesse modo aberto**: as variáveis não estão configuradas na Vercel (item B10 da Sprint 8 em `SPRINT.md`).

Implementação: `src/common/middleware/swagger-basic-auth.middleware.ts` — um middleware **manual**, sem dependência externa (`express-basic-auth` não foi adicionado só para isso). Usa `timingSafeEqual` do Node (`node:crypto`) para comparar usuário/senha, evitando um *timing attack* que revelaria em qual posição a comparação divergiu. Registrado **antes** de `SwaggerModule.setup()` — necessário porque o Express processa middlewares na ordem de registro para o mesmo path.

Coberto por testes dedicados em `test/swagger-auth.e2e-spec.ts`:

- Sem `SWAGGER_USER`/`SWAGGER_PASSWORD`: `/docs-json` responde 200 sem autenticação.
- Com as duas configuradas: `/docs` sem credenciais → 401; `/docs-json` com credenciais erradas → 401; `/docs-json` com credenciais corretas → 200.

## Por que o Swagger UI é carregado via CDN (jsdelivr), não estático local

`SWAGGER_UI_CDN_BASE = https://cdn.jsdelivr.net/npm/swagger-ui-dist@5.35.0` (constante `SWAGGER_UI_VERSION` em `src/app.setup.ts`). A versão deveria bater com a que o `@nestjs/swagger` instalado usa internamente (`node_modules/@nestjs/swagger/package.json`).

Um teste e2e compara a constante com a versão do `swagger-ui-dist` resolvida a partir do `@nestjs/swagger` instalado. Quando o Dependabot atualizar o `@nestjs/swagger` para outra versão do Swagger UI, o CI falha até a constante ser atualizada.

Motivo: a hospedagem serverless (Vercel) **não serve os assets estáticos do Swagger UI corretamente** — `/docs` carregava o HTML, mas `swagger-ui-bundle.js`/`swagger-ui.css` davam 404 e a página ficava em branco. A correção foi servir esses assets via CDN em vez de estático local (`customCssUrl`/`customJs`/`customfavIcon` no `SwaggerModule.setup`).

Isso exige uma exceção pontual no CSP do Helmet (ver [Arquitetura](Arquitetura)): `script-src`/`img-src` liberam especificamente a pasta `https://cdn.jsdelivr.net/npm/swagger-ui-dist@<versão>/` (com barra final), mantendo o resto do CSP no default restrito. Sem a barra final, o CSP libera só a URL exata e bloqueia os scripts, e o `/docs` fica em branco (bug corrigido na v0.0.4).

Um teste de regressão (`test/swagger-auth.e2e-spec.ts`) trava que `/docs` continua apontando pro CDN e **não** contém `href="./swagger-ui.css"` (o caminho estático que quebra em produção) — se alguém reverter esse fix sem querer, o CI pega. Outro teste confere que o CSP libera cada asset do CDN que o HTML de `/docs` carrega.

## Usando o `/docs-json` para gerar um client tipado

Como a spec é gerada automaticamente e reflete exatamente os DTOs reais (`EventPublicResponseDto`, `EventFeaturedResponseDto`, `TagResponseDto`, etc.), `/docs-json` é uma fonte confiável para:

- Importar como coleção no Postman/Insomnia.
- Gerar um client TypeScript tipado (ex.: `openapi-typescript`, `orval`) para o frontend consumir a API com autocomplete e checagem de tipos.
- Alimentar ferramentas de teste de contrato externas ao repositório.

Exemplo rápido:

```bash
curl -s http://localhost:3000/docs-json -o openapi.json
npx openapi-typescript openapi.json -o api-types.ts
```

> Nota: os exemplos de payload e a descrição textual desta página complementam, mas não substituem, a leitura de [Endpoints da API](Endpoints-da-API), que documenta regras de negócio (ranking de recomendados, tratamento de erro parcial, etc.) que não aparecem no schema OpenAPI puro.
