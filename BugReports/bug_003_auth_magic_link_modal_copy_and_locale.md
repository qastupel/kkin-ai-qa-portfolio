# BUG-003: `[Auth / Magic Link]` Modal displays hardcoded desktop-inaccurate English copy ("Open the link on this phone.") mixed with Russian UI

* **Bug ID:** BUG-003

* **Jira Ticket:** `KQ-3`

* **Module / Component:** Authorization & Registration

* **Priority:** Lowest

* **Related Test Case:** `TC-AUTH-03`

* **Environment:** macOS 27.0.1 (26A434), Google Chrome ver. 157.0.8103.38, `https://kkin.ai` (Guest Mode)

## Description

When opening the Magic Link ("Sign-in link") authentication modal on `https://kkin.ai` from a desktop browser with the Russian (`RU`) locale active, the subtitle text reads `"Works without Google. Open the link on this phone."`. This copy is hardcoded in English despite the Russian UI, references a mobile phone on a desktop environment, and instructs the user to open a link before any email link has been requested or sent.

## Preconditions

1. User is on `https://kkin.ai` on a desktop browser in Guest Mode.

2. Interface language is set to Russian (`RU`).

## Steps to Reproduce

1. Click the primary CTA button (e.g., **Создать память** / **Create a Memory**) to open the Auth modal.

2. Select the Magic Link option (**Ссылка на вход** / **Email me a login link**).

3. Inspect the modal header, subtitle copy, and button labels.

## Expected Result

* All text elements in the modal are translated into the selected locale (`RU`).

* The helper text accurately reflects the current step on any device (e.g., instructing the user to enter their email to receive a sign-in link on the current device/browser).

## Actual Result

* The modal mixes Russian (`Ссылка на вход`) and untranslated English (`Works without Google. Open the link on this phone.`, `Optional — helps family recognize you`, `Back`).

* The subtitle inaccurately assumes a mobile phone (`this phone`) on desktop and tells the user to open a link before submitting their email address.

## Attachments / Evidence

* Magic Link modal screenshot showing mixed Russian/English UI and the `"Open the link on this phone."` copy:
  ![Magic Link Modal Copy and Locale](./attachments/BUG-003_Magic_Link.png)

* Jira Issue Evidence (`KQ-3`):
  ![Jira KQ-3](./attachments/BUG-003_jira.png)