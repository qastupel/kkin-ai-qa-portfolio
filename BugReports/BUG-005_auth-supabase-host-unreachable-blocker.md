# BUG-005: [Auth / Backend] Authentication completely blocked due to unreachable Supabase host (`uipeqdxdkdeiewmnblbi.supabase.co`) and 500 errors on `/api/analytics/events`

- **Bug ID:** BUG-005
- **Jira Ticket:** KQ-5
- **Module / Component:** Authorization & Registration / Dashboard & Kernels
- **Priority:** Highest (Blocker)
- **Related Test Case:** TC-AUTH-02, TC-CORE-01 – TC-CORE-05
- **Environment:** macOS 27.0.1 (26A434), Google ver.157.0.8103.38 (`https://kkin.ai`)

---

## Description

Attempting to authenticate on `https://kkin.ai` via Google OAuth initiates a redirect to `https://uipeqdxdkdeiewmnblbi.supabase.co/auth/v1/authorize?provider=google&redirect_to=https%3A%2F%2Fkkin.ai%2Fauth%2Fcallback` (confirmed via `[AuthModal]` console logs), which fails to load with a browser DNS/host error (*"This site can't be reached / Check if there is a typo in uipeqdxdkdeiewmnblbi.supabase.co"*).

Because the backend Supabase project host is unreachable/decommissioned, user authentication is completely blocked, preventing access to the authenticated **Dashboard & Kernels** module. Additionally, `POST https://kkin.ai/api/analytics/events` repeatedly returns `500 (Internal Server Error)` during user interactions.

---

## Preconditions

1. User is on `https://kkin.ai` in Guest Mode.
2. Internet connection is active and other websites load normally.

---

## Steps to Reproduce

1. Open Chrome DevTools (`Network` tab with `Fetch/XHR` filter and `Console` tab).
2. Click **Create a Memory** (or **Создать память**) to open the **Welcome** Auth modal.
3. Click **Continue with Google** (or attempt any Supabase-backed sign-in method).
4. Observe the console redirect logs, network requests, and resulting browser navigation.

---

## Expected Result

- `[AuthModal]` redirects to a valid, reachable authentication endpoint, completes Google OAuth, and logs the user into `/dashboard`.
- Analytics requests (`POST /api/analytics/events`) return `200 OK` without server errors.

---

## Actual Result

- Console logs `[AuthModal] Redirecting to: https://uipeqdxdkdeiewmnblbi.supabase.co/auth/v1/authorize...`, and navigation fails with a host unreachable error (*"This site can't be reached"*), blocking all login flows and Dashboard testing.
- Multiple `POST https://kkin.ai/api/analytics/events` requests fail with `500 (Internal Server Error)` in DevTools `Network` and `Console`.

---

## Attachments

- **OAuth Redirect & Console Errors (`500` on `/api/analytics/events`):**
  ![Auth Modal Console & Network Errors](./attachments/BUG-005_auth_oauth_console_logs.png)

- **Unreachable Supabase Host Redirect Screen:**
  ![Supabase Host Unreachable Error](./attachments/BUG-005_supabase_host_unreachable.png)

- **Jira Ticket (`KQ-5`):**
  ![Jira Ticket KQ-5](./attachments/BUG-005_jira.png)