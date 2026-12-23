# Task 1 - Session Cookie Manipulation

**Target:** https://the-internet.herokuapp.com/login (public practice site)
**Cookie:** `rack.session`

## Steps and results

1. Opened the login page and entered the demo credentials shown on the page.

![Login page](screenshots/1_login_page.jpg)

2. Clicked Login. The Secure Area opened.

![Login success](screenshots/2_login_success.jpg)

3. Opened Cookie-Editor, changed the `rack.session` value to `123456789` and saved it.

![Cookie modified](screenshots/3_cookie_modified.jpg)

4. Refreshed the page. The site showed: "You must login to view the secure area!"

![Login required](screenshots/4_login_required.jpg)

5. On opening Cookie-Editor again, the value `123456789` had been replaced by a different value.

## Explanation

A session cookie is how the server recognises a logged-in user. The fake value
did not match a valid session, so the server did not treat the browser as logged in.
HTTP response headers were not captured, so how the new cookie value was set is not confirmed.

## Protection

- Sign or encrypt session data, or keep it on the server and send only a random ID.
- Set the `HttpOnly`, `Secure` and `SameSite` cookie flags and use HTTPS.
- Expire sessions and replace the session ID after login.
