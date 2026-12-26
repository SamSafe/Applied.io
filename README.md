# Applied.io

A job-application tracker that fills itself in from email. A "thanks for applying" message creates the application, interview and rejection emails move it along, silence marks it ghosted, and the whole search becomes a Sankey diagram.

> **Archived, December 2026.** The app works locally but was never deployed, and development has stopped. [Why it stopped](#why-it-stopped) explains the decision.

![Insights page with response, interview and ghost rates above a Sankey diagram of 17 applications](docs/images/insights.png)

![Pipeline page listing applications with a progress track and current status for each](docs/images/pipeline.png)

Both screenshots use the synthetic data from `pnpm seed:dev`.

## How it works

You add a forwarding rule in your mail provider, and job-related mail goes to a private address. From there:

1. A Cloudflare Worker stores the raw email and queues it.
2. The queue consumer unwraps the forward, checks that it came through your own mailbox, and drops job alerts and newsletters.
3. Claude classifies what's left and pulls out the company, role and a supporting quote.
4. Ordinary code matches the result to an application and decides whether to record it or ask you.

Three decisions shaped the design:

- **Status is a history, not a field.** Each application is an append-only event log. Current status, ghosting, stats and the Sankey are all derived from it. ([Data model](docs/DATA_MODEL.md))
- **Never silently wrong.** An update is applied automatically only when the sender is verified, the classifier is highly certain and the match is clear. Everything else waits in a review queue, and every automatic change can be undone. ([Email pipeline](docs/EMAIL_PIPELINE.md))
- **Minimum data.** The app sees only what your filter forwards and deletes raw email within 30 days. ([Security and privacy](docs/SECURITY_PRIVACY.md))

## What was finished

| Area | State |
|---|---|
| Event log, matching, stats and Sankey logic | Built and tested |
| Web app: pipeline, detail timeline, review queue, insights, settings | Built |
| Email parsing, sender checks, classification and automatic updates | Built and tested with synthetic email |
| Classifier accuracy on real email | Not measured |
| Forwarding from live Gmail, Outlook and iCloud accounts | Not tested; needs a domain |
| Emailed sign-in links, hosting, public beta | Not built |

The [roadmap](docs/ROADMAP.md) keeps the full task list as it stood when work stopped.

## Run it locally

Requires Node 22 or later and pnpm (`corepack enable`).

```sh
pnpm install
cp apps/worker/.dev.vars.example apps/worker/.dev.vars    # then set BETTER_AUTH_SECRET
pnpm --filter @apptracker/worker db:migrate:local
pnpm --filter @apptracker/web build                       # the Worker serves this build
pnpm --filter @apptracker/worker dev                      # http://localhost:8787
```

Sign in with any email address. The sign-in link prints in the Worker's console instead of being emailed. To load the demo data after signing in:

```sh
pnpm seed:dev you@example.com --reset
```

`--reset` deletes that local user's existing applications first.

To send a test email through the pipeline, create a forwarding address in Settings, then run `pnpm mail:send packages/mail/fixtures/public/gmail-autoforward-greenhouse.eml <address>`. Classification needs an `ANTHROPIC_API_KEY` in `.dev.vars`; without one, relevant mail waits unclassified.

`pnpm check` runs lint, dependency rules, type checks and tests. Build the web app first, as above.

## Code layout

| Path | Contents |
|---|---|
| `packages/core` | Event rules, derived status, matching, stats and Sankey. Pure TypeScript with no I/O. |
| `packages/mail` | Email parsing, sender verification, prefilter, classifier and evaluation runner |
| `apps/worker` | Cloudflare Worker: API, inbound email, queue, retention job and database |
| `apps/web` | React and Vite app |

Built with TypeScript, Cloudflare Workers (Email Routing, Queues, D1, R2), Hono, Drizzle, Better Auth, React and the Anthropic API. [Architecture](docs/ARCHITECTURE.md) covers the reasoning, and [Product](docs/PRODUCT.md) covers the market and competitors.

## Why it stopped

Applied.io was meant to replace a tracker kept by hand in Notion or a spreadsheet. A general AI assistant with access to email and a spreadsheet can now do much of that on a schedule, without a separate app to host and maintain. The remaining market is crowded, and customers leave once they're hired.

The parts most worth reusing are the event-log model in `packages/core` and the gate that decides when an AI result is safe to apply, in [`plan.ts`](packages/mail/src/classify/plan.ts).
