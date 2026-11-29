# Deployment and maintenance

## Environments

| Environment | Where | Triggered by |
| --- | --- | --- |
| Local | `npm run dev` on a developer machine | Manual |
| Preview | Vercel preview deployment with its own URL | Every push to a branch other than the production branch, through the Vercel Git integration |
| Production | Vercel production deployment | Push or merge to `main` |

There is no separate staging environment. Preview deployments use the Preview set of environment variables in Vercel; whether they point at the production Supabase project or a separate one depends on what the team has set there.

The repository has no GitHub Actions workflows. Builds and deployments run entirely on Vercel.

## Production architecture

```mermaid
flowchart TB
  User[Visitor or team member] -->|HTTPS| Edge[Vercel CDN]
  Edge --> Fn["Next.js on Vercel Functions<br/>region sin1, Node 24"]
  Edge -->|cached static assets| Static[Prerendered pages and /public]
  Fn -->|PostgREST + Auth, publishable key| Supa[("Supabase<br/>ap-southeast-1")]
  Fn -->|pg pool, DATABASE_URL| Supa
  Fn -->|uploads| Blob[(Vercel Blob)]
  Fn -->|email| Resend[Resend]
  Cron["Vercel Cron<br/>0 0 * * * UTC"] -->|GET /api/cron/jobs, Bearer CRON_SECRET| Fn
```

| Part | Deployed as |
| --- | --- |
| Public site | Prerendered and dynamic Next.js pages, served by Vercel |
| Workspace, API routes, Payload admin | Vercel Functions in `sin1` (Singapore), set in `vercel.json` |
| Database and auth | Supabase project in `ap-southeast-1`, managed by Supabase |
| Media storage | Vercel Blob, when `BLOB_READ_WRITE_TOKEN` is set |
| Scheduled job | Vercel Cron entry in `vercel.json` |

## Prerequisites

- Access to the Vercel project linked to `AgamaOrg/velaris`, with the Git integration enabled.
- The Supabase project with all SQL migrations applied.
- Production environment variables set in Vercel (Settings, Environment Variables). Required: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `DATABASE_URL`, `PAYLOAD_SECRET`, `CRON_SECRET`, `NEXT_PUBLIC_SITE_URL`. Optional: `BLOB_READ_WRITE_TOKEN`, `RESEND_API_KEY`, `RESEND_FROM_ADDRESS`.
- Node.js version set to 24.x. `package.json` declares `"engines": { "node": "24.x" }`, and Vercel follows it.

See [secrets management](security/secrets-management.md) for how to handle these values.

## Build and deploy

Normal flow:

1. Open a pull request. Vercel builds a preview deployment and posts its URL on the PR.
2. Check the preview.
3. Merge to `main`. Vercel runs `npm install` and `npm run build`, then promotes the build to production.

Manual deploy with the Vercel CLI, if needed:

```bash
vercel            # preview deployment from the current directory
vercel --prod     # production deployment
```

Before merging, run locally:

```bash
npm run lint
npm run typecheck
npm run build
```

## Production database migrations

Migrations do not run during the build. Apply them yourself before merging code that depends on them:

1. Supabase SQL: add the new file under `supabase/migrations/`, then apply it to production with `npx supabase db push` (linked to the production project) or the dashboard SQL Editor.
2. Payload: with `DATABASE_URL` pointing at production (a direct connection on port 5432 is the safest for DDL), run `npm run migrate`.
3. Deploy the code.

Write migrations so the currently deployed code still works after they run (add columns and tables first, remove old ones in a later release). Then a failed deploy or a rollback does not leave the code and schema out of step. Take a backup before any destructive change (see below).

## Release and update procedure

1. Merge the change to `main`.
2. Wait for the Vercel production deployment to show "Ready".
3. Run the post-deployment checks below.
4. Dependency updates go through the same flow: update `package.json` and `package-lock.json` on a branch, check the preview, merge.

The project does not tag releases or keep a changelog yet. `package.json` is at version `0.1.0`. Use the merged pull requests and `git log` on `main` as the change history.

## Post-deployment checks

```bash
curl https://<production-domain>/api/health
```

The `version` field must match the first seven characters of the commit you just deployed. Then check by hand:

- `/` and `/fil` load.
- An old URL such as `/about-us` redirects to `/about`.
- `/velaris` redirects to `/velaris/login`, and signing in shows the dashboard.
- A test enquiry on `/contact` succeeds and appears in the `leads` table. Delete the test row afterwards.

The health endpoint does not touch the database, so a working dashboard is the real check that Supabase is reachable.

## Rollback

In the Vercel dashboard, open Deployments, find the last good production deployment, and choose "Instant Rollback" (or "Promote to Production"). With the CLI:

```bash
vercel rollback                 # back to the previous production deployment
vercel rollback <deployment-url>
```

Rollback swaps the code only. Database migrations stay applied, which is why migrations must stay compatible with the previous code. To undo a migration, write and apply a new migration that reverses it.

## Operating the services

There are no long-running servers to start or stop. Vercel starts function instances on demand.

| Task | How |
| --- | --- |
| Restart | Redeploy the current production deployment from the Vercel dashboard (Deployments, menu, Redeploy) |
| Stop serving traffic | Pause the project in Vercel settings, or roll back to a known good deployment |
| Update configuration | Change the environment variable in Vercel, then redeploy |
| Pause the database | Handled in Supabase. Paused projects make the workspace and forms fail |

## Logs and monitoring

| What | Where |
| --- | --- |
| Function logs (route handlers, server errors, `console.error` from `/api/cron/jobs`) | Vercel dashboard, project, Logs. CLI: `vercel logs <deployment-url>` |
| Build logs | Vercel dashboard, the deployment, Build Logs |
| Cron runs | Vercel dashboard, Settings, Cron Jobs |
| Database, auth, and API logs | Supabase dashboard, Logs |
| Liveness | `GET /api/health` |

No external monitoring, uptime checker, or error tracker (such as Sentry) is set up. Vercel Observability in the dashboard is the main tool today.

## Scheduled jobs

`vercel.json` defines one cron entry: `GET /api/cron/jobs` at `0 0 * * *` (midnight UTC, 08:00 in Manila). The handler checks the `CRON_SECRET` bearer token and runs `payload.jobs.run()`. No Payload tasks are defined yet, so each run currently completes with nothing to process.

To run it by hand:

```bash
curl -H "Authorization: Bearer $CRON_SECRET" https://<production-domain>/api/cron/jobs
```

A `500` with `{"error":"Job runner failed"}` means Payload could not start or a job threw; the function log has the details.

## Backup and recovery

The repository has no backup scripts. Backups are whatever the Supabase plan provides:

- Supabase takes daily backups on paid plans, and Point-in-Time Recovery is an add-on. Restore from Supabase, Database, Backups.
- For a manual backup before a risky migration:

  ```bash
  pg_dump "<direct-connection-string>" --format=custom --file=velaris-$(date +%Y%m%d).dump
  ```

  Restore with `pg_restore --clean --dbname "<connection-string>" velaris-YYYYMMDD.dump`.

- Vercel Blob files are not backed up by Vercel. Keep originals of uploaded media elsewhere.
- Code is in Git, and every Vercel deployment stays available for rollback.

Store dump files somewhere access-controlled. They contain leads (personal data) and Payload password hashes.

## Production credentials

- Only people who deploy or operate the app should have Vercel and Supabase admin access.
- Set secrets in Vercel; never paste them into issues, pull requests, chat, or committed files.
- Rotate a secret when someone with access leaves or a value may have leaked. The steps are in [secrets management](security/secrets-management.md#rotating-a-secret).

## Reporting a security vulnerability

See [security](security/README.md#reporting-a-vulnerability). Report privately; do not open a public issue.

## Known limitations

- The public site reads all content from `src/lib/content.ts`. Payload pages and the `content_pages` table are not wired to any public page yet, so content changes need a code change and a deployment.
- Payload migrations have not been generated (`/migrations` does not exist), so the `/payload` admin will not work on a fresh database until someone runs `npm run migrate:create` and commits the result.
- `/ops` and `/ops/login` are placeholder pages.
- Workspace access has no roles. Any Supabase Auth user can see leads and analytics and edit the board.
- Leads have no notification email and no status editing in the app.
- The dashboard summary reads at most 10,000 events per range, so totals undercount once a range has more events than that.
- No automated tests and no CI checks before Vercel builds.
- `DATABASE_URL_UNPOOLED`, `NEXT_PUBLIC_SERVER_URL`, and `VERCEL_BLOB_PRIVATE_TOKEN` are defined but unused.
- No license file. The project is private to its owners unless one is added.

## References

| Item | Value |
| --- | --- |
| Version | `0.1.0` (`package.json`) |
| Changelog | None yet; see merged pull requests |
| License | None in the repository |
| Framework docs | Next.js docs bundled at `node_modules/next/dist/docs/` |
| Hosting config | `vercel.json` |
