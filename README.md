# Cal Bulk Delete

Multi-select and delete Google Calendar events you organize, from desktop or Android (installable web app).
Lists only events where you are the organizer. Deleting cancels them for attendees (toggle to skip emails).

## Setup (one time)
1. Google Cloud Console -> new project -> enable **Google Calendar API**.
2. OAuth consent screen: External, add yourself as a test user.
3. Credentials -> Create **OAuth client ID** -> type **Web application**.
   Authorized JavaScript origins: your hosted URL (e.g. `https://<user>.github.io`) and `http://localhost:8000` for testing.
4. Copy the client ID.

## Run locally
    cd My_Pet_Projects/Cal_Bulk_Delete && python3 -m http.server 8000
Open http://localhost:8000, paste the client ID, Sign in.

## On Android
Host the folder (GitHub Pages / Netlify), open the URL in Chrome, menu -> Add to Home screen.
Add that URL to the OAuth client's authorized origins.

## Notes
- Scope: `calendar.events`. Token stays in memory only; client ID is saved in localStorage.
- Recurring events are expanded (`singleEvents`), so deleting one removes only that day's occurrence; the series stays. They are tagged "repeats (this day only)".
- Shows one day at a time (defaults to today); pick another date and click Load.
- Test on a day with few events first.
