# The Velaris Residences

A digital platform for **The Velaris Residences**, the three-tower residential development in Bridgetowne, Quezon City, by RHK Land Corporation (a joint venture of Hongkong Land and Robinsons Land).

The repository contains one Next.js application with three surfaces: a public, bilingual marketing site that turns brand interest into qualified enquiries, a private staff workspace for analytics and launch operations, and an embedded Payload CMS for content and media.

> **Status:** the public site and the first version of the staff workspace are implemented. The full sales platform described in the roadmap (tours, pipeline, inventory, reservations, KYC, KPIs) is not built yet. See [Project Status](#project-status).

## Table of Contents

- [Overview](#overview)
- [Use Cases](#use-cases)
- [Features](#features)
  - [Public Website](#public-website)
  - [Staff Workspace](#staff-workspace)
  - [Content Management](#content-management)
  - [API Routes](#api-routes)
- [Project Status](#project-status)
- [User Roles and Permissions](#user-roles-and-permissions)
- [User Flows and Workflows](#user-flows-and-workflows)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [External Services](#external-services)
- [Contributing](#contributing)
- [Deployment and Operations](#deployment-and-operations)
- [Documentation](#documentation)
- [Known Limitations](#known-limitations)

## Overview

**Purpose.** Replace the legacy WordPress site with a fast, editorial public experience and give the RHK Land team an operational workspace behind it.

**Objectives.**

- Present the brand and the residences with a restrained, luxury editorial experience.
- Capture qualified enquiries with contact details, residence interest, and locale.
- Measure first-party attention with page-view and click analytics.
- Give staff a private dashboard and a shared board for coordinating launch work.
- Keep pricing, inventory, and client data out of the public layer.

**Intended users.**

- Prospective buyers: Philippine high-net-worth buyers, OFWs, and offshore investors.
- RHK Land sales, marketing, and content teams.
- The small engineering team maintaining and extending the platform.

## Use Cases

- A prospect explores the eight editorial pages, compares the twelve residence types, opens floor plans, and sends a private viewing enquiry.
- A Filipino-speaking prospect switches to `/fil` and browses the same content in Filipino.
- A prospect finds a specific residence by its legacy URL; the redirect map sends them to the current page in one hop.
- A staff member signs in to `/velaris` to review traffic, session retention, residence interest, and captured leads.
- The team tracks launch work on a shared kanban board with priorities and drag-and-drop stages.
- A content editor uses Payload at `/payload` to manage pages and media.

## Features

### Public Website

The public site is implemented in `src/app/(site)/[locale]/` and renders at `/` (English) and `/fil` (Filipino).

- **Eight editorial pages:** Home, About, Residences, Amenities, Location, Developer, News & Events, and Contact.
- **Twelve residence detail pages** under `/residences/[slug]`, each with tower, bedrooms, interior/balcony/total area, ceiling height, outlook, floor plan, and panorama.
- **Interactive floor plans:** zoom and pan in a modal viewer, with the plan rendered as local SVG art.
- **Galleries** on the About, Amenities, and Developer pages, plus an image-based drag-to-look **panorama viewer** with a poster and a non-3D fallback on residence pages.
- **Time-of-day lighting:** the hero follows Manila time (`dawn`, `day`, `golden`, `night`). Add `?light=day` to any public URL to preview a phase.
- **Bilingual routing:** English at the root, Filipino under `/fil`, with canonical and `hreflang` metadata per page.
- **Enquiry form:** name, email, phone, residence interest, message, and a required consent checkbox. Submissions are stored in Supabase; consent is not yet persisted as a ledger entry.
- **First-party analytics:** page views and clicks are posted to `/api/analytics`.
- **Location map:** Leaflet with OpenStreetMap tiles, plus a Google Maps directions link.
- **News index and article pages**, served from the local content model.
- **SEO and migration plumbing:** per-page titles, descriptions, canonicals, and `hreflang`, a site-level Open Graph image, the legacy redirect map, and security headers (HSTS, CSP, `X-Frame-Options`, `nosniff`, referrer and permissions policies).
- **Responsive layout** with reduced-motion support and branded 404/error states.

### Staff Workspace

The staff workspace lives at `/velaris` (implemented in `src/app/(admin)/`).

- **Authentication:** Supabase email/password sign-in at `/velaris/login`; sign-out at `/auth/signout`.
- **Analytics dashboard:** page views, clicks, sessions, retention, leads, and content counts, with 12-hour, 24-hour, 7-day, and 30-day ranges.
- **Traffic and engagement charts:** daily activity, residence interest, conversion path, and recent activity.
- **Operations board:** a five-column kanban board (Ideas, Planned, In progress, Review, Published). Staff can add cards with a priority, drag them between columns, and delete them.
- **Tabbed workspace:** Overview, Traffic, Audience, Conversion, and Operations.

The older `/ops` route is still a placeholder for the future sales console.

### Content Management

Payload 3 is embedded at `/payload` and configured with three collections:

- **Users:** email/password auth, roles, team, and active flag.
- **Media:** uploads, with Vercel Blob storage when a Blob token is configured.
- **Pages:** localized title and rich text, slug, legacy URL, draft/autosave versions, and SEO fields.

The public site currently reads its content from local data in `src/lib/content.ts`, page-level copy, and UI strings in `src/lib/i18n.ts`. Connecting the Pages collection to the public routes is planned work; Payload is not yet the source of truth for page content.

### API Routes

| Route | Methods | Purpose |
|---|---|---|
| `/api/analytics` | `POST` | Record a `page_view` or `click` event. |
| `/api/leads` | `POST` | Store a public enquiry with validation. |
| `/api/operations` | `GET`, `POST`, `PATCH`, `DELETE` | Read and mutate the kanban board. Requires a signed-in user. |
| `/api/health` | `GET` | Health check with the deployment commit. |
| `/api/cron/jobs` | `GET` | Vercel Cron entry point for Payload jobs; checks `CRON_SECRET` when set. |
| `/api/[...slug]`, `/graphql` | Payload | Payload REST and GraphQL APIs. |

## Project Status

| Area | Status | Notes |
|---|---|---|
| Public editorial pages | Implemented | Eight pages, responsive, EN/FIL. |
| Residence detail pages | Implemented | Twelve types with floor plans and panoramas. |
| Enquiry capture | Implemented | Stored in Supabase `leads`; no email notification yet. |
| Analytics dashboard | Implemented | Page views, clicks, sessions, retention, leads. |
| Staff authentication | Implemented | Supabase auth for `/velaris`; Payload auth for `/payload`. |
| Operations board | Implemented | Create, drag, and delete kanban cards. |
| Content management | Partial | Payload collections exist; public pages are still hardcoded. |
| Role-based access | Partial | Payload roles and access rules exist; `/velaris` does not enforce them. |
| Lead inbox and pipeline | Planned | No lead list, assignment, stages, or SLA timers yet. |
| Tour booking | Planned | The public form captures an enquiry only. |
| Inventory and reservations | Planned | No units, pricing, holds, or reservations. |
| Consent ledger, KYC, audit | Planned | Required before storing prospect PII beyond enquiries. |
| KPIs and source ROI | Planned | Dashboard currently shows traffic and enquiry counts. |
| `/ops` console | Planned | Placeholder page; Phase 4 of the roadmap. |

The full phase-by-phase plan is in [ROADMAP.md](.planning/ROADMAP.md).

## User Roles and Permissions

**Public visitor.** No account. Can browse all public pages in English or Filipino and submit an enquiry.

**Staff member.** Signs in with a Supabase account to reach `/velaris`. Supabase row-level security currently treats every authenticated user the same: all can read leads and analytics and manage the operations board. Fine-grained role scoping in the staff workspace is not implemented yet.

**Payload user.** Signs in at `/payload` with a Payload account. Roles are defined in the Users collection:

| Role | Intended scope |
|---|---|
| Admin | Full user and collection management. |
| Content Editor | Page and media editing. |
| Marketing | Marketing content and reporting. |
| Sales Manager | Sales team and demand oversight. |
| Sales Agent | Day-to-day lead work. |
| Compliance | KYC and audit responsibilities. |

Payload access rules currently limit user creation and deletion to admins, allow users to read and update their own record, and allow public reads of published pages only. These roles do not yet map to the Supabase-authenticated staff workspace.

## User Flows and Workflows

### Roles and Entry Points

| Role | Entry point | Access |
|---|---|---|
| Public visitor | `/` or `/fil` | All public pages and the enquiry form; no account. |
| Staff member | `/velaris/login` | Analytics dashboard and operations board after Supabase sign-in. |
| Payload user | `/payload/login` | Payload CMS after Payload sign-in; scope depends on the role on the user record. |
| Sales console user | `/ops` | Not implemented. The route is a placeholder behind a coarse cookie redirect. |

### Authentication

**Public site.** There is no sign-up, login, logout, or password recovery. Visitors browse anonymously.

**Staff workspace (`/velaris`).**

1. A `GET` or `HEAD` request to `/velaris` without a Supabase session is redirected to `/velaris/login` by `proxy.ts`. The page also checks `getUser()` on the server.
2. The login form posts email and password to a server action that calls `supabase.auth.signInWithPassword`.
3. On success the browser is redirected to `/velaris`. On failure it returns to `/velaris/login?error=invalid_credentials` and shows a generic message: “We couldn’t sign you in. Check your details and try again.”
4. **Sign out** posts to `/auth/signout`, clears the Supabase session, and redirects to `/velaris/login`.

There is no staff registration or password-recovery screen. Accounts are created and recovered in Supabase.

**Payload CMS (`/payload`).** Payload provides its own login, logout, first-user creation, and forgot/reset-password screens. On an empty database, `/payload/create-first-user` creates the first admin; after that, admins create users in the Users collection. Login locks for ten minutes after five failed attempts. Reset email requires `RESEND_API_KEY`.

**Access failures.**

| Request | Result |
|---|---|
| Anonymous `GET /velaris` | Redirect to `/velaris/login`. |
| Anonymous `GET /payload` | Payload login screen. |
| Anonymous `/ops` | Redirect to `/ops/login`, which is a placeholder. The gate only checks for a `payload-token` cookie. |
| `/api/operations` without a Supabase session | `401 {"error":"Authentication required"}`. |
| `/api/cron/jobs` with a wrong bearer token | `401` when `CRON_SECRET` is set. |

### High-Level Application Flow

```mermaid
flowchart TD
    Visitor["Public visitor"] --> Site["Public site: / and /fil"]
    Site --> Pages["Editorial pages"]
    Site --> Residences["Residence pages"]
    Site --> Contact["Contact page"]
    Contact --> Form["Enquiry form"]
    Form -->|"POST /api/leads"| Leads[("Supabase: leads")]
    Site -->|"page_view and click events"| Analytics["/api/analytics"]
    Analytics --> Events[("Supabase: analytics_events")]

    Staff["Staff member"] --> Login["/velaris/login"]
    Login -->|"Supabase sign-in"| Dashboard["/velaris dashboard"]
    Dashboard --> Board["Operations board"]
    Board -->|"/api/operations"| Kanban[("Supabase: kanban cards")]

    Editor["Content editor or admin"] --> Payload["/payload"]
    Payload --> Content[("Payload: pages, media, users")]

    Ops["/ops"] -.->|"placeholder"| Planned["Sales console: not implemented"]
```

### Visitor Flows

**Browse the site.**

1. Enter at `/` or `/fil`. The home page runs the landing loader, then reveals the hero.
2. Use the header (About, Residences, Amenities, Location, News & Events) or the mobile menu. “Book a Viewing” and the sticky CTA open Contact.
3. On Residences, open one of the twelve unit pages for floor plans, the panorama, and specifications.
4. Switch locale with EN/FIL; the current path is preserved under `/fil`.
5. The footer adds Developer and the show-gallery contact details.

**Submit an enquiry.**

1. Open `/contact` from the header CTA, sticky CTA, footer, or a page CTA.
2. Complete name, email, optional phone, optional residence interest, optional message, and the required consent checkbox.
3. Submit. The client blocks a missing name, email, or consent. The API also rejects names over 160 characters, emails over 254 characters, and emails without `@`.
4. On `201`, the form is replaced by a thank-you panel. “Send another enquiry” resets the form.
5. On a non-OK response, an inline error asks the visitor to try again. Analytics failures are silent.

```mermaid
sequenceDiagram
    actor Visitor
    participant Form as Contact form
    participant API as POST /api/leads
    participant DB as Supabase leads

    Visitor->>Form: Name, email, consent, optional fields
    Form->>Form: Require name, email, consent
    alt Missing required field
        Form-->>Visitor: Inline validation message
    else Valid input
        Form->>API: JSON payload
        API->>API: Validate lengths and email contains "@"
        alt Invalid payload
            API-->>Form: 400 error
            Form-->>Visitor: Inline error message
        else Valid payload
            API->>DB: Insert lead
            DB-->>API: Success
            API-->>Form: 201 success
            Form-->>Visitor: Thank-you panel
        end
    end
```

### Staff Workspace Flows

**Sign in.**

```mermaid
sequenceDiagram
    actor Staff
    participant Login as /velaris/login
    participant Auth as Supabase Auth
    participant Dash as /velaris

    Staff->>Login: Email and password
    Login->>Auth: signInWithPassword
    alt Valid credentials
        Auth-->>Login: Session
        Login-->>Staff: Redirect to /velaris
        Staff->>Dash: GET /velaris
        Dash->>Auth: getUser()
        Dash-->>Staff: Dashboard
    else Invalid credentials
        Auth-->>Login: Error
        Login-->>Staff: /velaris/login?error=invalid_credentials
    end
```

**Use the dashboard.**

- Tabs are client-side and hash-based: `#traffic`, `#audience`, `#conversion`, `#operations`; the default is Overview.
- The range selector submits `?range=12h`, `24h`, `7d`, or `30d`.
- Data is read from Supabase on each request: `analytics_events`, `leads`, and `content_pages`.
- Empty states show “Analytics are connected…”, “Residence interest will appear…”, and “Activity will appear…”.

**Manage the operations board.**

1. Open the Operations tab. The board fetches `GET /api/operations`.
2. **Create:** enter a title, choose Low/Normal/High, and submit. The card is added to the first column. Titles are capped at 160 characters server-side.
3. **View:** cards render by column and position with a priority dot.
4. **Update:** drag a card onto another column. The move is optimistic, then saved with `PATCH`. If saving fails, the UI shows “The card moved visually, but could not be saved.”
5. **Delete:** open the remove dialog, confirm, and the card is deleted with `DELETE`.
6. If the board query fails, the workspace asks you to run the operations board migration.

### Content Management Flow

1. Sign in at `/payload`.
2. Open Pages to create or edit a page. Titles and rich text are localized; drafts autosave; publish when ready.
3. Upload media in the Media collection. Vercel Blob stores it when `BLOB_READ_WRITE_TOKEN` is set.
4. Admins manage users, roles, teams, and the active flag in Users.
5. **Public pages read `src/lib/content.ts` and page files, not Payload.** Saving a page in Payload does not change the website yet.

### Navigation

| Location | Links and behaviour |
|---|---|
| Header | About, Residences, Amenities, Location, News & Events, light control, EN/FIL, Book a Viewing. |
| Mobile menu | The same navigation in a full-screen dialog; Escape or the close button dismisses it. |
| Footer | About, Residences, Amenities, Location, Developer, News; contact CTA; email, phone, address, hours; back to top. |
| Sticky CTA | “Book a Private Viewing” after 720px of scroll; hidden on `/contact`. |
| Dashboard | Overview, Traffic, Audience, Conversion, Operations tabs plus the date-range selector. |
| Payload | Users, Media, and Pages collections in the admin sidebar after sign-in. |

### Data Operations

| Record | Create | Read | Update | Delete |
|---|---|---|---|---|
| Enquiry (`leads`) | Public form | Aggregate count on dashboard | — | — |
| Analytics event | Public tracker | Dashboard aggregates | — | — |
| Kanban card | Operations board | Operations board | Drag to another column | Remove dialog |
| Payload page | `/payload` | `/payload` | Edit and publish/draft | Payload admin |
| Payload media | `/payload` | `/payload` | Edit metadata | Payload admin |
| Payload user | Admin only | Own record or admin | Own record or admin | Admin only |
| Units, reservations, clients, tours | — | — | — | Not implemented |

### Validation and States

**Validation rules.**

- Enquiry: name up to 160 characters and email up to 254 characters with `@` are required; phone, interest, and message are truncated to 40, 160, and 2000 characters.
- Analytics: event name must be `page_view` or `click`; session ID 16–128 characters; path 1–512 characters.
- Kanban: title 1–160 characters; priority must be `low`, `normal`, or `high`; a move requires a card, column, and position.
- Staff login: Supabase rejects invalid credentials; the UI does not reveal which field was wrong.

| Area | Loading | Empty | Success | Failure |
|---|---|---|---|---|
| Public pages | Home landing loader | Branded 404 | Page renders | Branded error boundary with Try Again and Return Home |
| Enquiry form | No submit spinner | Form starts blank | Thank-you panel | Inline validation or request error |
| Analytics | — | Dashboard empty banners | Counts and charts | Events fail silently |
| Staff workspace | “Preparing your workspace” loading screen | Empty board columns and activity lists | Dashboard data and saved board changes | Login error; board error banner; no dedicated error boundary |
| Payload | Payload’s own loading states | Empty collections | Saved documents | Payload’s own field and auth errors |

## Technology Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16.4 App Router (Turbopack) |
| UI | React 19, Tailwind CSS 4 |
| Language | TypeScript 6 |
| CMS | Payload 3.91 with the Lexical rich-text editor |
| Database | Supabase Postgres; Payload Postgres adapter |
| Auth | Supabase Auth (`/velaris`), Payload auth (`/payload`) |
| Storage | Vercel Blob (Payload media) |
| Email | Resend (Payload email adapter) |
| Maps | Leaflet and OpenStreetMap tiles |
| Images | `next/image` and `sharp` |
| Hosting | Vercel (`sin1`) with Vercel Cron |
| Runtime | Node.js 24 |

There is no automated test suite or CI workflow in the repository yet.

## Architecture

```text
src/
  app/
    (site)/[locale]/        Public pages (Home, About, Residences, …)
    (admin)/velaris/        Staff login and dashboard
    (ops)/ops/              Placeholder sales console
    (payload)/              Payload admin and API
    api/                    Analytics, leads, operations, health, cron
  components/site/          Public UI components
  collections/content/      Payload collections (Users, Media, Pages)
  lib/                      Content, i18n, analytics, Supabase clients
  config/redirects.ts       Legacy WordPress redirect manifest
  payload.config.ts         Payload configuration
  proxy.ts                  Security headers, locale rewrite, route gating
supabase/migrations/        Application tables and row-level security
.planning/                  Project brief, requirements, roadmap, URL contract
```

Request flow:

- `proxy.ts` applies security headers, rewrites unprefixed paths to the internal `/en/*` route, redirects unauthenticated `/velaris` requests to login, and gates `/ops` on the presence of a Payload cookie.
- Public pages render from local content and call the Supabase-backed API routes for analytics and enquiries.
- `/velaris` reads Supabase directly on the server and calls `/api/operations` for board mutations.
- Payload is mounted separately under `/payload` and serves its REST and GraphQL APIs.

## Getting Started

Requirements: Node.js 24, npm, and a Supabase project.

```bash
git clone https://github.com/AgamaOrg/velaris.git
cd velaris
npm install
cp .env.example .env.local
# Fill in the values in .env.local
npm run dev
```

Open <http://localhost:3000>. English is at the root; Filipino is at <http://localhost:3000/fil>.

Then:

1. Apply the SQL files in `supabase/migrations/` to your Supabase project, using the SQL editor or the Supabase CLI.
2. Set `DATABASE_URL` and `PAYLOAD_SECRET` to use the Payload admin at `/payload`.
3. Set the Vercel Blob and Resend variables to enable media uploads and email in Payload.
4. Create a user in Supabase Auth for staff workspace access. Public sign-up is not exposed.

The public site renders without `DATABASE_URL`; the enquiry form and analytics require the Supabase public variables.

## Environment Variables

Copy `.env.example` to `.env.local`. Never commit real values.

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Pooled Postgres connection for Payload. |
| `DATABASE_URL_UNPOOLED` | Direct connection for migrations. |
| `PAYLOAD_SECRET` | Payload session and token secret. |
| `NEXT_PUBLIC_SITE_URL` | Canonical and Open Graph URL. |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL. |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabase publishable key. |
| `BLOB_READ_WRITE_TOKEN` | Vercel Blob token for public media. |
| `VERCEL_BLOB_PRIVATE_TOKEN` | Private Blob token for restricted documents. |
| `RESEND_API_KEY` | Resend API key for Payload email. |
| `RESEND_FROM_ADDRESS` | Default sender address. |
| `CRON_SECRET` | Bearer token checked by `/api/cron/jobs`. |
| `NODE_ENV` | Runtime environment. |

## Available Scripts

| Script | Description |
|---|---|
| `npm run dev` | Start the development server. |
| `npm run build` | Production build. |
| `npm run start` | Serve the production build. |
| `npm run lint` | Run ESLint. |
| `npm run typecheck` | Run TypeScript without emitting files. |
| `npm run typegen` | Generate Next.js route types. |
| `npm run payload:types` | Generate Payload types. |
| `npm run payload:importmap` | Generate the Payload admin import map. |
| `npm run migrate` | Run Payload migrations. |
| `npm run migrate:create` | Create a Payload migration. |

## External Services

| Service | Used for |
|---|---|
| Supabase | Postgres tables, row-level security, and staff authentication. |
| Vercel | Hosting, serverless functions in `sin1`, cron, and Blob storage. |
| Resend | Transactional email through the Payload adapter. |
| OpenStreetMap | Map tiles for the Location page. |
| Google Maps | External directions link from the Contact page. |
| Google Fonts | Federo, Source Serif 4, and Geist, self-hosted through `next/font`. |

No CRM, payment, messaging, calendar, or e-signature integration is connected.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, repository structure, branch and commit conventions, required checks, and the pull request process. Report security vulnerabilities privately through GitHub's Security tab, not in public issues.

## Deployment and Operations

The app deploys to **Vercel** as one Next.js application in `sin1`, with **Supabase** for Postgres, row-level security, and staff auth; **Vercel Blob** for media; **Resend** for Payload email; and **Vercel Cron** calling `/api/cron/jobs` daily. Branches get preview deployments; the production branch (conventionally `main`) is released from `dev`.

- Build and verify: `npm run lint`, `npm run typecheck`, `npm run build`.
- Health check: `GET /api/health` returns the deployed commit.
- Apply `supabase/migrations/` manually before deploying schema-dependent code.
- No staging environment, CI pipeline, monitoring, or backup drill exists yet.

See [DEPLOYMENT.md](DEPLOYMENT.md) for the architecture diagram, environment variables, migration order, release and rollback steps, logs, cron maintenance, credential handling, and known operational gaps.

## Documentation

- [Project brief](.planning/PROJECT.md)
- [Requirements](.planning/REQUIREMENTS.md)
- [Roadmap](.planning/ROADMAP.md)
- [URL contract and redirect manifest](.planning/URL_CONTRACT.md)
- [Architecture research](.planning/research/ARCHITECTURE.md)
- [Stack research](.planning/research/STACK.md)
- [Environment template](.env.example)

## Known Limitations

- Public content and imagery are placeholders: copy lives in `src/lib/content.ts` and page files, and images live in `public/dummy_pics/`. They are not production copy or final photography.
- Payload Pages are not connected to public routes; editing a page in `/payload` does not change the website.
- The staff workspace has no role enforcement beyond "signed in or not", and `/ops` is not implemented.
- The enquiry form stores leads but does not send a notification or confirmation email.
- The enquiry form requires consent in the UI, but the API does not store a consent record.
- There is no cookie-consent or privacy-notice flow yet.
- There are no unit inventory, pricing, reservation, tour-booking, KYC, or audit features.
- There is no automated test suite or CI pipeline.
- Public pricing and inventory are intentionally excluded from the public layer.
