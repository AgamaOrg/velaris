# Secrets management

## Where values live

| Environment | Location |
| --- | --- |
| Local development | `.env.local` in the repository root. `.gitignore` ignores every `.env*` file except `.env.example` |
| Vercel (Preview and Production) | Project Settings, Environment Variables. Pull them locally with `vercel env pull .env.local` |
| Supabase | Project keys under Project Settings, API. Database password under Project Settings, Database |

Never commit a real value. `.env.example` holds placeholders only.

## Variables

| Variable | Secret | Read by | Notes |
| --- | --- | --- | --- |
| `DATABASE_URL` | yes | Payload, `instrumentation.ts` | Pooled Supabase connection string (port 6543). Contains the database password |
| `DATABASE_URL_UNPOOLED` | yes | nothing yet | Direct connection (port 5432), meant for migrations |
| `PAYLOAD_SECRET` | yes | Payload | Signs Payload tokens. Use a long random string, for example `openssl rand -hex 32` |
| `NEXT_PUBLIC_SUPABASE_URL` | no | Supabase clients | Exposed to the browser by design |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | no | Supabase clients | Safe to expose because RLS limits what it can do |
| `NEXT_PUBLIC_SITE_URL` | no | Site layout `metadataBase` | Canonical origin for metadata and Open Graph URLs. Defaults to `http://localhost:3000` |
| `NEXT_PUBLIC_SERVER_URL` | no | nothing yet | Listed in `.env.example` |
| `BLOB_READ_WRITE_TOKEN` | yes | Payload Blob storage | When unset, Payload stores uploads on the local disk |
| `VERCEL_BLOB_PRIVATE_TOKEN` | yes | nothing yet | Reserved for private documents |
| `RESEND_API_KEY` | yes | Payload email | When unset, Payload has no email adapter |
| `RESEND_FROM_ADDRESS` | no | Payload email | Sender address |
| `CRON_SECRET` | yes | `/api/cron/jobs` | Vercel Cron sends it as a bearer token |

Variables prefixed `NEXT_PUBLIC_` are copied into the browser bundle at build time. Never put a secret in a `NEXT_PUBLIC_` variable, and rebuild after changing one.

The Supabase service role key is not used anywhere in the app. Do not add it to the Vercel project unless a server-only feature needs it.

## Rotating a secret

1. Generate the new value (new database password in Supabase, new key in Resend or Vercel Blob, or a new random string for `PAYLOAD_SECRET` and `CRON_SECRET`).
2. Update it in Vercel for each environment that uses it.
3. Redeploy. Vercel only applies new variable values to new deployments.
4. Revoke the old value at the provider.

Rotating `PAYLOAD_SECRET` signs out every Payload user. Rotating the Supabase database password breaks `DATABASE_URL` until step 3 finishes.
