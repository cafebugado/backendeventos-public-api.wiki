# CI/CD e Deploy

## Modelo de branches

Duas branches de longa duração (ver [Contribuindo](Contribuindo) para o fluxo de PR):

- **`development`**: integração do dia a dia. Push direto bloqueado; toda mudança entra via PR, **por squash**, com 1 aprovação.
- **`production`**: branch padrão do repositório, reflete produção. Só aceita PR vindo de `development` ou de `hotfix/*`, **por merge commit** (nunca squash), com aprovação do CODEOWNER.

Fluxo normal: `feat/*` → `development` (squash) → **promoção** `development` → `production` (merge commit) → release → PR automático de **sincronização** `production` → `development` (merge commit).

> Por que merge commit na promoção: squash quebra o parentesco entre as branches, e a promoção seguinte vem com conflito ou commits repetidos. Já aconteceu (#2, #50).

## Workflows

| Workflow | Arquivo | Quando roda | O que faz |
|---|---|---|---|
| `CI` | `ci.yml` | PR e push para `development`/`production` | lint, build, testes, schema, smoke e release. Ver [Testes e Qualidade](Testes-e-Qualidade#o-que-o-ci-valida-em-cada-prpush). |
| `PR title` | `pr-title.yml` | todo PR (`pull_request`) | Valida o título em Conventional Commits, porque o título vira a mensagem do commit de squash e define a versão. |
| `Verify PR Source Branch` | `verify-pr-source.yml` | PR para `production` | Bloqueia se a origem não for `development` ou `hotfix/*`. |
| `CodeQL` | `codeql.yml` | PR/push e segunda-feira 03:30 UTC | Análise estática de segurança; não bloqueia, gera alertas na aba Security. |
| `Discord` | `discord-notify.yml` | issues, PRs (`pull_request_target`), reviews, CI, deploys, push, release | Notificações da equipe no Discord. Ver abaixo. |
| `Discord · Health` | `discord-health.yml` | a cada 5 min | Checa `/health` de produção e desenvolvimento e avisa quando o estado muda. |
| `Discord · Resumo semanal` | `discord-weekly.yml` | segunda 12:00 UTC (09:00 de Brasília) | Resumo da semana no `#api-geral`. |

### `pull_request_target` bloqueado por padrão

Desde **02/12/2026**, o GitHub bloqueia `pull_request_target` em repositórios públicos que não têm uma política de eventos do Actions; o run falha com *startup failure*. Por isso:

- o `PR title` usa `pull_request` (só lê o título, não precisa de secrets) (#136);
- o `Discord` continua em `pull_request_target`, porque precisa dos secrets dos webhooks também em PRs do Dependabot. Ele foi liberado pela política **`permite-pull-request-target-discord`** (Settings → Actions → Policies), ativa, com alvo só em `.github/workflows/discord-notify.yml` e **sem** restrição de atores. O workflow nunca faz checkout do código do PR.

Não crie workflow novo com `pull_request_target`. Se for indispensável, inclua o arquivo numa política do Actions.

## Releases

Geradas pelo [semantic-release](https://semantic-release.gitbook.io/) no job `release` do CI (configuração em `.releaserc.json`), só em push e depois de todos os outros jobs passarem.

| Branch | Tipo | Exemplo |
|---|---|---|
| `development` | pré-release | `v0.0.3-dev.1` |
| `production` | release estável (latest) | `v0.0.3` |

- `feat` → minor; `fix`/`perf` → patch; `BREAKING CHANGE` → minor (regra do `.releaserc.json` enquanto estamos em `0.x`); só `chore`/`docs`/`test`/`ci`/`style`/`refactor`/`build` → **nenhuma release**.
- As notas saem em português, agrupadas por tipo, na página da release e no Discord. Não há `CHANGELOG.md` commitado.
- O `lint` roda `npm run check:release-notes` em todo PR, para pegar antes uma atualização incompatível das ferramentas de release.
- O job usa o token do GitHub App **`cafe-bugado-release-api`**, para que a release publicada dispare o workflow do Discord e o PR de sincronização rode o CI (ações feitas com o `GITHUB_TOKEN` não disparam outros workflows).

### Sincronização `production` → `development`

A tag da release estável fica no merge commit da `production`, que não existe na `development`. Depois de cada release estável, o job `release` abre automaticamente o PR **"chore: sincroniza production em development (vX.Y.Z)"** (só se a `production` tiver commits que a `development` não tem e não houver outro aberto). Ele não muda arquivos, só junta os históricos. **Faça o merge com merge commit**: com squash a tag não entra no histórico da `development`, e as pré-releases seguintes calculam a versão errada.

## Dependabot

Configuração em `.github/dependabot.yml`. **O Dependabot lê esse arquivo da branch padrão (`production`)**: uma mudança só vale depois de promovida.

- **npm** e **github-actions**, toda segunda-feira, com PRs para a `development`.
- **`cooldown` de 7 dias**: só propõe versões publicadas há pelo menos uma semana (pacotes comprometidos costumam ser retirados do npm nos primeiros dias).
- **Grupos**: `nestjs` (todos os `@nestjs/*` juntos, porque exigem a mesma major), `eslint` (ESLint, `@eslint/*`, `typescript-eslint` e plugins) e `dev-dependencies` (só minor/patch; majors vêm em PRs individuais).
- **Ignorados**: `typescript` a partir da 7; majors de `@types/node` (acompanha o Node 22), `prisma` e `@prisma/client` (fixado no 6.x); `conventional-changelog-conventionalcommits` a partir da 10 (quebra as notas de release); majors do `chokidar` (precisa acompanhar a versão do `@nestjs/cli`, ver o README).
- **Alertas e security updates** ligados. Os PRs de segurança **sempre** têm a `production` como base (ignoram o `target-branch`) e falham no `verify-pr-source`. Quando um aparecer, troque a base: `gh pr edit <n> --base development`, e siga o fluxo normal.
- Os PRs do Dependabot também precisam de 1 aprovação na `development`. Se um PR estiver só atrás da `development` (sem conflito), atualize a branch com `gh pr update-branch <n>`; o Dependabot só refaz sozinho os PRs com conflito.

## `CODEOWNERS`

Hoje um único responsável pelo repositório inteiro (`* @darioreisjr`), com "Require review from Code Owners" na proteção da `production`: o merge fica bloqueado até essa aprovação. O arquivo documenta o padrão para quando o time crescer (regras por pasta, valendo a última que casar).

## Vercel

O deploy é feito pela **integração nativa da Vercel com o GitHub** (time `cafe-bugados-projects`). Não há `vercel.json` nem step de deploy nos workflows.

| Ambiente | Branch | Endereço |
|---|---|---|
| Production | `production` | <https://v3.api.eventoscafebugado.cafebugado.com.br> (domínio próprio) |
| Preview de desenvolvimento | `development` | `backendeventos-public-api-git-development-cafe-bugados-projects.vercel.app` |
| Preview de PR | cada PR | sem credencial de banco, **responde 500 de propósito** |

O endereço curto `backendeventos-public-api.vercel.app` **não é deste projeto**.

### Variáveis de ambiente

| Variável | Production | Preview (só `development`) | Por quê |
|---|---|---|---|
| `DATABASE_URL` | ✅ | ✅ | Pooler do Supabase (porta `6543`, `pgbouncer=true&connection_limit=1`), role `public_api_readonly` |
| `DIRECT_URL` | ✅ | ✅ | Obrigatória na validação de env |
| `CORS_ORIGINS` | ✅ | ✅ | Obrigatória na validação de env |
| `NODE_OPTIONS` = `--experimental-require-module` | ✅ | ✅ | **NestJS 12 é ESM-only**: sem ela, `ERR_REQUIRE_ESM` no boot e 500 em todas as rotas |
| `SWAGGER_USER` / `SWAGGER_PASSWORD` | opcional | opcional | Basic Auth no `/docs` |

- **Variável nova:** cadastre em **Production** e no **Preview da `development`**, senão o ambiente de desenvolvimento cai (#84).
- **Previews de PR não recebem credencial**: o código de um PR não deve ter acesso ao banco. PRs são validados contra um Postgres real pelo job `smoke-local`.
- **Antes de promover algo que muda o runtime** (Node, framework, formato de módulo), confira o deploy da `development`: é o único ambiente com as restrições reais da Vercel.
- Assets estáticos do Swagger UI não são servidos pela Vercel; por isso vêm de CDN (ver [Swagger e OpenAPI](Swagger-e-OpenAPI)).

### Depois de uma promoção

1. Acompanhe o `CI` da `production` (inclui o `release`).
2. Confira o deploy de Production e chame, no domínio próprio, `/health`, `/events/published` e `/docs` (todas devem responder 200).
3. Se saiu release estável, faça o merge do PR de sincronização com merge commit.

## Discord

As notificações vão para os canais da equipe **Eventos API Pública** (`#api-tarefas`, `#api-prs`, `#api-github`, `#api-deploys`, `#api-alertas`, `#api-geral`). Configuração (variável `DISCORD_CONFIG`, secrets `DISCORD_WEBHOOKS` e `DISCORD_BOT_TOKEN`, também cadastrados como Dependabot secrets) e detalhes de cada canal em [`.github/discord/README.md`](https://github.com/cafebugado/backendeventos-public-api/blob/development/.github/discord/README.md).
