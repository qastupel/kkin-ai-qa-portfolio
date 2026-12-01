# BUG-002: `[Auth / Registration]` Missing post-submit email check prompt and untranslated English-only flow after confirmation link

* **Bug ID:** BUG-002
* **Jira Ticket:** `KQ-2`
* **Module / Component:** Authorization & Registration
* **Severity:** Minor
* **Priority:** Medium
* **Status:** Open (To Do)
* **Related Test Case:** `TC-AUTH-01`
* **Environment:** macOS 27.0.1 (26A434), Google Chrome ver. 157.0.8103.38, `https://kkin.ai` (Guest Mode)

## Description

When registering via Email (submitting Full Name, Email, and Password) while viewing `https://kkin.ai` in the Russian (`RU`) locale, network responses return `200`, and the confirmation email arrives with a working continuation link. However, the UI displays no confirmation or instruction to check the inbox after submitting the form, and following the link from the email leads into a registration and additional-details flow displayed exclusively in English without a language switcher.

## Preconditions

1. User is on `https://kkin.ai` in Guest Mode with Russian (`RU`) localization active.
2. User has access to a valid email inbox.

## Steps to Reproduce

1. Open the auth modal and select the **Email** registration option.
2. Enter valid **Full Name**, **Email**, and **Password**, then submit the form.
3. Observe the UI state and DevTools `Network` responses after submission.
4. Open the email inbox, locate the confirmation/continuation message, and click the link.
5. Observe the language and available controls on the subsequent registration / additional info screens.

## Expected Result

* After form submission, the UI displays a clear message instructing the user to check their email and follow the confirmation link.
* Subsequent registration and additional information steps respect the user's selected locale (`RU`) or provide a language switcher.

## Actual Result

* Network requests return `200`, but no post-submission prompt informs the user to check their email.
* Clicking the link from the email continues registration, but the follow-up screens render only in English with no option to switch language.

## Attachments / Evidence

* Step 1 of 2 — *Create your personal Memory Kernel* screen rendered only in English without language switcher:
  ![Create your personal Memory Kernel](./attachments/BUG-002_registration.png)
* Step 2 of 2 — *Finish your profile* screen rendered only in English without language switcher:
  ![Finish your profile](./attachments/BUG-002_registration_1.png)
* Jira Issue Evidence (`KQ-2`):
  ![Jira Ticket KQ-2](./attachments/BUG-002_jira.png)