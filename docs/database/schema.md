# Schema and data dictionary

All app tables are in the `public` schema and have row level security enabled. The definitions below come from `supabase/migrations/`.

## Entity relationships

```mermaid
erDiagram
  AUTH_USERS ||--o{ CONTENT_PAGES : "created_by / updated_by"
  AUTH_USERS ||--o{ ANALYTICS_EVENTS : "user_id"
  AUTH_USERS ||--o{ KANBAN_CARDS : "created_by"
  KANBAN_BOARDS ||--o{ KANBAN_COLUMNS : "board_id"
  KANBAN_BOARDS ||--o{ KANBAN_CARDS : "board_id"
  KANBAN_COLUMNS ||--o{ KANBAN_CARDS : "column_id"
  LEADS
```

`leads` has no foreign keys. References to `auth.users` use `on delete set null`, so deleting a login keeps its content, events, and cards. Deleting a board or column cascades to its columns and cards.

## content_pages

Bilingual page content managed outside Payload. The dashboard counts its rows; no page reads it yet.

| Column | Type | Null | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | no | `gen_random_uuid()` | Primary key |
| `slug` | `text` | no | | Unique together with `locale` |
| `locale` | `text` | no | | `en` or `fil` |
| `title` | `text` | no | | |
| `body` | `jsonb` | no | `'{}'` | |
| `status` | `text` | no | `'draft'` | `draft` or `published` |
| `created_by` | `uuid` | yes | | `auth.users(id)`, set null on delete |
| `updated_by` | `uuid` | yes | | `auth.users(id)`, set null on delete |
| `created_at` | `timestamptz` | no | `now()` | |
| `updated_at` | `timestamptz` | no | `now()` | Not updated automatically |

Policies: anyone can select rows where `status = 'published'`; authenticated users can select, insert, update, and delete any row.

## analytics_events

One row per page view or click.

| Column | Type | Null | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | `bigint` identity | no | | Primary key |
| `event_name` | `text` | no | | `page_view` or `click` |
| `session_id` | `text` | no | | 16 to 128 characters |
| `path` | `text` | no | | 1 to 512 characters |
| `label` | `text` | yes | | Clicked element text |
| `metadata` | `jsonb` | no | `'{}'` | |
| `user_id` | `uuid` | yes | | `auth.users(id)`, set null on delete |
| `occurred_at` | `timestamptz` | no | `now()` | |

Indexes: `analytics_events_occurred_at_idx` on `(occurred_at desc)`, `analytics_events_event_name_idx` on `(event_name, occurred_at desc)`.

Policies: `anon` and `authenticated` can insert rows that pass the same event, session, and path checks. Only `authenticated` can select.

## leads

Enquiries from the contact form.

| Column | Type | Null | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | `bigint` identity | no | | Primary key |
| `name` | `text` | no | | Insert policy requires 1 to 160 characters |
| `email` | `text` | no | | Insert policy requires 3 to 254 characters |
| `phone` | `text` | yes | | |
| `interest` | `text` | yes | | Residence slug from the form |
| `message` | `text` | yes | | |
| `locale` | `text` | no | `'en'` | `en` or `fil` |
| `status` | `text` | no | `'new'` | `new`, `contacted`, `qualified`, or `closed` |
| `created_at` | `timestamptz` | no | `now()` | |

Policies: `anon` and `authenticated` can insert; only `authenticated` can select. There is no update or delete policy, so lead status can only be changed from the Supabase dashboard or with the service role key.

## kanban_boards

| Column | Type | Null | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | `bigint` identity | no | | Primary key |
| `name` | `text` | no | | The API looks up the board named `Velaris Operations` |
| `created_at` | `timestamptz` | no | `now()` | |

## kanban_columns

| Column | Type | Null | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | `bigint` identity | no | | Primary key |
| `board_id` | `bigint` | no | | `kanban_boards(id)`, cascade on delete |
| `name` | `text` | no | | |
| `position` | `integer` | no | `0` | Unique together with `board_id` |
| `created_at` | `timestamptz` | no | `now()` | |

Index: `kanban_columns_board_position_idx` on `(board_id, position)`.

Seed data: Ideas (0), Planned (1), In progress (2), Review (3), Published (4).

## kanban_cards

| Column | Type | Null | Default | Notes |
| --- | --- | --- | --- | --- |
| `id` | `bigint` identity | no | | Primary key |
| `board_id` | `bigint` | no | | `kanban_boards(id)`, cascade on delete |
| `column_id` | `bigint` | no | | `kanban_columns(id)`, cascade on delete |
| `title` | `text` | no | | 1 to 160 characters |
| `description` | `text` | yes | | Not editable from the UI yet |
| `priority` | `text` | no | `'normal'` | `low`, `normal`, or `high` |
| `position` | `integer` | no | `0` | Order within the column |
| `created_by` | `uuid` | yes | | `auth.users(id)`, set null on delete |
| `created_at` | `timestamptz` | no | `now()` | |
| `updated_at` | `timestamptz` | no | `now()` | Set by the `PATCH` handler |

Index: `kanban_cards_board_column_position_idx` on `(board_id, column_id, position)`.

Policies on all three kanban tables: `authenticated` has full access; `anon` has none.

## Payload tables

Payload generates its tables from the collections in `src/collections/content/`. Fields defined there:

| Collection | Fields |
| --- | --- |
| `users` | `email`, password hash (Payload auth), `name` (required), `role` (required, default `sales-agent`), `team`, `active` (default `true`) |
| `media` | file metadata, `alt` (required, localized), `caption` (localized), generated image sizes |
| `pages` | `title` (required, localized), `slug` (required, unique), `content` (rich text, localized), `legacyUrl`, `seo.title`, `seo.description`, `seo.ogImage` (relation to `media`), `seo.noindex`, plus draft `_status` |

`src/payload-types.ts` holds the generated TypeScript types. Regenerate it with `npm run payload:types` after changing a collection.
