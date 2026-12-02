# BUG-004: `[Auth / Sign In]` Password field displays "Create password" instead of sign-in prompt in Sign In modal

* **Bug ID:** BUG-004

* **Module / Component:** Authorization & Registration

* **Priority:** Low

* **Related Test Case:** `TC-AUTH-04`

* **Environment:** macOS 27.0.1 (26A434), Google Chrome ver. 157.0.8103.38, `https://kkin.ai` (Guest Mode)

## Description

When opening the **Sign In** view to log into an existing account, the email input correctly prompts `Enter your email`, while the password input displays `Create a password`. Because this screen is for signing in rather than creating a new account, `Create a password` is misleading for returning users.

## Preconditions

1. User is on `https://kkin.ai` in Guest Mode.

2. User has an existing registered account.

## Steps to Reproduce

1. Open the authentication modal and switch to **Sign In**.

2. Inspect the placeholders/labels of the **Email** and **Password** inputs.

## Expected Result

* The **Email** field prompts `Enter your email`.

* The **Password** field uses sign-in wording (e.g., `Enter your password` or `Password`), not `Create a password`.

## Actual Result

* The **Email** field shows `Enter your email`, while the **Password** field shows `Create a password` inside the **Sign In** view.

## Attachments / Evidence

* Sign In modal screenshot showing the `"Create a password"` placeholder inside the Password input:
  ![Create a password](./attachments/BUG-004_uncorrect_password_field.png)

* Jira Issue Evidence (`KQ-4`):
  ![Jira KQ-3](./attachments/BUG-004_jira.png)
  