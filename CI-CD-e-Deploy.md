# CI/CD e Deploy

## Modelo de branches

Duas branches de longa duração (ver [Contribuindo](Contribuindo) para o fluxo completo de PR):

- **`production`** — reflete o que está (ou vai) para produção. **Protegida**: só aceita PR vindo de `development` ou de `hotfix/*`; push direto bloqueado.
- **`development`** — branch de integração do dia a dia. Push direto também bloqueado; toda mudança entra via PR.

## Workflow `CI` (`.github/workflows/ci.yml`)

Dispara em todo `pull_request` e `push` para `production`/`development`. 4 jobs em **paralelo** (não sequenciais):

```
┌────────┐  ┌────────┐  ┌─────────────┐  ┌────────────┐
│  lint  │  │ build  │  │ unit-tests  │  │  e2e-tests │
└────────┘  └───────┘  └─────────────┘  └────────────┘
```

Todos rodam em `ubuntu-latest`, Node 22.x, com `npx prisma generate` antes do passo específico (o Prisma Client precisa existir para o TypeScript compilar/rodar, mesmo em lint). Detalhes de cada job em [Testes e Qualidade](Testes-e-Qualidade#o-que-o-ci-valida-em-cada-prpush).

`concurrency` cancela execuções antigas do mesmo PR/branch quando chega um push novo (`cancel-in-progress: true`) — evita gastar minutos de CI num commit já obsoleto.

## Workflow `Verify PR Source Branch` (`.github/workflows/verify-pr-source.yml`)

Roda **só** em PRs com destino `production`. Bloqueia o merge se o PR não vier de `development` ou de uma branch `hotfix/*` — reforça em automação a mesma regra que a proteção de branch já descreve, com uma mensagem de erro explicativa (`::error::`) caso falhe.

## Workflow `CodeQL` (`.github/workflows/codeql.yml`)

Análise estática de segurança (`javascript-typescript`), em todo push/PR para `production`/`development` e **semanalmente** (segunda-feira, 03:30 UTC — 00:30 horário de Brasília padrão). **Não bloqueia** PRs; gera alertas na aba **Security** do repositório.

## Dependabot (`.github/dependabot.yml`)

Duas frentes, ambas com PR semanal (segunda-feira) para a branch `development`:

- **npm**: dependências de produção e desenvolvimento (agrupa dev-dependencies num único PR). **Ignora explicitamente** saltos de major em `prisma`/`@prisma/client` — decisão deliberada do time, ver a nota sobre Prisma 7 em [Arquitetura](Arquitetura#nota-sobre-prisma-7). Patches/minors dentro do 6.x continuam liberados.
- **github-actions**: versões das actions usadas nos workflows.

## `CODEOWNERS`

Hoje um único responsável pelo repositório inteiro (`* @darioreisjr`), com "Require review from Code Owners" ativo na proteção da branch `production` — o merge fica bloqueado até essa aprovação. O arquivo já documenta o padrão para quando o time crescer (regras por pasta, com a mais específica vencendo por ser a última a casar).

## Deploy

A aplicação roda em ambiente **serverless** (comentários no código e nos testes confirmam **Vercel** — ver a nota sobre assets estáticos do Swagger UI em [Swagger e OpenAPI](Swagger-e-OpenAPI#por-que-o-swagger-ui-é-carregado-via-cdn-jsdelivr-não-estático-local)). Duas implicações diretas disso já resolvidas no código:

- **Assets estáticos do Swagger UI não são servidos corretamente** pela Vercel — resolvido servindo-os via CDN (jsdelivr) em vez de estático local.
- `DATABASE_URL` usa o **pooler transacional** do Supabase (porta `6543`, `pgbouncer=true&connection_limit=1`) — modo recomendado para ambientes serverless, onde cada invocação pode abrir uma conexão nova; `DIRECT_URL` (porta `5432`) é usada só por tooling (`prisma db pull`/`migrate`), nunca pela aplicação em runtime.

> Nota: não há, no snapshot de código analisado, um workflow de GitHub Actions dedicado a *deploy* (ex.: `vercel deploy` num step de CI) — o deploy provavelmente acontece via integração nativa da Vercel com o repositório GitHub (deploy automático em push), fora dos workflows versionados aqui. Se houver um passo de deploy manual ou uma configuração adicional (ex.: `vercel.json`), documente-o nesta página.
