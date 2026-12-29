# AGENTS.md

Conventions for AI coding agents working on this theme.

- Read [docs/02-architecture.md](./docs/02-architecture.md) and [docs/09-conventions.md](./docs/09-conventions.md) before changing code.
- **pnpm only.** Dependencies use exact versions, without `^` or `~`.
- Prettier formats everything, because Oxfmt doesn't support Liquid.
- `assets/` is committed build output: run `pnpm build` before committing, never edit it by hand.
- Before finishing: `pnpm format:check`, `pnpm typecheck` and `pnpm build`.
