# Migrations

The two parts of the schema are migrated separately.

## App tables (Supabase SQL)

Files in `supabase/migrations/`, applied in filename order:

| File | Creates |
| --- | --- |
| `20261031000000_content_pages.sql` | `content_pages` and its policies |
| `20261031000001_analytics.sql` | `analytics_events`, `leads`, indexes, policies |
| `20261031000002_operations_board.sql` | `kanban_boards`, `kanban_columns`, `kanban_cards`, indexes, policies, and the seeded `Velaris Operations` board |

The repository has no `supabase/config.toml`, so these are not wired to a local Supabase stack. Apply them in one of two ways:

1. In the Supabase dashboard, open SQL Editor and run each file in order.
2. With the Supabase CLI, link the project and push:

   ```bash
   npx supabase login
   npx supabase link --project-ref <your-project-ref>
   npx supabase db push
   ```

The tables use `create table if not exists` and the seed inserts check for existing rows, but `create policy` has no `if not exists` form. Running a file a second time fails on the policies, so run each file once per database.

To change the schema, add a new file named `YYYYMMDDHHMMSS_description.sql`. Do not edit files that have already been applied to production.

## Payload tables

`src/payload.config.ts` sets `push: false` and `migrationDir` to `/migrations` at the repository root. With `push: false`, Payload never changes the schema on its own; tables only appear when a migration runs. That folder does not exist yet, so Payload's tables have not been created from this repository.

To create and apply the first Payload migration:

```bash
npm run migrate:create   # writes migrations/<timestamp>.ts from the current collections
npm run migrate          # applies pending migrations using DATABASE_URL
```

Commit the generated `migrations/` folder. After changing any collection, run both commands again, then `npm run payload:types` to refresh `src/payload-types.ts`.

`.env.example` defines `DATABASE_URL_UNPOOLED` for migrations, but no code reads it; Payload always uses `DATABASE_URL`. If migrations fail through the transaction pooler (port 6543), run them with `DATABASE_URL` temporarily set to the direct connection string (port 5432).
