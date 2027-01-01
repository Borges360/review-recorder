---
name: git-flow
description: Aplica Git Flow no review-recorder — branches feature/release/hotfix, Conventional Commits e PRs. Use ao criar branches, preparar releases, hotfixes ou quando o usuário pedir versionamento/git flow.
---

# Git Flow — review-recorder

Referência completa: [docs/GITFLOW.md](../../docs/GITFLOW.md)

## Branches

- `main` — produção
- `develop` — integração (base para features)
- `feature/*`, `release/*`, `hotfix/*`

## Feature (padrão)

```bash
git checkout develop
git pull origin develop
git checkout -b feature/descricao-curta
# commits...
git push -u origin feature/descricao-curta
# PR → develop
```

## Commits

```
feat(scope): imperativo curto
fix(voice): handle empty chunk
docs: update AGENTS.md
test(timeline): add correlation case
chore(release): bump to 1.2.0
```

## Release

A automação cria `release/X.Y.Z` igual à `main` e abre o PR `develop` → release. Depois do merge, grava versão e changelog e abre o PR para `main`; a tag nasce lá. Não crie branch de release, versão nem tag à mão. Correção em validação: `ajuste/<nome>` a partir da release, com PR para ela.

## Hotfix

```bash
git checkout -b hotfix/descricao origin/main
# fix, commit, push: a automação grava a versão e abre o PR → main
```

## Regras

- Nunca force-push em `main`/`develop`
- PRs de feature sempre para `develop`
- Hotfix PR para `main`
