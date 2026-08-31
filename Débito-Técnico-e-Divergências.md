# Débito Técnico e Divergências

Esta página existe porque documentar "o que o README diz" e documentar "o que o código faz" **não é a mesma coisa**, e um wiki que só repete o README envelhece junto com ele. Tudo abaixo foi verificado lendo o código-fonte real na branch `production` (commit `1021eb3`, 2026-08-31), não copiado de outra documentação.

## 1. O README subestima a galeria — ela já está em produção

O README descreve a galeria como "Sprint 5, ainda bloqueado por um GRANT manual de `auth.*` na role somente-leitura" (seção "Endpoints implementados"). Isso **não reflete o estado atual do código**:

- `GalleryModule` está implementado, registrado em `AppModule`.
- `GET /gallery/albums/public` existe, funciona, e tem um `select` do Prisma que já lida com `evento`, `comunidade`, `fotos` e resolução de nomes via `UserProfile`.
- Está **coberto por um bloco inteiro de teste de contrato** em `test/contract.spec.ts` (`GALLERY_ALBUM_CONTRACT_KEYS`, `GALLERY_FOTO_CONTRACT_KEYS`) — não é um rascunho experimental, é uma feature com contrato travado.

**Risco prático**: qualquer pessoa que leia só o README (não o código) vai concluir que a galeria não está disponível e não vai documentá-la para o frontend, ou vai assumir que precisa negociar um `GRANT` que talvez já tenha sido feito. Recomendo atualizar a tabela de endpoints do README — ou, no mínimo, apontar aqui para este wiki como fonte mais atual.

## 2. Dois endpoints existem no código mas não aparecem na tabela do README

| Endpoint | Onde está no código | No README? |
|---|---|---|
| `GET /events/stats/public` | `EventsController.findStats` | Não |
| `GET /gallery/albums/public` | `GalleryController.findPublicAlbums` | Não (ver item 1) |

Ambos estão documentados em [Endpoints da API](Endpoints-da-API) neste wiki, com schema de resposta confirmado pelo DTO e (no caso da galeria) pelo teste de contrato.

## 3. `prisma/setup-readonly-role.sql`, referenciado no README, não está no repositório

O README instrui: *"crie a role dedicada somente-leitura no SQL Editor do seu projeto Supabase rodando `prisma/setup-readonly-role.sql`"*. No snapshot analisado, a pasta `prisma/` contém **só** `schema.prisma` — o script SQL não existe no repositório (nem em outro lugar do código-fonte).

Hipóteses possíveis, sem confirmação: (a) o script foi criado localmente por quem fez o setup inicial e nunca commitado; (b) foi removido em algum momento sem atualizar o README; (c) vive em outro repositório/local não coberto por este clone. **Vale confirmar com quem tem acesso ao Supabase do projeto** antes de assumir que alguém consegue seguir esse passo do README hoje.

## 4. `SPRINT.md`, referenciado no README, também não está no repositório

O README diz *"Veja `SPRINT.md` para o roadmap completo"*. Esse arquivo não existe no snapshot de código analisado. Mesma ressalva do item acima — pode ter sido movido para um board externo (ex.: GitHub Projects) sem atualizar a referência no README, ou nunca ter sido commitado.

## 5. Nenhum workflow de deploy versionado no repositório

Comentários no código (nota sobre assets estáticos do Swagger UI) confirmam hospedagem em Vercel, mas não há `vercel.json` nem um step de deploy em `.github/workflows/`. Provavelmente é deploy automático via integração nativa Vercel↔GitHub (fora do controle de versão), mas isso é inferência, não algo confirmado no código — vale checar as configurações do projeto na Vercel diretamente.

## O que **não** é divergência, apesar de parecer

Para não confundir debate futuro, dois pontos que são comportamento **intencional documentado no próprio código**, não bugs:

- `data_evento` como texto livre `"DD/MM/YYYY"` em vez de `DateTime` — decisão deliberada de compatibilidade com dado legado (comentário explícito no `schema.prisma`).
- `periodo` e `modalidade` como `String` no Prisma em vez de enum nativo, mesmo `periodo` tendo um CHECK CONSTRAINT no banco — decisão deliberada para não divergir de um `prisma db pull` real.

## Como manter esta página útil

Sempre que o código divergir da documentação (README, este wiki, ou o Swagger), registre aqui com: o que a documentação diz, o que o código faz, e o risco prático da divergência — não só "está desatualizado". Quando uma divergência for corrigida (README atualizado, endpoint documentado, etc.), mova o item para o topo com uma nota `[Resolvido em <data>]` em vez de simplesmente apagá-lo, para manter o histórico de o que já foi encontrado e corrigido.
