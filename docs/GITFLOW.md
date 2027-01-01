# Git Flow

Este repositório segue [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/) com branches permanentes `main` e `develop`.

## Branches

```
main ─────●─────────────●──────── hotfix/* ──●
           \           /                    /
            release/* ●                    /
                     /                    /
develop ──●──●──●──●──●──●── feature/* ──●
```

### Permanentes

| Branch | Propósito |
|--------|-----------|
| `main` | código em produção; sempre estável e taggeável |
| `develop` | integração contínua; base para features |

### Temporárias

| Padrão | Criada de | Merge em | Exemplo |
|--------|-----------|----------|---------|
| `feature/<nome>` | `develop` | `develop` | `feature/voice-offline-mode` |
| `release/<versão>` | `main` (recebe a `develop` por PR) | `main` | `release/1.1.0` |
| `ajuste/<nome>` | release aberta | release | `ajuste/filtro` |
| `retorno/v<versão>` | tag na `main` | `develop` | `retorno/v1.1.0` |
| `hotfix/<nome>` | `main` | `main` + `develop` | `hotfix/transcriber-crash` |

## Fluxos

### Feature

```bash
git checkout develop
git pull origin develop
git checkout -b feature/minha-feature

# ... commits ...

git push -u origin feature/minha-feature
# Abrir PR → develop
```

### Release

Feita pela automação (`gitflow-release`); não crie a branch, a versão nem a tag à mão.

1. Merge na `develop` com `feat`, `fix` ou `perf` cria `release/X.Y.Z` igual à `main` e abre o PR `develop` → `release/X.Y.Z`.
2. Aprovar esse PR é a decisão de lançar: a automação grava a versão, fecha o changelog e abre o PR para `main`.
3. Correção durante a validação: `ajuste/<nome>` a partir da release, com PR para ela.
4. O merge na `main` cria a tag `vX.Y.Z` e o PR `retorno/vX.Y.Z` → `develop`. Use merge commit e não apague a `develop`.

### Hotfix

```bash
git checkout -b hotfix/critical-fix origin/main
# ... fix ...
git push -u origin hotfix/critical-fix
# A automação grava a versão e abre o PR → main; depois do merge, cria a tag e o retorno
```

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(browser): add manual screenshot hotkey
fix(voice): handle empty audio chunks
docs: update AGENTS.md architecture section
test(timeline): cover correlation edge cases
chore(deps): bump playwright to 1.53
```

## Proteção de branches (recomendado no GitHub)

- `main`: require PR, status checks (CI), no direct push
- `develop`: require PR, status checks

## Setup inicial (já feito no repo)

```powershell
.\scripts\setup-git-flow.ps1
```

Ou manualmente:

```bash
git checkout -b develop
git push -u origin develop
```
