<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## Template maintenance

- Use pnpm; Node 24 is recommended. Run lint, typecheck, tests and build.
- Keep the shared files in scripts/shared-files.json identical in main and
  template-with-auth, and run check:sync against the companion branch.
- Import shared UI components and typography from @un-eosg/ui. Use brand tokens
  through globals.css; check the UI catalogue before creating a composition.
- Keep secrets and database access in server code. Never add runtime writes or
  automatic imports to systemchart. The explicit administrator bootstrap must
  remain a no-op whenever that schema already exists.
- Document search is intentionally absent.
- Keep setup steps in README and docs consistent with actual file locations.

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

## Upgrades

When a Next.js upgrade is due, report it first. Change versions only with package manager commands, never by editing `package.json` or the lockfile. Use releases that are at least 7 days old.
