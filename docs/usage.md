# Using the application

## Public site

The site presents The Velaris Residences in English (`/`) and Filipino (`/fil`). The language switch in the header moves between the two versions of the same page.

| Page | What a visitor can do |
| --- | --- |
| Home | Overview, highlights of residences, amenities, location, and news |
| Residences | Browse all residence types. Open one to see its specifications, an interactive floor plan, a 360° view, and the light scrubber |
| Amenities, Location, Developer, About | Read about the building, the Bridgetowne district (with a map), and RHK Land |
| News | Read news posts |
| Contact | Show gallery address and hours, and the enquiry form |

The light control in the header tints the site for dawn, midday, golden hour, or night. "Auto" follows the current time in Manila. Adding `?light=golden` (or `dawn`, `day`, `night`) to any URL forces a phase, which is handy for screenshots.

Residence, news, and team content is edited in `src/lib/content.ts`. Each text value has an `en` and a `fil` version, and a change there goes live with the next deployment.

## Sending an enquiry

1. Open `/contact`.
2. Fill in name and email, optionally a phone number, a residence of interest, and a message.
3. Tick the consent box and submit.

Expected result: the form is replaced by "Thank you." and a note that the team will reply within one business day. The enquiry is saved in the `leads` table with status `new`. If name, email, or consent is missing, the form shows "Name, email, and consent are required." and sends nothing. If the server rejects it, the form shows "We could not send your request. Please try again."

Leads are not emailed to anyone yet. The team sees the count on the dashboard; the details are in Supabase, Table Editor, `leads`.

## Team workspace

1. Go to `/velaris/login`. Signing in from `/velaris` redirects there automatically.
2. Sign in with an account an administrator created in Supabase Auth. Wrong details show "We couldn't sign you in. Check your details and try again."
3. You land on the dashboard. "Sign out" in the top bar ends the session.

### Dashboard

The Overview tab shows six numbers for the selected range: page views, clicks, sessions, retention (share of sessions that came back on another day), leads, and the total content pages in `content_pages`. Below them are a chart of page views and clicks over time, the top five clicked labels as "residence interest", and the latest events.

To change the range, pick Last 12 hours, Last 24 hours, Last 7 days, or Last 30 days and press Apply. The URL becomes `/velaris?range=7d`, so a range can be bookmarked or shared. If there are no events yet, the page says "Analytics are connected and waiting for the first visitor events."

The other analytics tabs break the same data down further: Traffic covers page views and clicks over time, Audience covers returning sessions and retention, and Conversion follows visits through to enquiries. The tabs change the URL hash (for example `#traffic`) without reloading.

Page views from your own browsing are counted too, including visits while signed in; those events also store your user id.

### Operations board

Open the Operations tab.

- Add a task: type a title (up to 160 characters), choose a priority (low, normal, high), and submit. It appears in "Ideas".
- Move a task: drag it to another column (Planned, In progress, Review, Published). It goes to the end of that column.
- Remove a task: use the card's remove control and confirm.

Every signed-in team member sees and can change the same board.

## Payload admin

Open `/payload` and sign in with a Payload user (separate from the workspace login). From there an editor can:

- upload images, PDFs, and videos to Media, with alt text in both languages
- create Pages with a title, slug, rich text, and SEO fields, saved as drafts with autosave and published when ready
- manage users and roles, for accounts with the `admin` role

Payload pages and media are not shown on the public site yet.

## Checking the app is up

```bash
curl https://<your-domain>/api/health
```

Expected: `{"status":"ok","timestamp":"...","version":"<7-character commit>"}`.
