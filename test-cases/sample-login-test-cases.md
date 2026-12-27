# Sample Test Cases — Login

> Portfolio sample. Written against a generic login feature, not a real product.

**Preconditions:** A registered user account exists. The app is installed / the site is open on the login screen.

| ID | Title | Steps | Expected result | Priority |
|---|---|---|---|---|
| TC-LOGIN-01 | Successful login with valid credentials | 1. Enter a valid email. 2. Enter the correct password. 3. Tap **Log in**. | The user is signed in and lands on the home screen. | High |
| TC-LOGIN-02 | Login with an incorrect password | 1. Enter a valid email. 2. Enter an incorrect password. 3. Tap **Log in**. | An error explains the credentials are incorrect; the user stays on the login screen. | High |
| TC-LOGIN-03 | Login with empty fields | 1. Leave email and password empty. 2. Tap **Log in**. | Validation messages appear for both fields; no request is sent. | Medium |
| TC-LOGIN-04 | Login with an invalid email format | 1. Enter `user@`. 2. Enter any password. 3. Tap **Log in**. | A validation message asks for a valid email address. | Medium |
| TC-LOGIN-05 | Password visibility toggle | 1. Enter a password. 2. Tap the show/hide icon. | The password becomes visible, then hidden again on the second tap. | Low |
| TC-LOGIN-06 | Session persists after app restart | 1. Log in successfully. 2. Fully close the app. 3. Reopen the app. | The user remains signed in (if "remember me" behaviour is expected). | Medium |
| TC-LOGIN-07 | Logout returns to login screen | 1. Log in. 2. Open profile/settings. 3. Tap **Log out** and confirm. | The session ends and the login screen is shown; protected screens are no longer reachable via Back. | High |

## Notes

- Negative cases (TC-LOGIN-02…04) check both the message wording and that no partial session is created.
- Each case is independent and can be executed in any order.
