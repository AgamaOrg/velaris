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
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [External Services](#external-services)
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
| `NEXT_PUBLIC_SERVER_URL` | Public server URL. |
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
