# Security

## Contents

- [Authentication and access control](authentication.md): the two login systems, sessions, roles, and what each route allows
- [Secrets management](secrets-management.md): which values are secret, where they live, and how to rotate them

## Summary

| Area | Mechanism |
| --- | --- |
| Workspace login (`/velaris`) | Supabase Auth, email and password, session in HTTP cookies managed by `@supabase/ssr` |
| CMS login (`/payload`) | Payload's built-in auth on the `users` collection, `payload-token` cookie, 8-hour tokens, lockout after 5 failed attempts |
| Data access | Postgres row level security on every app table; Payload collection `access` functions |
| Input validation | Type and length checks in each route handler, repeated as database `check` constraints and RLS `with check` clauses |
| Transport and browser | Security headers on every response (below), `poweredByHeader: false` |
| Search engines | Workspace and `/ops` layouts set `robots: noindex, nofollow` |

## HTTP security headers

`src/proxy.ts` sets these on every response it handles:

| Header | Value |
| --- | --- |
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains; preload` |
| `X-Frame-Options` | `DENY` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=(self), payment=()` |
| `Content-Security-Policy` | `default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob: https:; font-src 'self' https://fonts.gstatic.com; connect-src 'self' https:; frame-src 'self' https://my.matterport.com; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'` |

The CSP allows inline and eval'd scripts, which the inline light script and Payload's admin need today. A comment in the proxy notes a stricter nonce-based policy for `/ops` as planned work.

## Known gaps

- Any account that can sign in to Supabase Auth can open the workspace and edit the operations board; there are no roles on that side. Keep public sign-ups disabled in the Supabase project (Authentication, Sign In / Providers) and create team accounts by invitation.
- The `/ops` check in the proxy only looks for a `payload-token` cookie. The `/ops` pages are placeholders, so nothing is exposed yet, but real pages there must verify the token themselves.
- `/api/cron/jobs` is open to anyone when `CRON_SECRET` is unset. Always set it in production.
- `/api/leads` and `/api/analytics` have no rate limiting or bot protection.
- `src/payload.config.ts` falls back to the secret `VELARIS_DEV_SECRET_CHANGE_ME` when `PAYLOAD_SECRET` is missing. Production must set `PAYLOAD_SECRET`.

## Reporting a vulnerability

Do not open a public GitHub issue for a security problem. Report it privately to the repository maintainers through GitHub's private vulnerability reporting (Security tab, "Report a vulnerability") if it is enabled, or contact a maintainer of the AgamaOrg organization directly.
