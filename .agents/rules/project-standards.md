---
description: Padrões centrais do review-recorder — leia AGENTS.md
alwaysApply: true
---

# review-recorder — padrões do projeto

Consulte [AGENTS.md](../../AGENTS.md) como fonte de verdade (agnóstica de ferramenta).
Router operacional: `07-workflow-router`. Índice: `.agents/playbooks/playbooks-operacionais-review-recorder.md`.

## Princípios

- Escopo mínimo: não refatorar código não relacionado
- Server usa ESM: imports com extensão `.js`
- Nunca commitar `.env`, `sessions/`, `data/`
- Código/comentários em inglês; docs de usuário em português
- Rodar `npm test` após mudanças no server; `npm run test:e2e` se tocar browser/sessão
- Reiniciar serviços dev localmente quando necessário — regra `06-dev-runtime` (não delegar ao usuário)

## Git Flow

- Features → PR para `develop`
- Hotfixes → PR para `main`
- Commits: Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `chore:`)

## Monorepo

- `server/` — Fastify + Playwright backend
- `ui/` — React Control UI (porta 5179)
- Workspaces npm; lint na raiz

## Rules por contexto

| Contexto | Rule |
|----------|------|
| Server/Fastify | `10-server-fastify` |
| Control UI | `20-ui-react` |
| Browser/HUD | `30-playwright-browser` |
| Sessão/timeline | `40-session-timeline` |
| Voz | `50-voice-transcription` |
| QA/testes | `60-qa-testing` |
