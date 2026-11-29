# Backend architecture

## Request flow

```mermaid
sequenceDiagram
  participant B as Browser
  participant P as proxy.ts
  participant R as Route handler
  participant S as Supabase (RLS)
  B->>P: POST /api/leads
  P->>R: pass through, add security headers
  R->>R: parse JSON, validate, trim
  R->>S: insert into leads (as anon or signed-in user)
  S-->>R: ok, or RLS / constraint error
  R-->>B: 201 {ok: true} or 4xx/5xx {error}
```

1. `src/proxy.ts` sees the request first. For `/api/*` it only adds security headers.
2. The route handler parses the body with `request.json()`. The public endpoints (`/api/leads`, `/api/analytics`) catch bad JSON and return `400`.
3. The handler checks types and lengths, trims strings, and truncates optional fields.
4. It creates a Supabase server client with `createSupabaseServerClient()` (`src/lib/supabase/server.ts`). The client uses the publishable key plus the caller's session cookie, so every query runs as either the anonymous role or the signed-in user.
5. Postgres row level security and `check` constraints decide what the query may do. See [database](../database/schema.md).
6. The handler returns JSON. Database errors are not passed to the caller; it gets a fixed message such as `"Unable to save enquiry"` with status `500`.

## Modules and responsibilities

| Module | Responsibility |
| --- | --- |
| `src/app/api/leads/route.ts` | Save an enquiry from the contact form |
| `src/app/api/analytics/route.ts` | Record a `page_view` or `click` event |
| `src/app/api/operations/route.ts` | Read and change the operations kanban board. Signed-in users only |
| `src/app/api/health/route.ts` | Report that the app is up and which commit is deployed |
| `src/app/api/cron/jobs/route.ts` | Run queued Payload jobs. Called by Vercel Cron |
| `src/app/(admin)/auth/signout/route.ts` | Sign the user out of Supabase |
| `src/app/(admin)/velaris/login/page.tsx` | Server Action that signs a user in with email and password |
| `src/lib/analytics.ts` | Build the dashboard summary from `analytics_events`, `leads`, and `content_pages` |
| `src/lib/supabase/server.ts` | Supabase client for Server Components, Server Actions, and route handlers |
| `src/lib/supabase/proxy.ts` | Supabase client for the proxy. Refreshes the session cookie |
| `src/payload.config.ts` | Payload CMS: collections, Postgres adapter, Blob storage, email, locales |
| `src/instrumentation.ts` | On Vercel, attaches Payload's Postgres pool to `attachDatabasePool` so idle connections close cleanly |

## Business logic

Enquiries: the contact form requires name, email, and a consent checkbox in the browser. The API requires a name of at most 160 characters and an email of at most 254 characters containing `@`. Phone is cut to 40 characters, interest to 160, message to 2000. Locale is `fil` if sent as `fil`, otherwise `en`. New leads start with status `new`.

Analytics: every visitor gets a random session id stored in `localStorage`. The tracker records one `page_view` when a page mounts and one `click` for each click on a link or button, labelled with the element's text (cut to 160 characters). If the visitor is signed in, the event also stores their Supabase user id.

Dashboard summary (`getAnalyticsSummary`): for the selected range (12 hours, 24 hours, 7 days, or 30 days) it loads up to 10,000 events and computes:

- page views, clicks, and sessions (distinct session ids with a page view)
- returning sessions (sessions with page views on more than one UTC date) and retention rate
- the five most clicked labels, shown as "residence interest"
- a time series bucketed by hour for ranges of 24 hours or less, by day otherwise
- the six most recent events
- the number of leads in the range and the total number of rows in `content_pages`

Operations board: one board named `Velaris Operations` with five columns (Ideas, Planned, In progress, Review, Published), seeded by the migration. New cards go into the first column with priority `low`, `normal` (default), or `high`. Moving a card sets its column and position; positions below zero become zero.

## Validation and error handling

| Status | Meaning |
| --- | --- |
| `400` | Missing or invalid fields, or malformed JSON on the public endpoints |
| `401` | `/api/operations` without a Supabase session, or `/api/cron/jobs` with the wrong bearer token |
| `500` | The database rejected the query or the job runner threw. The handler logs nothing except in the cron route, which logs `[cron/jobs] Error running jobs:` |

The `/api/operations` handlers call `request.json()` without a catch, so a malformed body there throws and Next.js returns its default `500` response.

Validation in the handlers is repeated in the database as `check` constraints and RLS `with check` clauses, so a client that skips the API and calls Supabase directly with the public key is held to the same limits.

## Integrations

| Service | Used by | How it is configured |
| --- | --- | --- |
| Supabase (Postgres + Auth) | Route handlers, dashboard, login | `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` |
| Postgres via Payload | Payload CMS | `DATABASE_URL`, pool size 3, `push: false` |
| Vercel Blob | Payload `media` uploads | Enabled only when `BLOB_READ_WRITE_TOKEN` is set |
| Resend | Payload email (password resets and other Payload mail) | Enabled only when `RESEND_API_KEY` is set; sender from `RESEND_FROM_ADDRESS` |
| Matterport | Allowed as an iframe source in the CSP | No code embeds it yet |
| Google Fonts | `next/font/google` downloads fonts at build time | None |

## Payload CMS

Payload's admin UI is at `/payload` and its REST API is at `/api/{collection}` (for example `/api/pages`, `/api/media`, `/api/users`), served by the generated catch-all `src/app/(payload)/api/[...slug]/route.ts`. Specific route files under `src/app/api/` take priority over the catch-all.

Collections:

| Collection | Notes |
| --- | --- |
| `users` | Payload's auth collection. Roles: `admin`, `content-editor`, `marketing`, `sales-manager`, `sales-agent` (default), `compliance` |
| `media` | Uploads (JPEG, PNG, WebP, AVIF, SVG, PDF, MP4, WebM) with `thumbnail` 400x300, `card` 768x512, and `hero` 1920x1080 sizes. Publicly readable |
| `pages` | Localized title, rich text, and SEO fields, with drafts and autosave |

Payload localization has `en` and `fil`, with English as the fallback. The public site does not read from Payload yet. Its content comes from `src/lib/content.ts`.

## Background jobs

Vercel Cron calls `GET /api/cron/jobs` once a day at 00:00 UTC (`vercel.json`). The handler runs `payload.jobs.run()`. Payload's `jobs.autoRun` is empty on purpose, because a serverless function cannot keep a polling loop alive. No job tasks or workflows are defined in `payload.config.ts` yet, so the daily run currently finds nothing to do.

There are no other workers, queues, or caches beyond what Next.js and Vercel provide.
