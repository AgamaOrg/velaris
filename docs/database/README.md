# Database

The database is Supabase Postgres, hosted in `ap-southeast-1` (Singapore) next to the Vercel `sin1` region. Two kinds of tables share it:

| Owner | Tables | Access technology | Schema source |
| --- | --- | --- | --- |
| App | `content_pages`, `analytics_events`, `leads`, `kanban_boards`, `kanban_columns`, `kanban_cards` | `@supabase/supabase-js` through PostgREST, guarded by row level security | SQL files in `supabase/migrations/` |
| Payload CMS | `users`, `media`, `pages`, and Payload's own version, locale, and preference tables | `@payloadcms/db-postgres` (Drizzle on `pg`) over `DATABASE_URL` | Payload migrations in `/migrations` (not created yet) |

Supabase Auth also keeps workspace logins in its own `auth.users` table. Several app tables point to it.

## Contents

- [Schema and data dictionary](schema.md): every app table, column, constraint, index, policy, and relationship, with an ER diagram
- [Migrations](migrations.md): how to apply the SQL migrations and how Payload migrations are set up
