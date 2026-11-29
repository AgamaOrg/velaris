# The Velaris Residences

Website and team workspace for The Velaris Residences, a three-tower residential development by RHK Land in Bridgetowne, Quezon City. The public site is bilingual (English at `/`, Filipino at `/fil`). Signed-in team members get a dashboard with first-party analytics, enquiry counts, and an operations board, and editors get a Payload CMS admin.

## Architecture

```mermaid
flowchart LR
  Browser -->|HTTPS| Proxy["src/proxy.ts"]
  Proxy --> Site["Public site"]
  Proxy --> Workspace["/velaris workspace"]
  Proxy --> CMS["/payload admin"]
  Proxy --> API["/api/* route handlers"]
  Site --> API
  Workspace --> Supabase[("Supabase Postgres + Auth")]
  API --> Supabase
  CMS --> Supabase
  CMS --> Blob[("Vercel Blob")]
  Cron["Vercel Cron"] --> API
```

| Component | Technology | Responsibility |
| --- | --- | --- |
| Frontend | Next.js 16 App Router, React 19, Tailwind CSS 4 | Public pages (content from `src/lib/content.ts`), workspace UI |
| Proxy | `src/proxy.ts` | Security headers, English/Filipino URL rewrite, login redirects |
| API | Next.js route handlers in `src/app/api/` | Enquiries, analytics events, operations board, health, cron |
| CMS | Payload CMS 3 at `/payload` | Pages, media, and CMS users |
| Database and auth | Supabase Postgres with row level security, Supabase Auth | All stored data and workspace logins |
| Hosting | Vercel, region `sin1` | Builds, functions, CDN, daily cron |

A visitor's enquiry goes from the contact form to `POST /api/leads`, which validates it and inserts a row into `leads`. Row level security lets anyone insert but only signed-in team members read. The dashboard reads those rows, together with page view and click events from `analytics_events`, on the server when a team member opens `/velaris`.

| Directory | Contents |
| --- | --- |
| `src/app/(site)/[locale]/` | Public pages |
| `src/app/(admin)/` | `/velaris` workspace and sign-out route |
| `src/app/(ops)/` | `/ops` placeholder pages |
| `src/app/(payload)/` | Payload admin and REST API (generated) |
| `src/app/api/` | Custom API route handlers |
| `src/components/site/` | Public site components |
| `src/collections/content/` | Payload collections |
| `src/lib/` | Content, i18n, analytics, Supabase clients |
| `supabase/migrations/` | SQL schema for the app tables |
| `public/` | Floor plans and images |

## Quick start

Requires Node.js 24 and npm.

```bash
git clone https://github.com/AgamaOrg/velaris.git
cd velaris
npm install
cp .env.example .env.local   # then fill in the Supabase values
npm run dev
```

Open http://localhost:3000. The public site works without any environment variables. The workspace, contact form, and analytics need `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, and the SQL files in `supabase/migrations/` applied to your Supabase project. Check the server with http://localhost:3000/api/health. Stop it with `Ctrl+C`.

Full instructions, every environment variable, and troubleshooting: [docs/getting-started.md](docs/getting-started.md).

| Command | Purpose |
| --- | --- |
| `npm run dev` | Development server on port 3000 |
| `npm run build`, `npm run start` | Production build and server |
| `npm run lint` | ESLint |
| `npm run typecheck` | TypeScript check |
| `npm run migrate:create`, `npm run migrate` | Create and apply Payload migrations |
| `npm run payload:types` | Regenerate Payload types |

## Deployment

Vercel deploys the app through its Git integration: every branch push gets a preview deployment, and merges to `main` go to production in the `sin1` region. Supabase hosts the database in `ap-southeast-1`. Database migrations are applied by hand before the code that needs them is merged. Rollback is Vercel's Instant Rollback. A Vercel Cron job calls `/api/cron/jobs` daily at 00:00 UTC.

Details, including post-deployment checks, logs, backups, and known limitations: [docs/deployment.md](docs/deployment.md).

## Documentation

| Topic | Link |
| --- | --- |
| Documentation index | [docs/README.md](docs/README.md) |
| Getting started | [docs/getting-started.md](docs/getting-started.md) |
| Using the application | [docs/usage.md](docs/usage.md) |
| Deployment and maintenance | [docs/deployment.md](docs/deployment.md) |
| Frontend | [docs/frontend/README.md](docs/frontend/README.md) |
| Backend and API reference | [docs/backend/README.md](docs/backend/README.md), [docs/backend/api-reference.md](docs/backend/api-reference.md) |
| Database | [docs/database/README.md](docs/database/README.md) |
| Security | [docs/security/README.md](docs/security/README.md) |

## Security

Report vulnerabilities privately to the maintainers, not in a public issue. See [docs/security/README.md](docs/security/README.md#reporting-a-vulnerability).

## License

No license file has been added. All rights are reserved by the project owners.
