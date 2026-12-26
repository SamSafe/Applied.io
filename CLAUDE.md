# Applied.io

**Archived December 2026.** Development has stopped; don't start roadmap work unless the user reopens it.

Job-application tracker that fills itself in from forwarded email: application, interview and rejection
emails move each application through an append-only event log, and Insights draws the Sankey. pnpm
monorepo: Cloudflare Worker (Hono, Drizzle on D1, R2, Queues, Email Routing, Better Auth) in
`apps/worker`, React + Vite SPA in `apps/web`, shared `packages/core` and `packages/mail`, Anthropic API
for email classification. Not deployed yet (staging is configured but unfinished). README is the
overview; the design lives in `docs/`.

## Run and test (Windows)

- Node 22+ (`.nvmrc` is 22; with fnm set up, `cd` here switches to it) and pnpm 10 (installed). Use pnpm,
  never npm, in this repo.
- First time: `pnpm install`, copy `apps/worker/.dev.vars.example` to `apps/worker/.dev.vars` and ask the
  user to set `BETTER_AUTH_SECRET` (secrets files are blocked from edits), then
  `pnpm --filter @apptracker/worker db:migrate:local`.
- Run: `pnpm --filter @apptracker/web build`, then `pnpm --filter @apptracker/worker dev`
  (http://localhost:8787; the Worker serves the SPA build). For UI work with hot reload also run
  `pnpm --filter @apptracker/web dev` (port 5173). Magic-link sign-in URLs print in the wrangler console.
- Demo data: `pnpm seed:dev you@example.com --reset` (local only). Test mail:
  `pnpm mail:send packages/mail/fixtures/public/<file>.eml <address>`.
- Checks before calling a change done: `pnpm run check` (Biome lint, dependency rules, types, tests), plus
  `pnpm --filter @apptracker/web build` (CI runs it).

## Rules

- **Status is history.** Never add a mutable status field: current status, ghosting, stats and the Sankey
  are derived from the event log (`docs/DATA_MODEL.md`).
- **Never silently wrong.** An email-driven change is either high-confidence and undoable, or it goes to the
  review queue (`docs/EMAIL_PIPELINE.md`).
- **Dependency rules** (`scripts/check-deps.mjs`): core depends on nothing; mail on core; worker on core and
  mail; web on core only and talks to the worker over HTTP.
- **Privacy:** raw email is deleted after 30 days; only `fixtures/public/` mail may be committed. The private
  eval corpus never goes in the repo, logs or prompts beyond the classifier call
  (`docs/SECURITY_PRIVACY.md`).
- Schema: edit Drizzle schema, `pnpm --filter @apptracker/worker db:generate`, commit the migration.
- Deploys (`deploy:staging`, any `wrangler deploy`, remote D1 migrations, Cloudflare resources) need the
  user's OK. `wrangler.jsonc` still has `REPLACE_WITH_*` placeholders.
- UI follows `apps/web/DESIGN.md`.
