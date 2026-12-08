# Modelo de Dados

Fonte: `prisma/schema.prisma`. Postgres do Supabase, schema `public`, acessado com a role somente-leitura `public_api_readonly`.

Os models Prisma foram **escritos à mão** a partir dos models SQLAlchemy da API Python (`eventosBackend`) e depois validados campo a campo contra o banco real via `information_schema.columns`/`pg_constraint` (a role somente-leitura não acessa `auth.*`, então um `prisma db pull` completo — que precisaria resolver a FK de `audit_log` para `auth.users` — ainda não roda). Onde o model SQLAlchemy divergia do banco real, **o banco venceu**; essas divergências estão documentadas como comentários no próprio schema e resumidas abaixo.

## Diagrama de relacionamento (tabelas relevantes para esta API)

```
Evento 1───* EventoTag *───1 Tag
  │  1
  │
  └──1 GaleriaAlbum *───1 GaleriaFoto

Comunidade 1───* GaleriaAlbum

UserProfile  (resolvida por id, sem @relation física no schema — ver nota)
```

## `Evento` → tabela `eventos`

| Campo | Tipo | Exposto na API pública? | Observações |
|---|---|---|---|
| `id` | `uuid` | ✅ | PK. |
| `nome` | `text` | ✅ | |
| `slug` | `text` (unique) | ✅ | Usado nas rotas `GET /events/slug/:slugOrId*`. |
| `descricao` | `text?` | ✅ | |
| `data_evento` | `text` | ✅ | **Formato `"DD/MM/YYYY"` — texto livre, decisão deliberada de compatibilidade com dado legado. Não é ISO date, não converter.** |
| `horario` | `text` | ✅ | |
| `dia_semana` | `text` | ✅ | |
| `periodo` | `text?` | ✅ | Semanticamente um enum (`Matinal`/`Diurno`/`Vespertino`/`Noturno`) mas é um **CHECK CONSTRAINT** do Postgres, não um enum nativo — modelado como `String` no Prisma de propósito, para não divergir de um `prisma db pull` real. |
| `link` | `text` | ✅ | |
| `imagem` | `text?` | ✅ | |
| `modalidade` | `text?` | ✅ | Texto livre apesar do nome sugerir categoria fechada — **sem** CHECK CONSTRAINT no banco. |
| `endereco` | `text?` | ✅ | |
| `cidade` | `text?` | ✅ | Filtro case-insensitive em `/events/published`. |
| `estado` | `text?` | ✅ | |
| `status` | `text?`, default `'publicado'` | ❌ **nunca** | CHECK CONSTRAINT: `rascunho`\|`publicado`\|`arquivado`\|`em_analise`\|`recusado`. Campo interno de moderação. |
| `motivo_recusa` | `text?` | ❌ **nunca** | Interno de moderação. |
| `created_by` | `uuid?` | ❌ **nunca** | FK lógica para `auth.users` (Supabase Auth), sem constraint física no schema Prisma. |
| `created_at` | `timestamptz` | ✅ | |
| `updated_at` | `timestamptz` | ✅ | |

Índices: `data_evento`, `status`, `created_by`.

## `Tag` → tabela `tags`

| Campo | Tipo | Exposto? | Observações |
|---|---|---|---|
| `id` | `uuid` | ✅ | |
| `nome` | `text` (unique) | ✅ | |
| `cor` | `text?`, default `'#2563eb'` | ✅ | |
| `created_at` / `updated_at` | `timestamptz?` | ❌ | Não expostos em `TagResponseDto`. |
| `created_by` | `uuid?` | ❌ **nunca** | FK lógica para `auth.users` — não existia no model SQLAlchemy original; campo interno de autoria, mesmo padrão de `Evento.created_by`. |

## `EventoTag` → tabela `evento_tags` (tabela de junção N:N)

`id`, `evento_id`, `tag_id`, `created_at` (nullable com default `now()`). `@@unique([evento_id, tag_id])`. `onDelete: Cascade` em ambas as FKs.

## `Contribuinte` → tabela `contribuintes`

| Campo | Exposto? | Observações |
|---|---|---|
| `id` | ✅ | |
| `github_username` (unique) | ❌ **nunca** | Nenhum consumidor do frontend lê esse campo. |
| `nome`, `avatar_url`, `github_url` | ✅ | |
| `linkedin_url`, `portfolio_url` | ✅ | Nullable. |
| `created_at`, `updated_at` | ❌ | |

Sem coluna de "ativo"/"aprovado"/"destaque" — `GET /contributors` retorna todos os registros sem filtro, ordenado por `nome` (replica o comportamento do legado `ContribuinteRepository.list_all()`).

## `GaleriaAlbum` / `GaleriaFoto` / `Comunidade` (Sprint de galeria)

FKs físicas reais confirmadas via introspecção:

- `galeria_albuns.evento_id → eventos` — `onDelete: SetNull`
- `galeria_albuns.comunidade_id → comunidades` — `onDelete: SetNull`
- `galeria_fotos.album_id → galeria_albuns` — `onDelete: Cascade`

`created_by`/`uploaded_by`/`comunidades.created_by` também têm FK física real para `auth.users`, mas **não** são modeladas como `@relation` no Prisma (mesmo tratamento de "FK lógica" de `Evento.created_by`) — são resolvidas por nome via `UserProfile`, nunca expostas cruas.

`GaleriaAlbum`: `id`, `evento_id?` (unique), `comunidade_id?`, `created_by?`, `created_at?`, `updated_at?`.
`GaleriaFoto`: `id`, `album_id`, `url`, `storage_path?` (**nunca exposto** — path interno de storage), `legenda?`, `ordem?` (default `0`), `uploaded_by?`, `created_at?`.
`Comunidade`: `id`, `nome`, `created_by?`, `created_at?`, `updated_at?`.

A galeria está em produção (`GET /gallery/albums/public`), coberta por testes de contrato (`test/contract.spec.ts`).

## Banco local

O schema do banco local do Docker (`docker/postgres/init/01-schema.sql`) é gerado a partir deste mesmo `schema.prisma` (`npm run db:schema`), e o job `db-schema` do CI confere se os dois estão em dia. Ao mudar o `schema.prisma`, regenere o arquivo e rode `npm run db:reset`. Ver [Configuração e Setup Local](Configuração-e-Setup-Local#banco-local-docker).

## `UserProfile` → tabela `user_profiles`

Modela **apenas 3 colunas** das que existem na tabela real (`github_username`, `avatar_url`, `whatsapp`, `bio`, `data_nascimento` etc. existem mas não são modeladas) — reduz superfície exposta e mantém o Prisma Client enxuto:

`user_id` (PK), `nome?`, `sobrenome?`.

Usada só para resolver `created_by_nome`/`uploaded_by_nome` na galeria via `resolveProfileName()` (concatena `nome` + `sobrenome`, `null` se o profile não existir ou os dois campos forem vazios — réplica de `_profile_display_name` do legado Python).

## Campos nunca expostos na API pública

Resumo de todo campo que existe no banco/schema mas que **nenhum DTO de resposta expõe**, verificado tanto pelo mapeamento manual `fromEntity`/`from` de cada DTO quanto pelo teste de contrato (`test/contract.spec.ts`, listas `FORBIDDEN_KEYS`):

- `Evento.status`, `Evento.motivo_recusa`, `Evento.created_by`
- `Tag.created_by`, `Tag.created_at`, `Tag.updated_at`
- `Contribuinte.github_username`, `Contribuinte.created_at`, `Contribuinte.updated_at`
- `GaleriaAlbum.evento_id`, `GaleriaAlbum.comunidade_id`, `GaleriaAlbum.created_by`
- `GaleriaFoto.album_id`, `GaleriaFoto.uploaded_by`, `GaleriaFoto.storage_path`

## Por que a role somente-leitura importa aqui

Mesmo que um bug introduzisse um `prisma.evento.update(...)` em algum service, a chamada falharia em runtime com erro de permissão do Postgres — a role `public_api_readonly` só tem `GRANT SELECT` no schema `public`. A garantia de "API somente-leitura" não depende de revisão de código estar sempre certa; é reforçada no nível do banco.
