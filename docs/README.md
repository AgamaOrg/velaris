# Velaris documentation

Technical documentation for The Velaris Residences website and team workspace. Everything here describes code that exists in this repository today. Planned work is labelled as planned.

## Guides

| Guide | What it covers |
| --- | --- |
| [Getting started](getting-started.md) | Prerequisites, install, environment variables, database setup, running locally, troubleshooting |
| [Using the application](usage.md) | Public site, enquiry form, team dashboard, operations board, Payload admin |
| [Deployment and maintenance](deployment.md) | Vercel deployment, migrations, releases, rollback, logs, cron, known limitations |

## Reference

| Domain | Entry point | Detail pages |
| --- | --- | --- |
| Frontend | [frontend/README.md](frontend/README.md) | [Routing](frontend/routing.md), [Components and state](frontend/components.md) |
| Backend | [backend/README.md](backend/README.md) | [Architecture](backend/architecture.md), [API reference](backend/api-reference.md) |
| Database | [database/README.md](database/README.md) | [Schema and data dictionary](database/schema.md), [Migrations](database/migrations.md) |
| Security | [security/README.md](security/README.md) | [Authentication and access control](security/authentication.md), [Secrets](security/secrets-management.md) |

## System at a glance

```mermaid
flowchart LR
  Browser -->|HTTPS| Proxy["src/proxy.ts<br/>headers, locale rewrite, auth redirects"]
  Proxy --> Site["Public site<br/>(site)/[locale]"]
  Proxy --> Admin["Team workspace<br/>/velaris"]
  Proxy --> PayloadAdmin["Payload admin<br/>/payload"]
  Proxy --> API["Route handlers<br/>/api/*"]
  Site -->|static content| Content["src/lib/content.ts"]
  Site -->|fetch| API
  Admin -->|server reads| Supabase[("Supabase Postgres + Auth")]
  API --> Supabase
  PayloadAdmin --> Payload["Payload CMS"]
  Payload --> Supabase
  Payload --> Blob[("Vercel Blob")]
  Payload --> Resend["Resend email"]
  Cron["Vercel Cron, daily"] --> API
```

The whole application is one Next.js 16 project deployed to Vercel in the `sin1` (Singapore) region. Supabase provides the Postgres database and the login system for the team workspace. Payload CMS runs inside the same Next.js app and stores its data in the same Postgres database.
