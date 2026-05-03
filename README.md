# LooksQuest Web

Landing page scaffolding for LooksQuest, a mobile app coming soon.

## Stack

- **Web apps:** [Next.js](https://nextjs.org) (App Router)
- **Package manager:** [pnpm](https://pnpm.io)
- **Node:** `24` (pinned via `.nvmrc` and CI)
- **Task runner:** [Turborepo](https://turbo.build)
- **Typecheck:** [`tsgo`](https://github.com/microsoft/typescript-go) from `@typescript/native-preview`
- **Lint/Format:** [`oxlint`](https://oxc.rs/docs/guide/usage/linter) + [`oxfmt`](https://oxc.rs)
- **Git hooks:** [Husky](https://typicode.github.io/husky) + [lint-staged](https://github.com/lint-staged/lint-staged)

## Structure

```
looksquest-web/
├─ apps/
│  └─ web/              # Next.js landing page
├─ .github/workflows/   # CI (Node 24)
├─ .husky/              # Git hooks
├─ turbo.json           # Task pipeline
├─ pnpm-workspace.yaml  # Workspace config
├─ tsconfig.base.json   # Shared TS config
└─ .oxlintrc.json       # Lint config
```

## Getting started

```bash
nvm use                # Node 24
pnpm install
pnpm dev               # http://localhost:3000
```

## Scripts (root)

| Command             | What it does                    |
| ------------------- | ------------------------------- |
| `pnpm dev`          | Start the Next.js dev server    |
| `pnpm build`        | Build all apps via Turbo        |
| `pnpm lint`         | Lint with `oxlint`              |
| `pnpm lint:fix`     | Lint with autofix               |
| `pnpm format`       | Format with `oxfmt`             |
| `pnpm format:check` | Check formatting (CI)           |
| `pnpm typecheck`    | Typecheck with `tsgo` via Turbo |
| `pnpm clean`        | Remove build/cache artifacts    |

## Git hooks

Husky runs `lint-staged` on `pre-commit`, which invokes `oxlint --fix` and `oxfmt` on staged files.
