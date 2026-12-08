# Endpoints da API

Base URL local: `http://localhost:3000`. Produção: `https://v3.api.eventoscafebugado.cafebugado.com.br`. Todas as rotas são `GET`: esta API não implementa nenhum verbo de escrita. As rotas não têm prefixo (`/api`, `/v1`).

## Cache HTTP

As rotas de dados passam pelo `CacheControlInterceptor`, que responde com `Cache-Control: public, max-age=<fresco>, stale-while-revalidate=<janela>`, aproveitado pela CDN da Vercel. A janela é declarada por controller ou por rota com `@CacheTtl(...)`, usando os valores de `src/common/constants/cache-ttl.ts`:

| Janela | `max-age` | `stale-while-revalidate` | Rotas |
|---|---|---|---|
| `events` | 60s | 300s | listagens, detalhe, tags do evento e recomendações |
| `reference` | 300s | 3600s | `/tags`, `/events/tags-map`, `/contributors`, `/gallery/albums/public`, `/events/stats/public` |
| `default` | 30s | 120s | rota cacheável sem `@CacheTtl` |

`/health` não é cacheada. Ver [Segurança](Segurança) para rate limiting, CORS e validação global.

Esta página documenta contrato, regras de negócio e casos de erro **complementando** o Swagger (ver [Swagger e OpenAPI](Swagger-e-OpenAPI)) — o Swagger é a fonte interativa e sempre atualizada de schemas; aqui o foco é o *porquê* de cada endpoint.

---

## `GET /health`

Verifica a aplicação e a conexão com o banco.

- **200** `{ "status": "ok" }` — roda `SELECT 1` via Prisma com sucesso.
- **503** — banco inacessível (`ServiceUnavailableException`); erro completo logado no servidor.

---

## Módulo `events`

### `GET /events/published`

Eventos com `status = 'publicado'`, ordenados por `created_at DESC`.

**Query params** (todos opcionais e combináveis, validados por `ListPublishedQueryDto`):

| Param | Tipo | Regras | Descrição |
|---|---|---|---|
| `limit` | int | `1`–`100` | Se omitido, aplica o teto de segurança de 100 (`SAFE_LIST_LIMIT`) — nunca retorna a tabela inteira sem paginação. |
| `offset` | int | `>= 0`, default `0` | |
| `cidade` | string | máx. 120 chars | Igualdade **case-insensitive**. |
| `modalidade` | string | máx. 60 chars | Igualdade **case-insensitive** (ex.: `"Online"`, `"Presencial"`). |

**200** → array de `EventPublicResponseDto` (16 campos, contrato travado por teste — ver [Testes e Qualidade](Testes-e-Qualidade#teste-de-contrato)):

```jsonc
{
  "id": "uuid",
  "slug": "string",
  "nome": "string",
  "descricao": "string | null",
  "data_evento": "DD/MM/YYYY",      // texto livre, NÃO é ISO date
  "horario": "string",
  "dia_semana": "string",
  "periodo": "Matinal|Diurno|Vespertino|Noturno | null",
  "modalidade": "string | null",
  "endereco": "string | null",
  "cidade": "string | null",
  "estado": "string | null",
  "link": "string",
  "imagem": "string | null",
  "created_at": "ISO datetime",
  "updated_at": "ISO datetime"
}
```

`whitelist: true` + `forbidNonWhitelisted: true` no `ValidationPipe` global significa que **qualquer query param não reconhecido gera 400**, não é ignorado silenciosamente.

### `GET /events/upcoming`

Eventos publicados com data de **hoje em diante** (fuso de Brasília), ordenados por data e horário. Feito para a página `/eventos` do frontend buscar tudo numa chamada só (#34).

**Query** (`ListUpcomingQueryDto`): `limit` (int, `1`–`500`, se omitido usa o teto de 500, `UPCOMING_LIST_LIMIT`) e `offset` (`>= 0`, default `0`).

**200** → array de `EventPublicResponseDto`, o mesmo DTO completo de `/events/published`. Eventos com `data_evento` fora do formato `DD/MM/YYYY` são ignorados.

### `GET /events/featured`

Os últimos eventos cadastrados (`status = 'publicado'`, `created_at DESC`).

**Query**: `limit` (int, `1`–`10`, default `3`, `ListFeaturedQueryDto`).

**200** → array de `EventFeaturedResponseDto`, DTO **enxuto** (8 campos): `id, slug, nome, descricao, data_evento, horario, imagem, created_at`. **Não** inclui `dia_semana`/`periodo`/`modalidade`/`link`/`cidade`/`estado`/`endereco`/`updated_at` — deliberado, são os únicos campos que o card de destaque da home do frontend lê. O repositório usa `select` do Prisma (não `findMany` + map) para não trazer colunas que não serão usadas — otimização de performance, não só de payload.

### `GET /events/slug/:slugOrId`

Busca um evento único por `slug` **ou** por `id` (UUID), com `status = 'publicado'`.

- Se `slugOrId` bate no formato UUID (regex), a busca é `slug = X OR id = X`; caso contrário, só `slug = X`.
- **200** → mesmo `EventPublicResponseDto` completo de `/events/published`.
- **404** → evento não existe **ou** existe mas não está publicado (mesma resposta nos dois casos — não vaza se um evento existe em estado não-público).

Alimenta a página de detalhe (`/eventos/[slug]`) do frontend.

### `GET /events/slug/:slugOrId/detail`

Endpoint **agregado**: evento (mesmo DTO de `/events/slug/:slugOrId`) + tags, num único payload — evita 2 round-trips sequenciais na página de detalhe do frontend.

```jsonc
{ "evento": { /* EventPublicResponseDto */ }, "tags": [ /* TagResponseDto[] */ ] }
```

- **404** se o evento não existe ou não está publicado.
- **Falha isolada** na busca de tags **não derruba a resposta**: se `tagRepository.findTagsForEvento` lançar, o erro é logado (`this.logger.error`) e a resposta volta com `tags: []` em vez de propagar 500. Este endpoint **não substitui** os endpoints individuais (`/events/slug/:slugOrId` e `/events/:slugOrId/tags` continuam existindo separadamente).

### `GET /events/stats/public`

**200** → `{ "totalEventos": number }`: contagem de eventos com `status = 'publicado'`. Usado na página `/sobre` do frontend.

### `GET /events/:slugOrId/tags`

Tags de um evento específico, ordenadas por `nome`. O evento é buscado por `slug` **ou** por `id` (UUID), como em `/events/slug/:slugOrId`. Até a v0.0.2 a rota só aceitava UUID e respondia 500 para slug (#127, corrigido na v0.0.3).

- **404** se o evento não existir ou não estiver publicado. A rota resolve o evento primeiro e usa o UUID encontrado para buscar as tags.
- **200** → array de `TagResponseDto` (`id, nome, cor`).

### `GET /events/:id/recommended`

Até `limit` (`1`–`10`, default `3`, validado via `ParseOptionalIntPipe` — **não** um DTO com `class-validator`, decisão deliberada: o pipe só faz parse, o clamp de intervalo acontece na camada de negócio do service) eventos **publicados e futuros**, excluindo o próprio evento.

**Algoritmo de ranking** (replica `evento_service.py:get_recommended_events` da API Python — ranking suave, não filtro rígido com fallback manual):

1. **Tag em comum** com o evento atual vence.
2. Entre os que empatam no critério acima, **mesma semana ISO-8601** do evento atual vence.
3. Por fim, **menor distância em dias** até a data do evento.

Se faltar candidato com tag em comum, os critérios seguintes preenchem o resto naturalmente — não há fallback manual em cascata.

- **404** se o evento base não existir ou não estiver publicado.
- **200** → array de `EventFeaturedResponseDto` (mesmo DTO enxuto de `/events/featured`).

---

## Módulo `tags`

### `GET /tags`

Todas as tags, ordenadas por `nome` (teto de `SAFE_LIST_LIMIT = 100`).

**200** → array de `TagResponseDto`: `{ id, nome, cor }` (`cor` nullable).

### `GET /events/tags-map`

Objeto `{ [eventoId]: Tag[] }` — **só para eventos publicados**. Eventos sem nenhuma tag **não aparecem como chave** no objeto (não é `eventoId: []`, é ausência da chave).

Usado pela Home, `/eventos` e `/favoritos` do frontend para não precisar de 1 chamada HTTP por evento.

> Nota: apesar do prefixo `events/` na URL, esta rota está registrada no `TagsController` (`@Controller()` sem prefixo próprio, rota completa declarada no `@Get`) — logicamente é uma responsabilidade de tags (mapa de tags por evento), não de eventos.

---

## Módulo `contributors`

### `GET /contributors`

Todos os contribuidores, ordenados por `nome` (teto de `SAFE_LIST_LIMIT = 100`). Sem filtro de "ativo" — não existe essa coluna na tabela; retorna tudo, replicando o legado.

**200** → array de `ContributorResponseDto`: `id, nome, avatar_url, github_url, linkedin_url, portfolio_url`. Omite `github_username`/`created_at`/`updated_at` — existem na tabela, mas nenhum consumidor do frontend os lê.

---

## Módulo `gallery`

### `GET /gallery/albums/public`

Álbuns de fotos públicas (eventos e/ou comunidades), com nomes resolvidos.

**200**:

```jsonc
[{
  "id": "uuid",
  "evento_nome": "string | null",     // null se o álbum não está ligado a um evento, OU se o evento ligado não está publicado (não vaza nome/data de evento não-público via galeria)
  "evento_data": "DD/MM/YYYY | null",
  "comunidade_nome": "string | null",
  "created_by_nome": "string | null", // nome + sobrenome resolvidos via UserProfile; null se o profile não existe
  "created_at": "ISO datetime | null",
  "fotos": [{
    "id": "uuid",
    "url": "string",
    "legenda": "string | null",
    "ordem": "number",
    "uploaded_by_nome": "string | null",
    "created_at": "ISO datetime | null"
  }]
}]
```

Regra de moderação notável: a relação `Evento → GaleriaAlbum` é to-one e **não suporta filtro dentro do `select`** do Prisma nesse sentido — por isso o filtro (`evento?.status === 'publicado' ? {...} : null`) é aplicado manualmente na camada de repositório (`PrismaGalleryRepository.findAlbumsPublic`), não numa cláusula `where`. Um álbum ligado a um evento ainda não publicado aparece na resposta, mas com `evento_nome`/`evento_data` como `null`.

`uploaded_by_nome`/`created_by_nome` nunca expõem o UUID cru do usuário — só o nome resolvido (ou `null`).

Teto de `SAFE_LIST_LIMIT = 100` álbuns; fotos de cada álbum ordenadas por `ordem ASC, created_at ASC`.

---

## Formato de erro (todas as rotas)

Todo erro HTTP passa pelo `HttpExceptionFilter` global e sai neste envelope:

```jsonc
{
  "statusCode": 404,
  "timestamp": "2026-12-08T23:00:25.561Z",
  "path": "/events/slug/evento-inexistente",
  "message": {
    "message": "Evento 'evento-inexistente' não encontrado",
    // em erros de validação (400), este campo é um array de strings do class-validator
    "error": "Not Found",
    "statusCode": 404
  }
}
```

Para exceções HTTP, `message` traz o **corpo inteiro** da exceção do Nest (`exception.getResponse()`), por isso aparece como objeto. Só em erro não tratado (500) ele vem como texto: `"Internal server error"`. Erros `5xx` são logados no servidor com stack trace; erros `4xx` não.

Acima de 60 requisições por minuto por IP, a resposta é **429** com o header `Retry-After`.

## Tabela-resumo

| Método | Rota | 404? | Paginação/limite |
|---|---|---|---|
| `GET` | `/health` | não (503 em falha) | — |
| `GET` | `/events/published` | não | `limit` 1–100 (default teto 100), `offset` |
| `GET` | `/events/upcoming` | não | `limit` 1–500 (default teto 500), `offset` |
| `GET` | `/events/featured` | não | `limit` 1–10 (default 3) |
| `GET` | `/events/slug/:slugOrId` | sim | — |
| `GET` | `/events/slug/:slugOrId/detail` | sim | — |
| `GET` | `/events/stats/public` | não | — |
| `GET` | `/events/:slugOrId/tags` | sim | — |
| `GET` | `/events/:id/recommended` | sim | `limit` 1–10 (default 3) |
| `GET` | `/tags` | não | teto 100 |
| `GET` | `/events/tags-map` | não | — |
| `GET` | `/contributors` | não | teto 100 |
| `GET` | `/gallery/albums/public` | não | teto 100 |
