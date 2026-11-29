# API reference

Base URL: the site origin, for example `http://localhost:3000` locally. All bodies are JSON. All responses carry the [security headers](../security/README.md#http-security-headers).

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/leads` | None | Submit an enquiry |
| `POST` | `/api/analytics` | None | Record a page view or click |
| `GET` | `/api/operations` | Supabase session | Load the operations board |
| `POST` | `/api/operations` | Supabase session | Add a card |
| `PATCH` | `/api/operations` | Supabase session | Move a card |
| `DELETE` | `/api/operations` | Supabase session | Remove a card |
| `GET` | `/api/health` | None | Liveness check |
| `GET` | `/api/cron/jobs` | `Authorization: Bearer <CRON_SECRET>` | Run queued Payload jobs |
| `POST` | `/auth/signout` | Any | Sign out of the workspace |
| any | `/api/{collection}` | Payload | Payload REST API |

"Supabase session" means the `sb-*` auth cookies set when signing in at `/velaris/login`. Requests without them get `401`.

## POST /api/leads

Request:

```json
{
  "name": "Maria Santos",
  "email": "maria@example.com",
  "phone": "+63 917 000 0000",
  "interest": "two-bedroom-suite",
  "message": "Weekend viewing, please.",
  "locale": "en"
}
```

| Field | Type | Rules |
| --- | --- | --- |
| `name` | string | Required, 1 to 160 characters after trimming |
| `email` | string | Required, at most 254 characters, must contain `@` |
| `phone` | string | Optional, cut to 40 characters |
| `interest` | string | Optional, cut to 160 characters |
| `message` | string | Optional, cut to 2000 characters |
| `locale` | string | `fil` or anything else (stored as `en`) |

Other fields (the form also sends `consent`) are ignored.

| Status | Body |
| --- | --- |
| `201` | `{ "ok": true }` |
| `400` | `{ "error": "Name and a valid email are required" }` |
| `500` | `{ "error": "Unable to save enquiry" }` |

## POST /api/analytics

Request:

```json
{
  "event_name": "click",
  "session_id": "3f0c9a5e-4f7e-4d2a-9a51-8a3c5c1e2b77",
  "path": "/residences",
  "label": "Two Bedroom Suite",
  "metadata": {}
}
```

| Field | Type | Rules |
| --- | --- | --- |
| `event_name` | string | `page_view` or `click` |
| `session_id` | string | 16 to 128 characters |
| `path` | string | 1 to 512 characters |
| `label` | string | Optional, cut to 160 characters |
| `metadata` | object | Optional, defaults to `{}` |

| Status | Body |
| --- | --- |
| `204` | empty |
| `400` | `{ "error": "Invalid analytics event" }` |
| `500` | `{ "error": "Unable to record event" }` |

## GET /api/operations

Response `200`:

```json
{
  "board": { "id": 1, "name": "Velaris Operations" },
  "columns": [
    { "id": 1, "name": "Ideas", "position": 0 },
    { "id": 2, "name": "Planned", "position": 1 }
  ],
  "cards": [
    {
      "id": 7,
      "column_id": 1,
      "title": "Shoot golden hour photos",
      "description": null,
      "priority": "high",
      "position": 0,
      "created_at": "2026-11-30T02:15:00.000Z"
    }
  ]
}
```

Errors: `401 { "error": "Authentication required" }`, `500 { "error": "Unable to load operations board" }` when the board row is missing, `500 { "error": "Unable to load operations board data" }` when columns or cards fail to load.

## POST /api/operations

Request: `{ "title": "Shoot golden hour photos", "columnId": 1, "priority": "high" }`

`title` is required (1 to 160 characters). `columnId` must be an existing column. `priority` is `low` or `high`; anything else becomes `normal`.

| Status | Body |
| --- | --- |
| `201` | `{ "card": { ...same shape as in GET } }` |
| `400` | `{ "error": "A title and column are required" }` or `{ "error": "The selected column does not exist" }` |
| `401` | `{ "error": "Authentication required" }` |
| `500` | `{ "error": "Unable to create card" }` |

## PATCH /api/operations

Request: `{ "cardId": 7, "columnId": 3, "position": 0 }`

All three are required. `position` is floored and clamped to zero or above. `updated_at` is set to the current time.

| Status | Body |
| --- | --- |
| `200` | `{ "card": { "id": 7, "column_id": 3, "position": 0 } }` |
| `400` | `{ "error": "Card, column, and position are required" }` |
| `401` | `{ "error": "Authentication required" }` |
| `500` | `{ "error": "Unable to move card" }` |

## DELETE /api/operations

Request: `{ "cardId": 7 }`. `cardId` must be an integer.

| Status | Body |
| --- | --- |
| `200` | `{ "success": true }` |
| `400` | `{ "error": "A valid card is required" }` |
| `401` | `{ "error": "Authentication required" }` |
| `500` | `{ "error": "Unable to remove task" }` |

## GET /api/health

Always returns `200`:

```json
{ "status": "ok", "timestamp": "2026-11-30T02:15:00.000Z", "version": "860c784" }
```

`version` is the first seven characters of `VERCEL_GIT_COMMIT_SHA`, or `dev` when that variable is not set. The endpoint does not check the database.

## GET /api/cron/jobs

Header: `Authorization: Bearer <CRON_SECRET>`. Vercel Cron adds this header automatically when `CRON_SECRET` is set on the project. If `CRON_SECRET` is not set, the endpoint accepts any caller.

| Status | Body |
| --- | --- |
| `200` | `{ "ok": true, "timestamp": "..." }` |
| `401` | `{ "error": "Unauthorized" }` |
| `500` | `{ "error": "Job runner failed" }` |

## POST /auth/signout

Signs out of Supabase and redirects (`307`) to `/velaris/login`. The workspace's "Sign out" button submits a form to this route.

## Payload REST API

Payload serves `GET`, `POST`, `PATCH`, `PUT`, `DELETE`, and `OPTIONS` on `/api/{collection}` and `/api/{collection}/{id}` for `users`, `media`, and `pages`, plus its auth endpoints such as `POST /api/users/login`. Access rules come from each collection's `access` block; see [access control](../security/authentication.md#payload-cms). Payload's own documentation covers query parameters and response shapes.

Try the public endpoints locally:

```bash
curl -i http://localhost:3000/api/health

curl -i -X POST http://localhost:3000/api/leads \
  -H "Content-Type: application/json" \
  -d '{"name":"Test Visitor","email":"test@example.com","locale":"en"}'
```
