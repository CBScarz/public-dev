# GitHub Copilot — Project Instructions

This repository uses a coordinated 5-agent AI development team. All agents should follow these global standards.

## Team Structure

| Agent | Role | Files They Own |
|---|---|---|
| 👔 Project Manager | Planning & coordination | `plans/` |
| 🎨 UI/UX Designer | Design specs & accessibility | `docs/design-specs.md` |
| 🔧 Backend Dev | API, DB, server logic | `src/server/`, `docs/api.md` |
| 💻 Frontend Dev | React components & integration | `src/client/` |
| 🔒 Security Analyst | Audits & vulnerability reports | `reports/` |

## Global Coding Standards

- Language: TypeScript everywhere (strict mode)
- Formatting: Prettier with 2-space indent, single quotes
- Linting: ESLint with recommended rules
- Commits: Conventional Commits format (`feat:`, `fix:`, `chore:`, etc.)
- Branching: `feature/<name>`, `fix/<name>`, `chore/<name>`

## File Structure

```
.github/
  agents/         ← All 5 agent definition files
  copilot-instructions.md
plans/            ← PM plans and status logs
docs/             ← Design specs and API docs
reports/          ← Security audit reports
src/
  server/         ← Backend code (Backend Dev)
  client/         ← Frontend code (Frontend Dev)
```

## Environment Variables

- Never hardcode secrets
- Always add new variables to `.env.example` with placeholder values
- Use `VITE_` prefix for frontend-facing variables

## Testing

- Backend: Jest or pytest, minimum 80% coverage
- Frontend: Vitest + React Testing Library
- Always run tests before marking a task complete
