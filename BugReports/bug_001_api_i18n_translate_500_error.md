# BUG-001: `[Landing / i18n]` `POST /api/i18n/translate` returns 500 Internal Server Error on initial page load with RU locale

* **Bug ID:** BUG-001
* **Jira Ticket:** `KQ-1`
* **Module / Component:** Landing Page / Localization (`i18n`)
* **Priority:** High
* **Related Test Case:** `TC-LAND-01`
* **Environment:** macOS 27.0.1 (26A434), Google Chrome ver. 157.0.8103.38, `https://kkin.ai` (Guest Mode, clean cache & cookies)

## Description

When opening `https://kkin.ai` with a clean browser state (cleared cache and cookies) and Russian (`RU`) locale active, the client sends `POST` requests to the auto-translation endpoint `/api/i18n/translate`, which fails with `500 Internal Server Error`. Additionally, internal developer hints regarding `.env.local` configuration are exposed in the browser console.

## Preconditions

1. User is not authenticated (Guest Mode).
2. Browser cookies and site cache for `kkin.ai` are cleared.
3. Browser locale triggers Russian (`RU`) localization on load.

## Steps to Reproduce

1. Clear browser cookies and cache.
2. Open Chrome DevTools (`Console` and `Network` tabs).
3. Navigate to `https://kkin.ai`.
4. Observe the DevTools `Console` output and `Network` request statuses.

## Expected Result

* The landing page loads with `HTTP 200` responses across required endpoints.
* Localization (`RU`) applies properly without server errors (`500`).
* No `403 User Rate Limit Exceeded` errors or internal server configuration hints appear in the browser console.

## Actual Result

* The server responds with `500 (Internal Server Error)` on `POST https://kkin.ai/api/i18n/translate` (triggered twice).
* The browser console logs `[i18n] Auto-translate failed, using English fallback: Google Translate API error (403): User Rate Limit Exceeded`.
* The console exposes an internal configuration hint: `[i18n] Fix: add GOOGLE_TRANSLATE_API_KEY to .env.local, restart npm run dev, or check GET /api/i18n/status`.

## Attachments / Evidence

* DevTools Console screenshot showing `POST /api/i18n/translate 500` and `403 User Rate Limit Exceeded` errors:
  ![DevTools Console Error](./attachments/BUG-001_console.png)
* Jira Issue Evidence (`KQ-1`):
  ![Jira Bug Report KQ-1](./attachments/BUG-001_jira.png)