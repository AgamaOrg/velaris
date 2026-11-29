# Routing

## Public URLs

English is served at the root and Filipino under `/fil`. Internally both live in `src/app/(site)/[locale]/`, and `src/proxy.ts` rewrites unprefixed paths to `/en/...` so the `[locale]` segment always has a value. Visitors never see `/en` in the address bar.

| Public URL (English) | Filipino | Page file |
| --- | --- | --- |
| `/` | `/fil` | `[locale]/page.tsx` |
| `/about` | `/fil/about` | `[locale]/about/page.tsx` |
| `/residences` | `/fil/residences` | `[locale]/residences/page.tsx` |
| `/residences/:slug` | `/fil/residences/:slug` | `[locale]/residences/[slug]/page.tsx` |
| `/amenities` | `/fil/amenities` | `[locale]/amenities/page.tsx` |
| `/location` | `/fil/location` | `[locale]/location/page.tsx` |
| `/developer` | `/fil/developer` | `[locale]/developer/page.tsx` |
| `/news` | `/fil/news` | `[locale]/news/page.tsx` |
| `/news/:slug` | `/fil/news/:slug` | `[locale]/news/[slug]/page.tsx` |
| `/contact` | `/fil/contact` | `[locale]/contact/page.tsx` |

Residence and news slugs come from the `units` and `news` arrays in `src/lib/content.ts`. An unknown slug or locale calls `notFound()` and renders `[locale]/not-found.tsx`. Anything outside the site group that does not match falls back to `src/app/not-found.tsx`.

To build a link in code, use `localePath(locale, path)` from `src/lib/i18n.ts`. It returns `/about` for English and `/fil/about` for Filipino, and it never emits `/en`.

## Internal URLs

| URL | Purpose | Access |
| --- | --- | --- |
| `/velaris/login` | Workspace sign-in form | Public |
| `/velaris` | Team dashboard | Supabase session required |
| `/auth/signout` | `POST` only. Signs out and redirects to `/velaris/login` | Any |
| `/ops`, `/ops/login` | Placeholder pages for a future operations console | Redirects to `/ops/login` without a `payload-token` cookie |
| `/payload` | Payload CMS admin | Payload login |
| `/api/*` | Route handlers and the Payload REST API | See the [API reference](../backend/api-reference.md) |

## What the proxy does

`src/proxy.ts` is the Next.js 16 replacement for `middleware.ts`. It runs on every path except `_next/static`, `_next/image`, `favicon.ico`, `sitemap.xml`, and `robots.txt`, in this order:

1. For paths starting with `/velaris` or `/auth`, it refreshes the Supabase session cookie.
2. A `GET` or `HEAD` to exactly `/velaris` with no Supabase user is redirected to `/velaris/login`.
3. Paths under `/api`, `/velaris`, `/payload`, `/_next`, `/graphql`, `/auth`, and any path containing a dot pass through untouched.
4. Paths under `/ops` (except `/ops/login`) redirect to `/ops/login` if the `payload-token` cookie is missing. This only checks that the cookie exists.
5. `/fil` and `/fil/*` pass through.
6. Everything else is rewritten to `/en` plus the path.

Every response gets the security headers listed in [security](../security/README.md#http-security-headers).

## Legacy redirects

The old WordPress site used different URLs. `src/config/redirects.ts` holds a static list of permanent redirects that `next.config.ts` passes to Next.js, so each old URL reaches its new page in a single hop with the query string kept. Examples:

| Old URL | New URL |
| --- | --- |
| `/about-us` | `/about` |
| `/the-developer` | `/developer` |
| `/news-and-events`, `/news-events`, `/feed`, `/rss`, `/category/*`, `/tag/*` | `/news` |
| `/units/:name` (12 entries) | `/residences/:name` |
| `/show-gallery` | `/contact` |
| `/author/*` | `/about` |

Add new entries to that file. Next.js applies these redirects before the proxy runs.

## Workspace tabs

The dashboard at `/velaris` is a single page. Its tabs (Overview, Traffic, Audience, Conversion, Operations) are client-side and switch on the URL hash (`#analytics`, `#traffic`, `#audience`, `#conversion`, `#operations`). The date range is a query parameter: `?range=12h`, `24h`, `7d`, or `30d` (default `30d`).
