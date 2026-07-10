# One-click Teams meeting scheduler

A single static page (`index.html`) that lets a VA pick a client and open a
pre-filled meeting in the **Teams desktop app**, created under whichever
Microsoft account is signed in — no OAuth, no stored credentials, no backend.

## How it works

1. On load, the page reads the client list from Supabase via the **`clients_meeting_picker`**
   view (name + email only, active clients that have an email — 48 of 67).
2. VA selects a client, optionally sets their own name / start time / length.
3. **Create meeting** opens the Teams "new meeting" deep-link in a new tab:
   `https://teams.microsoft.com/l/meeting/new?subject=…&attendees=…&startTime=…&endTime=…`
   which prompts to open the **Teams desktop app** (web fallback), pre-filled with:
   - Title: `{Client Name} <> {Your name}` (defaults to `… <> VA`)
   - Attendee: client's email
   - Start / end: next hour on the hour, 30 min (all editable)
   - `startTime`/`endTime` carry the local tz offset (e.g. `+05:30`) so Teams
     doesn't shift the time.

## Teams meeting — nothing to configure

Because the event is scheduled **inside Teams**, it's a Teams online meeting
automatically. There is no toggle and no Outlook setting to enable (verified
against Microsoft docs — the Outlook compose deep-link has no `online=true`
param, which is why we schedule via Teams instead).

**One caveat:** Microsoft documents the `attendees` param for internal Entra
UPNs. Clients here have **external** emails (gmail / business), which may not
pre-fill as attendees. The page shows a reminder to paste the client's email
into *Add required attendees* if it's empty before sending. Test with one real
client to confirm behaviour in your tenant.

## Security model

The anon key is embedded in the page (unavoidable for a static site) but is safe:

- RLS is **enabled** on `public.clients` with no policies → the anon key reads
  **zero rows** from the base table.
- Anon is granted `SELECT` on **`public.clients_meeting_picker`** only, which
  exposes just `client_id, client_name, email` for active clients.
- The n8n workflows use the service-role key (bypasses RLS) and are unaffected.

Migration applied: `meeting_picker_view_and_rls`.

## Deploy

It's a single static file. Host anywhere (Netlify, GitHub Pages, Supabase
Storage, an internal share). No build step.

Local preview:

```
python -m http.server 8000
# then open http://localhost:8000/
```

## Config

Edit the top of the `<script>` in `index.html`:

- `SUPABASE_URL` — project URL
- `SUPABASE_ANON` — anon key (publishable; safe given the RLS setup above)
- `TEAMS_NEW` — `https://teams.microsoft.com/l/meeting/new` (opens the Teams app;
  swap the `https://` prefix for `msteams://` to skip the browser chooser and go
  straight to the desktop app, but that breaks if Teams isn't installed)

## Auto-recording

No deep-link (Teams or Outlook) can pre-enable recording. In the Teams
scheduling window / Meeting options there's a **Record and transcribe
automatically** selector (Off / Record and transcribe / Transcribe only) —
Off by default; the VA flips it per meeting (the page reminds them). For
hands-off recording, a **Teams Premium** admin can build a meeting template
with that setting locked On, but a deep-link can't select a template.

## Not in v1 (deliberately)

- **"Latest available slot"** (free/busy via Graph `getSchedule`) — needs a
  server-side app credential, so it's out of the no-backend v1. Fixed default time instead.
- **"Confirm created" logging** — the redirect can't tell whether the VA hit
  Save, so nothing is written back. Would need a separate confirm step + a
  `meetings` table.
