# Deployment and Operations

How Velaris is deployed, verified, and maintained. For setup, see [Getting Started](README.md#getting-started) and [CONTRIBUTING.md](CONTRIBUTING.md). Nothing here contains credentials or project identifiers.

## Environments

| Environment | Where | Trigger |
|---|---|---|
| Local | Developer machine | `npm run dev` |
| Preview | Vercel preview deployment | Push to any branch or open a PR |
| Production | Vercel production deployment | Merge to the project's production branch (conventionally `main`) |

There is no staging environment. Preview deployments use whatever environment variables are scoped to Preview in Vercel, so treat them as non-production even if they share services. Confirm the production branch in the Vercel project settings; it is not stored in this repository.

## Architecture

One Next.js 16 application serves the public site, the staff workspace, the Payload admin, and the API routes.

```mermaid
flowchart TB
    Browser["Browser"]

    subgraph Vercel["Vercel (sin1)"]
        Edge["Edge + proxy.ts<br/>headers, locale rewrite, route gating"]
        Site["Public site<br/>/ and /fil"]
        Staff["Staff workspace<br/>/velaris"]
        Admin["Payload admin<br/>/payload"]
        API["API routes<br/>/api/*"]
        Cron["Vercel Cron<br/>daily 00:00 UTC"]
        Jobs["/api/cron/jobs"]
    end

    subgraph Managed["Managed services"]
        DB[("Supabase Postgres<br/>app tables + RLS")]
        Auth["Supabase Auth"]
        Blob[("Vercel Blob<br/>media")]
        Resend["Resend<br/>email"]
    end

    Browser --> Edge
    Edge --> Site
    Edge --> Staff
    Edge --> Admin
    Edge --> API
    Cron --> Jobs
    Jobs -->|"runs Payload jobs"| DB

    Site --> DB
    Staff --> DB
    Staff --> Auth
    API --> DB
    Admin --> DB
    Admin --> Blob
    Admin --> Resend
```

- **Compute:** Vercel Functions in `sin1`, configured in `vercel.json`. No long-lived server.
- **Database:** one Supabase Postgres database. App tables live in `supabase/migrations/`; Payload uses the same database through `@payloadcms/db-postgres` with `push: false`.
- **Auth:** Supabase Auth for `/velaris`; Payload's own auth for `/payload`.
- **Storage and email:** Vercel Blob and Resend are optional and enabled by their environment variables.
- **Scheduling:** Vercel Cron calls `/api/cron/jobs` once a day. Payload jobs use `autoRun: []` because serverless functions do not stay alive.

## Prerequisites and Configuration

- A Vercel project linked to this repository.
- A Supabase project with the app migrations applied.
- Node.js 24 for local builds (see `engines` in `package.json`).

Set variables in Vercel under **Project Settings → Environment Variables**, scoped per environment. The full list is in [`.env.example`](.env.example) and the [README environment table](README.md#environment-variables).

| Variable | Needed for |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Enquiry form, analytics, staff auth. |
| `DATABASE_URL` | Payload and the Payload admin. Use the pooled connection at runtime. |
| `DATABASE_URL_UNPOOLED` | Migrations only; not read by the running app. |
| `PAYLOAD_SECRET` | Payload sessions and tokens. Required in production. |
| `NEXT_PUBLIC_SITE_URL` | Canonical and Open Graph URLs. |
| `BLOB_READ_WRITE_TOKEN` | Media uploads through Payload. |
| `RESEND_API_KEY`, `RESEND_FROM_ADDRESS` | Payload email and password reset. |
| `CRON_SECRET` | Bearer token for `/api/cron/jobs`. |

`NEXT_PUBLIC_*` values are embedded in the browser bundle. Never put a secret there. `VERCEL_BLOB_PRIVATE_TOKEN` appears in `.env.example` but is not read by the current code; it is reserved for private documents.

## Build and Deploy

Local verification:

```bash
npm run lint
npm run typecheck
npm run build
```

Deployment is Vercel's Git integration; there is no CI workflow in this repository. A push triggers a preview build, and a merge to the production branch triggers a production build. Vercel detects the Next.js framework and runs the build itself, so no extra build command is configured.

If a build needs the database, make sure `DATABASE_URL` is set in the Vercel environment, not only locally.

## Database Migrations

Apply migrations **before** deploying code that depends on them. There is no automatic migration step in the deploy.

### App tables (Supabase)

Apply the files in `supabase/migrations/` in filename order, using the Supabase SQL editor or the Supabase CLI after linking the project:

```bash
supabase link --project-ref <project-ref>
supabase db push
```

The SQL is idempotent (`create table if not exists`), but it is not re-run automatically. If you add a file, apply it to every environment that needs it.

### Payload tables

Payload has `push: false` and expects migrations in `migrations/` at the repository root. That directory does not exist yet, so Payload tables are not created by the current repository state. Generate and run migrations when the Payload schema changes:

```bash
npm run migrate:create
npm run migrate
```

Run migration commands with `DATABASE_URL` set to the direct (unpooled) connection. Pooled transaction mode can fail on migration statements. Back up before running a migration that alters or drops data.

## Release and Update Procedure

1. Merge the change into `dev`.
2. Confirm the preview build and run the post-deploy checks below against it.
3. Open a `dev` → `main` pull request and merge.
4. Vercel builds and promotes the production deployment.
5. Run the post-deploy checks against production.

To update a service, deploy new code; there is nothing to restart. To change configuration, update Vercel environment variables and redeploy, because build-time values are baked in.

## Post-Deploy Verification

| Check | Expected |
|---|---|
| `GET /api/health` | `{"status":"ok", ...}` with a `version` matching the deployed commit. |
| `/` and `/fil` | Public pages render in both locales. |
| `/contact` | Enquiry submits and shows the thank-you panel. |
| `/velaris/login` | Staff sign-in succeeds; `/velaris` loads after sign-in. |
| `/payload/login` | Payload admin loads. |
| `GET /api/cron/jobs` with the bearer token | `200 {"ok":true}`. |
| Response headers | HSTS, CSP, `X-Frame-Options`, and `X-Content-Type-Options` are present. |
| Vercel logs | No new errors or function failures. |

`/api/health` is a liveness check only. It does not query the database, Supabase, Blob, or Resend.

## Rollback

- **Application:** use Vercel's deployment history to promote a previous production deployment (Instant Rollback). This restores code and configuration as of that deployment, but not the database.
- **Database:** migrations are forward-only; there are no down migrations in this repository. Recovery means restoring a Supabase backup or point-in-time snapshot. That is destructive to data written after the restore point, and it has not been drilled.

A code rollback that predates a schema change can break if the old code does not tolerate the new schema. Prefer forward fixes for small issues.

## Service Operations

| Task | How |
|---|---|
| Start locally | `npm run dev` |
| Run a production build locally | `npm run build && npm run start` |
| Deploy or update | Push to the branch Vercel builds, or redeploy from the Vercel dashboard. |
| Stop production | Remove or pause the Vercel project. There is no per-instance stop; functions scale to zero. |
| Restart | Redeploy. There is no restart button for serverless functions. |
| Pause or restore the database | Supabase dashboard. Vercel does not manage it. |

## Logs and Monitoring

- **Build logs:** Vercel → Deployments → the deployment → Build Logs.
- **Runtime logs:** Vercel → the deployment → Functions / Logs. Filter by route, for example `/api/cron/jobs`.
- **Database and auth logs:** Supabase dashboard → Logs (Postgres, Auth, API).
- **Health:** `GET /api/health`, which reports the deployed commit.

No APM, error tracker, uptime monitor, log drain, or alerting is configured. Errors written with `console.error` go to Vercel function logs; the public error boundary logs only outside production. Add a monitor before relying on this for uptime.

## Scheduled Jobs

- `vercel.json` schedules `/api/cron/jobs` daily at `0 0 * * *` (UTC).
- The route validates `Authorization: Bearer $CRON_SECRET`, then runs `payload.jobs.run()`.
- **Known issue:** if `CRON_SECRET` is unset, the check is skipped and the route runs for anyone. Set it in every deployed environment.
- Keep Payload `jobs.autoRun` empty on Vercel. Do not move job processing into request paths.
- Vercel cron does not retry a failed invocation beyond its own behavior; check logs after the scheduled time if jobs depend on it.

## Backups and Recovery

No backup or restore procedure is configured in this repository. Supabase provides backups and point-in-time recovery depending on the project plan; confirm what the project has enabled before an incident. Recommended, not yet done:

1. Record the Supabase backup/PITR window in the project settings.
2. Run one restore drill into a scratch project and document the time it takes.
3. Export the app tables before a destructive migration.

Vercel Blob has no backup configured here either. Payload media exists only in Blob storage.

## Credentials

- Production secrets live only in Vercel environment variables. Local secrets live in `.env.local`, which is gitignored; `.env.example` holds placeholders only.
- Never commit real values, paste them into an issue, or include them in a screenshot or log.
- Rotate a value immediately if it is exposed. Rotating `PAYLOAD_SECRET` invalidates existing Payload sessions and tokens.
- The app uses the Supabase publishable key, not a service-role key. Do not add a service-role key to the browser bundle.
- Supabase Auth sign-ups should stay disabled in the project settings; staff accounts are provisioned by an admin.

## Security Reporting

Do not open a public issue for a vulnerability. Use GitHub's private **Report a vulnerability** flow under the repository's **Security** tab, as described in [CONTRIBUTING.md](CONTRIBUTING.md#security).

## Known Operational Limitations

- No staging environment, CI pipeline, or automated tests.
- No monitoring, alerting, or log drain.
- No backup or restore drill.
- `/api/health` does not check dependencies.
- `/api/cron/jobs` fails open when `CRON_SECRET` is unset.
- Payload uses a development fallback secret when `PAYLOAD_SECRET` is unset; set it in production.
- The Payload `migrations/` directory does not exist, so Payload tables require generated migrations.
- `/ops` is a placeholder and its gate is a coarse cookie check.
- Payload pages do not feed the public site.
- `/velaris` treats every authenticated Supabase user the same; there is no role enforcement there.

## Version, License, and Changelog

- Version: `0.1.0` in `package.json`.
- License: none. The repository is marked `"private": true` and has no `LICENSE` file. Add one before distributing or open-sourcing.
- Changelog: none. Release history is the Git log and the Vercel deployment list.

## References

- [README](README.md)
- [Contributing guide](CONTRIBUTING.md)
- [Project brief](.planning/PROJECT.md)
- [Roadmap](.planning/ROADMAP.md)
- [Requirements](.planning/REQUIREMENTS.md)
- [URL contract](.planning/URL_CONTRACT.md)
- [Vercel environment variables](https://vercel.com/docs/environment-variables)
- [Supabase database migrations](https://supabase.com/docs/guides/deployment/database-migrations)
