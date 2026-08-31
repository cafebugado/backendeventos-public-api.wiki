# Contribuindo

> Esta página resume `CONTRIBUTING.md` do repositório. Em caso de divergência futura entre este wiki e o arquivo, **o `CONTRIBUTING.md` no repositório é a fonte de verdade** (é o que o CI e o GitHub realmente aplicam).

## Fluxo de branches

- Toda feature/correção nasce de **`development`** (nunca de `production`, exceto `hotfix/*`) e é apagada após o merge.
- PR sempre: `feature-branch → development`, e depois `development → production` quando pronto para ir ao ar.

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

Validado automaticamente pelo `commitlint` no hook `commit-msg` do Husky, **antes mesmo do push** chegar ao GitHub.

```
<tipo>(<escopo opcional>): <descrição no imperativo>
```

```
feat: adiciona endpoint de listagem de eventos por tag
fix: corrige serialização de data_evento no controller de eventos
docs: atualiza README com instruções de setup local
chore: atualiza dependências de desenvolvimento
refactor: extrai validação de slug para um pipe reutilizável
test: cobre cenário de contribuidor duplicado no service
```

Tipos aceitos: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.

## Antes de abrir a PR

```bash
npm ci
npx prisma generate
npm run lint          # com --fix, corrige o que der automaticamente
npm run build
npm run test:cov      # unitários + cobertura (mínimo 80% em events/tags/contributors/gallery)
npm run test:e2e
```

Nenhum desses passos exige um Postgres real ou credenciais do Supabase — todo o Prisma é mockado nos testes (ver [Testes e Qualidade](Testes-e-Qualidade)).

## O que o CI valida automaticamente

Ver [CI/CD e Deploy](CI-CD-e-Deploy) para o detalhe de cada workflow. Resumo:

- `CI`: lint (sem `--fix`), build, testes unitários com gate de cobertura, testes e2e — em todo PR/push para `development`/`production`.
- `Verify PR Source Branch`: bloqueia merge em `production` se o PR não vier de `development` ou `hotfix/*`.
- `CodeQL`: análise estática de segurança, não bloqueia PR, gera alertas na aba Security.
- **Code Owners**: PR para `production` exige aprovação do dono do código (`.github/CODEOWNERS`) antes do merge.

## Revisão de PR

Use o template padrão do repositório (`.github/pull_request_template.md`) ao abrir a PR — preencha as seções que ele pedir (contexto, mudanças, como testar).
