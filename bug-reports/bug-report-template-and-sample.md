# Bug Report Template & Sample

> Portfolio sample. The bug below is illustrative, not from a real project.

## Template

**Title:** [Area] Short, specific summary of the problem

- **Environment:** App version / browser, OS and device, build number
- **Severity / Priority:** e.g. Major / High
- **Preconditions:** State needed before starting
- **Steps to reproduce:** Numbered, minimal steps
- **Actual result:** What happens
- **Expected result:** What should happen, and why (spec, design, or common sense)
- **Attachments:** Screenshot or screen recording, logs if available
- **Reproducibility:** Always / Sometimes (x of y attempts)

## Sample

**Title:** [Login] "Log in" button stays disabled after correcting an invalid email

- **Environment:** Sample app v1.0.0, Android 14, Pixel 8
- **Severity / Priority:** Major / High — blocks sign-in for affected users
- **Preconditions:** User is logged out and on the login screen.
- **Steps to reproduce:**
  1. Enter an invalid email, e.g. `user@`.
  2. Enter any password.
  3. Observe the validation error and the disabled **Log in** button.
  4. Correct the email to a valid address.
- **Actual result:** The validation error disappears, but **Log in** remains disabled until the password field is edited.
- **Expected result:** **Log in** becomes enabled as soon as both fields are valid.
- **Attachments:** Screen recording showing steps 1–4.
- **Reproducibility:** Always (5 of 5 attempts).
