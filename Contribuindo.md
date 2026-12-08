# Contribuindo

> Esta página resume o [`CONTRIBUTING.md`](https://github.com/cafebugado/backendeventos-public-api/blob/development/CONTRIBUTING.md) do repositório. Em caso de divergência, **o `CONTRIBUTING.md` é a fonte de verdade**.

## Fluxo de branches

- Toda feature/correção nasce de **`development`** (nunca de `production`, exceto `hotfix/*`) e é apagada após o merge.
- PR sempre: `feature-branch → development`, e depois `development → production` (a **promoção**) quando estiver pronto para ir ao ar.

| Prefixo | Uso |
|---|---|
| `feat/` | nova funcionalidade |
| `fix/` | correção de bug |
| `chore/` | manutenção, build, dependências, configuração |
| `docs/` | documentação |
| `refactor/` | refatoração sem mudança de comportamento |
| `test/` | testes |
| `hotfix/` | correção urgente indo direto para `production` |

```bash
git checkout development
git pull origin development
git checkout -b feat/endpoint-busca-por-tag
# ... commits ...
git push -u origin feat/endpoint-busca-por-tag
# abrir PR: feat/endpoint-busca-por-tag -> development
```

## Conventional Commits

Validado pelo `commitlint` no hook `commit-msg` do Husky, **antes mesmo do push**. O hook `pre-commit` também roda o `check:secrets`.

```
<tipo>(<escopo opcional>): <descrição no imperativo>
```

```
feat: adiciona endpoint de listagem de eventos por tag
fix: corrige serialização de data_evento no controller de eventos
docs: atualiza README com instruções de setup local
```

Tipos aceitos: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`. A descrição não começa com letra maiúscula.

**O título do PR importa:** PRs entram em `development` por squash, então o título vira a mensagem do commit e define a próxima versão (`feat` → minor, `fix` → patch, o resto não gera versão). O check `pr-title` bloqueia títulos fora do padrão.

## Ambiente local

Não precisa de credencial nenhuma: `cp .env.example .env`, `npm install`, `npm run db:up` e `npm run start:dev`. Ver [Configuração e Setup Local](Configuração-e-Setup-Local).

## Antes de abrir a PR

```bash
npm ci
npm run lint:check        # ou `npm run lint` para corrigir o que der
npm run build
npm run test:cov          # unitários + cobertura (mínimo 80% em events/tags/contributors/gallery)
npm run test:e2e
npm run db:schema:check   # só se mexeu no schema.prisma
npm run test:smoke        # opcional, com o banco local e a API rodando
```

Unitários e e2e usam o Prisma mockado e não precisam de banco. O smoke roda contra o Postgres local do Docker.

## O que precisa para o merge

| Destino | Aprovações | Checks obrigatórios | Como entra |
|---|---|---|---|
| `development` | **1**, de outra pessoa (push novo invalida) | `lint`, `build`, `unit-tests`, `e2e-tests`, `pr-title` | squash |
| `production` | **1 do CODEOWNER** (push novo invalida) | os de `development` + `verify-pr-source` | **merge commit**, nunca squash |

Nas duas: branch atualizada com a base, conversas resolvidas, regras valendo também para admins. Além dos checks obrigatórios, o CI roda `db-schema`, `smoke-local` e CodeQL; mantenha tudo verde. PRs de quem não é colaborador só rodam os workflows depois que um colaborador aprovar.

Ver [CI/CD e Deploy](CI-CD-e-Deploy) para o detalhe de cada workflow, as releases e o Dependabot.

## Revisão de PR

Use o template do repositório (`.github/pull_request_template.md`): descrição, tipo de mudança, como testar e o checklist (Definition of Done). Como as PRs apontam para `development`, um `Closes #N` não fecha a issue sozinho; feche manualmente depois do merge.
