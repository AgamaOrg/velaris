# Components and state

## Public site components

All live in `src/components/site/`. Client Components are marked (C).

| Component | Role |
| --- | --- |
| `Header` (C) | Top navigation, mobile menu, language switch |
| `Footer` | Footer links, address, back-to-top |
| `StickyCta` (C) | Floating "Book a viewing" button |
| `PageHero` | Hero block used at the top of most pages |
| `SectionHeading`, `EditorialSplit`, `StatBand`, `CtaBand`, `Marquee` | Layout sections |
| `UnitCard`, `AmenityCard`, `ArticleCard` | Cards for residences, amenities, and news |
| `FloorPlan`, `FloorPlanViewer` (C) | Floor plan drawing (variants `a`, `b`, `c` from `public/art`) with zoom controls |
| `PanoramaTour` (C) | Drag-to-look 360° view with a still-image fallback |
| `Gallery`, `CoverImage` | Image layouts |
| `DistrictMap` (C) | Leaflet map of Bridgetowne |
| `ContactForm` (C) | Enquiry form that posts to `/api/leads` |
| `AnalyticsTracker` (C) | Sends page views and clicks to `/api/analytics` |
| `Reveal` (C), `CountUp` (C), `LandingLoader` (C) | Scroll and load animations |
| `ArrowLink` | Link with an arrow icon |

### Live light (`src/components/site/light/`)

The site changes its tint with the time of day in Manila. `src/lib/light.ts` maps the Manila clock to one of four phases: dawn (05:00 to 06:59), day (07:00 to 15:59), golden (16:00 to 18:29), and night (the rest). An inline script in the site layout sets `data-light` on `<html>` before React loads, so the page does not flash the wrong colours. A visitor can override the phase with `?light=dawn|day|golden|night` or through the light control, which saves the choice in `localStorage` under `velaris-light`.

`LightProvider` holds the current phase in React context, and `useLight` reads it. `LightControl`, `LightScrubber`, `SunPath`, and `HeroOverture` are the UI pieces.

## Workspace components

These live in `src/app/(admin)/` next to the pages that use them.

| Component | Role |
| --- | --- |
| `AdminSidebar` (C) | Collapsible navigation for the workspace tabs |
| `AdminWorkspaceTabs`, `AdminWorkspaceNav`, `AdminAnalyticsTabs` (C) | Hash-based tab switching |
| `AdminBoard` (C) | Kanban board backed by `/api/operations` |
| `AdminTransitionGate` (C), `loading.tsx` | Loading transitions |

## State management

There is no global state library. State is kept in four places:

| State | Where it lives |
| --- | --- |
| Page content | Static data in `src/lib/content.ts`, read by Server Components |
| Light phase | React context in `LightProvider`, mirrored to `localStorage` |
| Form and board state | Local `useState` inside `ContactForm` and `AdminBoard` |
| Analytics session id | `localStorage` key `velaris-analytics-session`, a random UUID created on first visit |
| Workspace tab and range | URL hash and `?range=` query parameter |

## Talking to the backend

| Caller | Request | Result |
| --- | --- | --- |
| `ContactForm` | `POST /api/leads` with name, email, phone, interest, message, consent, and locale | Shows a thank-you message on `201`, an error message otherwise |
| `AnalyticsTracker` | `POST /api/analytics` on mount (`page_view`) and on every click on a link or button (`click`, labelled with the element text) | Fire-and-forget with `keepalive: true` |
| `AdminBoard` | `GET`, `POST`, `PATCH`, `DELETE /api/operations` | Loads, adds, moves, and removes cards |
| `/velaris` page | Server-side Supabase queries in `getAnalyticsSummary` (`src/lib/analytics.ts`) | Dashboard numbers and charts |
| `/velaris/login` | A Server Action calling `supabase.auth.signInWithPassword` | Redirects to `/velaris` or back with `?error=invalid_credentials` |

If `AdminBoard` cannot load the board, it shows "Run the operations board migration in Supabase to enable this workspace."
