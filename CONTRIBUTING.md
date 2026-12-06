# Contributing to Velaris

Thanks for helping. This guide covers setup, conventions, checks, and the pull request process.

## Before You Start

- Node.js 24 and npm (see `engines` in `package.json`).
- Git and a GitHub account.
- A Supabase project if you need the enquiry form, analytics, or staff workspace. The public site renders without one.

Read `README.md` first for the architecture, scripts, and environment table. Two things worth knowing early:

- This project runs **Next.js 16**, whose APIs and conventions differ from earlier versions. Read the relevant guide in `node_modules/next/dist/docs/` before writing Next.js code.
- `src/` uses 2-space indentation, single quotes, and no semicolons. There is no configured formatter; match the file you are editing and do not reformat unrelated code.

## Fork and Clone

```bash
# Fork https://github.com/AgamaOrg/velaris on GitHub, then:
git clone https://github.com/<your-user>/velaris.git
cd velaris
git remote add upstream https://github.com/AgamaOrg/velaris.git
git fetch upstream
git checkout -b <type>/<short-description> upstream/dev
```

Normal contributions target `dev`. `main` is the stable branch and is updated from `dev` by maintainers.

## Local Setup

Follow [Getting Started](README.md#getting-started) for the install steps. Then:

1. Copy `.env.example` to `.env.local` and fill in what you need. Never commit real values.
2. Apply the SQL files in `supabase/migrations/` to your Supabase project.
3. `npm run dev` and open <http://localhost:3000>.

The public site needs no database. The enquiry form and analytics need the `NEXT_PUBLIC_SUPABASE_*` variables. Payload needs `DATABASE_URL` and `PAYLOAD_SECRET`. Media and email in Payload need the Blob and Resend variables.

## Repository Structure

| Path | What lives there |
|---|---|
| `src/app/(site)/[locale]/` | Public pages, route groups, `en`/`fil` locales. |
| `src/components/site/` | Public UI: header, footer, forms, sections, light control. |
| `src/app/(admin)/` | Staff workspace: login, dashboard, operations board. |
| `src/app/(ops)/` | Reserved sales console. It is a placeholder; do not build on it. |
| `src/app/(payload)/` | Payload admin and API mounts. |
| `src/collections/` | Payload collections: Pages, Media, Users. |
| `src/app/api/` | Route handlers: leads, analytics, operations, health, cron. |
| `supabase/migrations/` | Postgres tables and row-level security for the app. |
| `src/lib/` | Shared content, i18n, analytics, Supabase clients, helpers. |
| `src/config/redirects.ts` | Legacy redirects. Update it when a public URL changes. |
| `src/proxy.ts` | Security headers and route gating. |
| `.planning/` | Project brief, requirements, roadmap, URL contract. |
| `src/styles/globals.css` | Tailwind import and design tokens. |

Put a change where the existing pattern lives. Public copy and imagery are still placeholders in `src/lib/content.ts` and `public/dummy_pics/`; Payload pages do not feed the public site yet.

## Branch Names

Use `<type>/<short-description>`:

- `feat/lead-inbox`
- `fix/login-redirect`
- `docs/contributing`
- `chore/dependency-update`
- `refactor/analytics-query`

Keep one concern per branch.

## Commit Messages

Use [Conventional Commits](https://www.conventionalcommits.org/): `type: imperative summary`.

Examples from this repository:

```
feat: implement analytics tracking and lead submission functionality
fix: improve redirect logic for unauthenticated users on /velaris
docs: readme user-flows
```

One logical change per commit. Do not commit secrets, `.env.local`, or real client data.

## Coding Standards

- TypeScript is strict. Prefer explicit types at module boundaries.
- Use the `@/*` import alias.
- Server components by default; add `'use client'` only where interactivity requires it.
- Reuse the Tailwind tokens and components already in `src/components/site/` and `src/styles/globals.css`.
- Follow the surrounding file's style. There is no Prettier, ESLint auto-format, or EditorConfig; do not add one as part of a feature.
- New routes under `src/app/` should consider `loading.tsx`, `error.tsx`, and metadata, as the existing routes do.

## Dependencies

Use npm and keep `package-lock.json` in sync. Avoid adding a dependency for something the platform or an installed package already does. Open an issue before changing a framework major, the database schema, or a core integration.

If a change needs a new environment variable, add it to `.env.example` and the README table.

## Adding or Changing a Feature

1. Open or find an issue describing the problem, and agree on the approach for anything large.
2. Branch from `dev`.
3. Implement the smallest complete change, including callers and fixtures.
4. If the schema changes, add a migration in `supabase/migrations/` and mention it in the PR.
5. If Payload types or Next.js route types change, run `npm run payload:types` and `npm run typegen` and commit the generated output.
6. Update the README when behavior, scripts, or environment variables change.
7. Run the checks below, then open a pull request.

## Required Checks

There is **no automated test suite and no CI pipeline** yet. Before opening a pull request, run:

```bash
npm run lint
npm run typecheck
npm run build
```

Also run `npm run payload:types` and `npm run typegen` when the change affects Payload or routes. Manually exercise the flows you touched, including mobile width and reduced motion for public UI changes. Say in the PR what you tested and what you could not test.

Do not claim tests that do not exist. If you add a test framework, treat it as a separate, discussed change.

## Pull Requests

- Target `dev`.
- Link the issue and keep the branch focused.
- Fill in the pull request template.
- Include before/after screenshots or a recording for public UI changes.
- Call out breaking changes, migrations, new environment variables, and manual steps.
- Respond to review feedback with follow-up commits; avoid force-pushing over a review in progress.
- A maintainer reviews and merges.

## Bugs and Feature Requests

Search existing issues first. For a bug, include:

- Steps to reproduce.
- Expected and actual behavior.
- Browser, device, and OS.
- Relevant logs or screenshots, with secrets and personal data removed.

For a feature request, describe the problem, who it is for, and the behavior you propose. Note whether it is already in `.planning/ROADMAP.md`.

## Security

Do not report vulnerabilities in a public issue or pull request. Use GitHub's private **Report a vulnerability** flow under the repository's **Security** tab. Include the affected paths, impact, and reproduction steps. Do not include real client data or live credentials.
