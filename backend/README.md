# Backend source (Google Apps Script)

This folder is the **source of truth** for the LCKDIN backend. The live copy runs in the
Apps Script editor; this folder is what gets pushed to it.

| File | Responsibility |
|---|---|
| `Config.gs` | Constants, `APP_VERSION`, spreadsheet helpers, Settings reader, pricing |
| `Api.gs` | Single entry point `doGet` / `doPost`, action routing, error logging |
| `Visits.gs` | Booking, tap in/out, check-out, input validation |
| `Sheets.gs` | Day tabs, Visit Log, summaries, protections |
| `Staff.gs` | Staff clock in/out, admin and staff PIN checks, PIN throttling |
| `Dashboard.gs` | `getDashboard` totals and lists |
| `appsscript.json` | Manifest: V8 runtime, Asia/Manila, web app runs as deployer, access "anyone" |

## Updating the backend

Do this signed in as the sheet owner, so the deployment and triggers keep running as them.

1. Open the LCKDIN sheet → **Extensions → Apps Script**.
2. Paste the changed file(s) from this folder into the matching file in the editor and save
   (Ctrl+S). Triggers use the saved code right away; the website does not yet.
3. Bump `APP_VERSION` in `Config.gs` (for example `v112` → `v113`).
4. **Deploy → Manage deployments → pencil on the live deployment → Version: New version → Deploy.**
   Keep Execute as **Me** and access **Anyone**. This keeps the same `/exec` link, so the
   website needs no change.
5. Open the `/exec` link with `?action=config` and check `"version"` shows the new value.

Never use **New deployment** for an update: it creates a new link, and the website would keep
using the old one until `API_URL` in `HTML/app.js` and `HTML/staff.js` is changed.

The live deployment ID is the `AKfycb...` string in `API_URL` at the top of `HTML/app.js`
and `HTML/staff.js`. Deploying changes the live site for real customers, so do it outside
peak hours.

`clasp` (command line) also works if someone logs in with the owner account, but it isn't
needed. Never commit `.clasprc.json` if you use it.

## Pricing

Room prices come from the Settings tab, columns I to AF (1 to 24 hours) and AG (Step/hr).
A hidden **Rate Card** tab copies them; `readRateCard` in `Config.gs` reads that tab and
`roomPrice` uses it. Rooms with no Rate Card column fall back to `tierPrice`.
