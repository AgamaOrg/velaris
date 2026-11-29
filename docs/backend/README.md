# Backend

The backend runs inside the same Next.js app as the frontend. It has two parts:

- Route handlers in `src/app/api/` for enquiries, analytics, the operations board, health, and cron. They use the Supabase client and depend on Postgres row level security.
- Payload CMS 3, mounted at `/payload` (admin UI) and `/api/*` (its REST API), configured in `src/payload.config.ts`.

## Contents

- [Architecture](architecture.md): request flow, business logic, validation, error handling, integrations, background jobs
- [API reference](api-reference.md): every endpoint with request and response formats

## Communication

All traffic is HTTPS and JSON. Browsers call the route handlers with `fetch`. Server Components and Server Actions call Supabase directly. Payload talks to Postgres through `@payloadcms/db-postgres` and the `pg` driver.

There is no message broker. OpenAPI and Swagger are not configured. The custom API is five route files, so a Markdown reference is enough for now; if the API grows, generating an OpenAPI spec from the handlers would be worth the effort.
