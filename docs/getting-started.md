# Getting started

These steps set up a local copy of the app. The public site runs with no configuration at all; the team workspace, enquiry form, analytics, and Payload admin need a Supabase project.

## Prerequisites

| Tool | Version | Why |
| --- | --- | --- |
| Node.js | 24.x (`package.json` `engines`, `mise.toml`) | Runtime. Newer versions also start the dev server, but production runs on 24 |
| npm | ships with Node | The repository has a `package-lock.json`, so use npm |
| Git | any recent version | Cloning |
| A Supabase project | | Postgres database and workspace logins |
| Supabase CLI (optional) | via `npx supabase` | Applying SQL migrations from the terminal |
| Vercel CLI (optional) | `npm i -g vercel` | Pulling environment variables from the Vercel project |

If you use [mise](https://mise.jdx.dev), `mise install` picks up Node 24 from `mise.toml`.

## 1. Clone and install

```bash
git clone https://github.com/AgamaOrg/velaris.git
cd velaris
npm install
```

There is one `package.json`. Frontend, backend, and CMS install together.

## 2. Environment variables

```bash
cp .env.example .env.local
```

Team members with access to the Vercel project can run `vercel link` and then `vercel env pull .env.local` to get real development values instead.

What each variable does and when you need it:

| Variable | Needed for | Where to get it |
| --- | --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Workspace, `/api/leads`, `/api/analytics`, `/api/operations` | Supabase, Project Settings, API |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Same as above | Supabase, Project Settings, API keys (publishable key, `sb_publishable_...`) |
| `DATABASE_URL` | Payload admin and REST API, `npm run migrate` | Supabase, Connect, Transaction pooler string (port 6543). Replace `[YOUR-PASSWORD]` and `[YOUR-PROJECT-REF]` |
| `PAYLOAD_SECRET` | Payload sessions | Any long random string, for example `openssl rand -hex 32` |
| `NEXT_PUBLIC_SITE_URL` | Canonical and Open Graph URLs | `http://localhost:3000` locally |
| `BLOB_READ_WRITE_TOKEN` | Payload uploads to Vercel Blob. Optional; without it uploads are written to local disk | Vercel, Storage, Blob store |
| `RESEND_API_KEY`, `RESEND_FROM_ADDRESS` | Payload email. Optional | Resend dashboard |
| `CRON_SECRET` | Protecting `/api/cron/jobs`. Optional locally | Any random string |

`DATABASE_URL_UNPOOLED`, `NEXT_PUBLIC_SERVER_URL`, and `VERCEL_BLOB_PRIVATE_TOKEN` appear in `.env.example` but nothing reads them yet. More detail is in [secrets management](security/secrets-management.md).

## 3. Database

1. Apply the three SQL files in `supabase/migrations/` to your Supabase project, in filename order, either in the dashboard SQL Editor or with `npx supabase link --project-ref <ref>` followed by `npx supabase db push`. Run each file once; see [migrations](database/migrations.md).
2. Create a workspace login: in Supabase, Authentication, Users, choose "Add user" and set an email and password. Keep public sign-ups turned off.
3. Optional, for the Payload admin: create and apply Payload's first migration.

   ```bash
   npm run migrate:create
   npm run migrate
   ```

   Then open `/payload` and create the first admin user.

To check the SQL step worked, run this in the SQL Editor. It should return the five board columns:

```sql
select name, position from public.kanban_columns order by position;
```

## 4. Run

```bash
npm run dev
```

The dev server uses Turbopack and listens on port 3000. Expected output:

```text
▲ Next.js 16.4.2 (Turbopack)
- Local:         http://localhost:3000
✓ Ready in 1139ms
```

| URL | What you should see |
| --- | --- |
| http://localhost:3000 | English home page |
| http://localhost:3000/fil | Filipino home page |
| http://localhost:3000/api/health | `{"status":"ok","timestamp":"...","version":"dev"}` |
| http://localhost:3000/velaris/login | Workspace sign-in (needs Supabase variables) |
| http://localhost:3000/payload | Payload admin (needs `DATABASE_URL` and Payload tables) |

Press `Ctrl+C` in the terminal to stop the server. Nothing else runs in the background.

To run a production build locally:

```bash
npm run build
npm run start
```

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server with hot reload |
| `npm run build` | Production build |
| `npm run start` | Serve the production build on port 3000 |
| `npm run lint` | ESLint |
| `npm run typecheck` | TypeScript check with no output files |
| `npm run typegen` | Generate Next.js route types |
| `npm run payload:types` | Regenerate `src/payload-types.ts` from the collections |
| `npm run payload:importmap` | Regenerate Payload's admin import map |
| `npm run migrate:create` | Create a Payload migration from the current collections |
| `npm run migrate` | Apply pending Payload migrations |

There is no test command; the project has no test suite yet. Run `npm run lint` and `npm run typecheck` before opening a pull request.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `/velaris`, `/velaris/login`, or `/api/operations` returns 500 and the terminal shows `Your project's URL and Key are required to create a Supabase client!` | `NEXT_PUBLIC_SUPABASE_URL` or `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` is missing from `.env.local`. Add both and restart `npm run dev` |
| The contact form says "We could not send your request" | Same missing Supabase variables, or the `leads` table does not exist yet. Apply the SQL migrations |
| The Operations tab says "Run the operations board migration in Supabase to enable this workspace." | `20261031000002_operations_board.sql` has not been applied, or the `Velaris Operations` board row is missing |
| The dashboard page errors with `Analytics query failed` or `Lead query failed` | `analytics_events`, `leads`, or `content_pages` is missing. Apply all three SQL files |
| Login says "We couldn't sign you in" | Wrong email or password, or the user does not exist in Supabase Auth. Create it under Authentication, Users |
| Re-running a migration fails with `policy ... already exists` | The file was already applied. Each SQL file is meant to run once |
| `/payload` errors about missing relations or tables | Payload tables have not been created. Run `npm run migrate:create` and `npm run migrate` |
| `npm run migrate` hangs or fails on prepared statements | The transaction pooler (port 6543) can reject migration queries. Point `DATABASE_URL` at the direct connection (port 5432) for the migration, then switch it back |
| `Port 3000 is in use` | Stop the other process, or run `npx next dev -p 3001` |
| `npm install` warns about the Node engine | You are not on Node 24. Switch with `mise use node@24`, `nvm use 24`, or install Node 24 |
| Changes to `NEXT_PUBLIC_*` variables have no effect | They are read at build or server start. Restart the dev server |
