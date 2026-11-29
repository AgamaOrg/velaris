# Authentication and access control

The app has two separate login systems. They do not share accounts.

| | Supabase Auth | Payload auth |
| --- | --- | --- |
| Protects | `/velaris` workspace, `/api/operations`, reads of leads and analytics | `/payload` admin, Payload REST API |
| Accounts stored in | `auth.users` (Supabase) | Payload `users` collection |
| Sign-in | `/velaris/login` form, Server Action `signInWithPassword` | Payload's login screen at `/payload` |
| Session | `sb-*` cookies from `@supabase/ssr` | `payload-token` cookie (JWT) |
| Roles | None | `admin`, `content-editor`, `marketing`, `sales-manager`, `sales-agent`, `compliance` |

## Supabase sessions

1. The login form posts email and password to a Server Action, which calls `supabase.auth.signInWithPassword`. On success Supabase writes the session cookies and the action redirects to `/velaris`. On failure it redirects to `/velaris/login?error=invalid_credentials`, and the page shows a generic message that does not reveal whether the email exists.
2. On every request under `/velaris` or `/auth`, the proxy calls `refreshSupabaseSession`, which runs `supabase.auth.getUser()`. That call checks the token with the Supabase Auth server and rotates the cookies when they are close to expiring.
3. A `GET` or `HEAD` to `/velaris` without a user is redirected to `/velaris/login`. The page itself calls `getUser()` again and redirects if there is no user, so the check does not depend on the proxy alone.
4. `POST /auth/signout` calls `supabase.auth.signOut()` and redirects to the login page.

Server Components cannot write cookies, so `createSupabaseServerClient` ignores cookie writes there; the proxy handles refreshes.

Token lifetimes and refresh behaviour are set in the Supabase project (Authentication settings), not in this repository.

## Access by route

| Route | Who can use it | Enforced by |
| --- | --- | --- |
| Public site pages | Everyone | No check needed; content is static |
| `POST /api/leads` | Everyone | RLS insert policy for `anon` and `authenticated` |
| `POST /api/analytics` | Everyone | RLS insert policy for `anon` and `authenticated` |
| `/velaris` | Signed-in Supabase users | Proxy redirect and a `getUser()` check in the page |
| Dashboard reads of `analytics_events`, `leads`, `content_pages` | Signed-in Supabase users | RLS select policies for `authenticated` |
| `/api/operations` (all methods) | Signed-in Supabase users | `getUser()` in the handler and RLS on the kanban tables |
| `/api/cron/jobs` | Callers with `Bearer <CRON_SECRET>` | Header check in the handler |
| `/payload`, `/api/{collection}` | Depends on the collection rules below | Payload |

Because the route handlers use the publishable key and the user's own session, a bug in a handler cannot read more than RLS allows. The app never uses the Supabase service role key.

## Payload CMS

Settings on the `users` collection (`src/collections/content/Users.ts`):

- Tokens expire after 8 hours.
- Five failed logins lock the account for 10 minutes.

Collection access rules:

| Collection | Create | Read | Update | Delete |
| --- | --- | --- | --- | --- |
| `users` | `admin` | `admin` sees all; others see only themselves | `admin` any; others only themselves | `admin` |
| `media` | Payload default (any logged-in user) | Everyone | Payload default | Payload default |
| `pages` | Payload default | Logged in: all; anonymous: only `_status = published` | Payload default | Payload default |

The roles other than `admin` exist as field values only. No access rule checks for them yet.

The first Payload user has to be created through the `/payload` admin's first-run screen once the Payload tables exist (see [migrations](../database/migrations.md#payload-tables)). Give that account the `admin` role.

## Input validation

Each public handler checks types and lengths and trims strings before writing, and the database enforces the same rules with `check` constraints and RLS `with check` clauses. Details per field are in the [API reference](../backend/api-reference.md). The workspace never renders stored text as HTML, so React's escaping covers lead and card content.
