# Sign-in setup (Google Apps Script)

Accounts live in a Google Sheet that **you** own. A small Apps Script (`apps-script/Code.gs`) handles sign-up, the
verification email, login, roles and the admin API. `start_server.py` then refuses to serve the app or the Python
runtime to anyone without a valid session. Takes about 10 minutes, once.

## 1. Create the Sheet and paste the script
1. In Google Drive create a new **Google Sheet** (name it e.g. *Code Playground users*). Keep it private: anyone who can edit it can edit accounts.
2. In the Sheet: **Extensions → Apps Script**.
3. Delete the sample code and paste the whole of `apps-script/Code.gs`.
4. Left side **Project Settings (⚙) → tick "Show appsscript.json manifest file in editor"**, open `appsscript.json` in the editor and replace its contents with `apps-script/appsscript.json` (sets the IST time zone and the two permissions it needs: Sheets and sending mail).
5. Save (💾).

## 2. Run `setup` once
1. In the editor's function menu choose **`setup`** and press **Run**.
2. Google asks for permission. It will say *"Google hasn't verified this app"*: that is expected for your own script. Click **Advanced → Go to … (unsafe) → Allow**.
3. This creates the `Users`, `Sessions` and `Audit` tabs and a secret key.

## 3. Script properties
**Project Settings → Script properties → Add script property**

| Property | Value | Required |
|---|---|---|
| `ADMIN_EMAILS` | your email(s), comma separated, e.g. `you@gmail.com, colleague@school.in` | **yes** |
| `APP_URL` | the full address of **`login.html`** (not `index.html`), e.g. `http://localhost:8000/login.html` or `https://your-site.example/login.html`. **Required for password reset** (the emailed reset link points here) and used for the "Sign in now" link on the verification page | **yes** |
| `APP_NAME` | name shown in emails (default *Code Playground*) | no |
| `SESSION_HOURS` | how long a sign-in lasts (default 12, max 168) | no |
| `WEBAPP_URL` | only if verification links point at the wrong address (see Troubleshooting) | no |

Only addresses listed in `ADMIN_EMAILS` can become administrators, and **they still have to sign up and verify their email like everyone else**.

## 4. Deploy as a web app
1. **Deploy → New deployment → ⚙ Select type → Web app**.
2. *Execute as:* **Me**. *Who has access:* **Anyone** (the browser must be able to call it; every action is protected by passwords/sessions, not by Google login).
3. **Deploy**, then copy the **Web app URL** (ends in `/exec`).
4. Check it: open `<that URL>?action=ping` in a browser. You should see `{"ok":true,"service":"codeplay-auth"}`.

> **Whenever you change `Code.gs`** you must publish it: *Deploy → Manage deployments → ✏ Edit → Version: New version → Deploy*. (Creating a *new deployment* instead gives a new URL, so update `auth_config.json` and `WEBAPP_URL`.)

## 5. Tell the app where the service is
Edit `auth_config.json`:
```json
{ "auth_url": "https://script.google.com/macros/s/XXXXXXXX/exec", "cache_seconds": 120 }
```
Only real `script.google.com/.../exec` addresses are accepted. With the file empty or wrong the app stays **locked** (this is deliberate).

## Hosting online on a normal web host
1. Upload `index.html`, `login.html`, `admin.html` and `auth_config.json` (with your `/exec` URL). `start_server.py` is **not** used there.
2. Set the `APP_URL` script property to the public address of `login.html`, e.g. `https://your-site.example/login.html`. Reset links and the "Sign in now" link on the verification page use it. (An `index.html` address also works for sign-in, but it is wrong for reset links, so use `login.html`.)
3. The `vendor/` folder holds the offline Python runtime (about 137 MB). The **SQL workbench needs nothing from it**. If it is missing or empty, the Python IDE downloads the runtime from the public CDN instead, which needs internet and is slower.
4. Open the site, create the admin account (below), verify, sign in.

**Verification is by link, not by a code.** The email contains a button/link to click. No OTP or PIN is ever sent. It comes from your own Google account (check spam). After the click, a page saying *Email verified* appears; use its **Sign in now** link, or just open your site and sign in with the password you chose at sign-up.

> On a plain web host only the browser-side gate applies (see *Limits and honest caveats*). That is expected: there is no sign-in server behind a static host.

## Updating from the earlier version of `Code.gs`
Paste the new `Code.gs` over the old one, add the `APP_URL` property, then **Deploy → Manage deployments → ✏ Edit → New version → Deploy**. Your existing accounts stay as they are; the two new columns (`resetHash`, `resetExpiry`) are added to the `Users` tab's header automatically.

> **Updating again?** The newest `Code.gs` adds the `change_password` action. Paste it in and publish a **New version** (Deploy → Manage deployments → ✏ Edit → New version → Deploy), as above.

## 6. First run
1. `python3 start_server.py` (or `start_server.bat`). The console says *Sign-in is REQUIRED*.
2. On the sign-in page choose **Create account** using an address from `ADMIN_EMAILS`.
3. Open the email (check spam), click **Verify my email**, then sign in. Open the **👤 account menu** at the top right: it shows **Admin dashboard** for administrators.
4. Everyone else signs up the same way; you can see, disable, promote, resend or delete them in the dashboard.

## Forgot password
- On the sign-in page, **Forgot your password?** asks for the email and sends a link. The link works **once**, expires after **1 hour**, and opens the *Choose a new password* form on your sign-in page (the secret part sits after a `#` in the address, so it is never sent to any server or logged).
- The reply is always the same, whether or not the email has an account, so nobody can use it to find out who is registered. Accounts that were never verified get the verification email again instead; disabled accounts get nothing.
- Changing the password **signs that account out everywhere** (all browsers and devices) and clears any wrong-password lockout. It does not sign the person in automatically.
- Admins can also press **Send reset link** next to an active user in the dashboard.
- The link is built from `APP_URL`. With `http://localhost:8000/login.html` it only opens on the computer that runs `start_server.py`.

## Changing your password while signed in
Signed-in users open the **👤 account menu** (top right) and choose **Change password**. It asks for the current password and the new one (twice). The device you are using stays signed in; **every other device is signed out**. Wrong guesses of the current password count towards the same lockout as the sign-in page (5 wrong tries = 15 minutes), so a stolen session cannot be used to guess it. Any password-reset link that was still outstanding stops working.

## What each role can do
| | not signed up / unverified / disabled | user | admin |
|---|---|---|---|
| Open the app, Python IDE, MySQL Workbench | no | yes | yes |
| Reset own password with the emailed link | verified, not disabled accounts only | yes | yes |
| Change own password (👤 menu → Change password) | no | yes | yes |
| Download the Python runtime files | no | yes | yes |
| Admin dashboard | no | no | yes |
| Disable / enable / delete accounts, promote / demote, resend verification, unlock, send a reset link | no | no | yes (not on their own account) |
| Save packages into the app folder (server) | no | no | yes |

A disabled account is cut off within `cache_seconds` (default 2 minutes) and at the browser's next 5-minute re-check at the latest.

## Limits and honest caveats
- **Strong enforcement needs `start_server.py`.** It will not send the app or the Python runtime to a browser without a valid session. If you instead host the files on a plain static website, only the browser-side gate applies, and a technically skilled person could bypass it by editing the page. Use the server for real protection.
- **Email limits.** Apps Script sends from your Google account: about 100 emails/day on a free Gmail account (about 1,500 on Google Workspace). The dashboard shows how many are left today.
- **Password hashing.** Apps Script has no bcrypt/argon2, so passwords are stored as a per-user salted, iterated SHA-256 hash. Fine for a classroom or small group; not for high-value accounts.
- **Sign-up squatting.** Someone could register another person's email with their own password; the real owner would have to click the link for it to become active, and the account's password never changes after creation. If this matters, delete the account in the dashboard.
- **Reset links go to the email address on file.** Whoever controls that mailbox can reset the password, as on most sites. Keep the mailbox secure; use the dashboard to disable an account you no longer trust.
- **Speed.** Each sign-in talks to Google, so expect 1–3 seconds per login.
- Everything is stored in your Sheet. Do not share the Sheet.

## Troubleshooting
- **Can't sign in after verifying** – read the red message on the sign-in page:
  - *Invalid email or password* – wrong password, or the email differs from the one used at sign-up. Use **Forgot your password?** if unsure.
  - *Please verify your email first* – the link was not clicked, or its page said *Link expired/not valid*. Press **Resend verification email**.
  - *This account has been disabled* – an admin turned it off.
  - *Could not reach the sign-in service* / *unexpected answer* – `auth_url` is wrong, or the deployment is not set to **Anyone**, or you edited `Code.gs` without publishing a **new version**.
- **Admin menu missing after sign-in** – the email you signed up with is not exactly one of the addresses in `ADMIN_EMAILS` (check spelling). Fix the property, then delete that row in the `Users` tab and sign up again.
- **"Sign-in is not set up yet"** – `auth_url` in `auth_config.json` is empty or not a `script.google.com/.../exec` address.
- **"The sign-in service returned an unexpected answer"** – deployment access is not *Anyone*, the web app was not re-published after an edit, or the script threw an error (see **Executions** in the Apps Script sidebar).
- **"Could not reach the sign-in service"** – no internet connection, or the URL is wrong.
- **"Password reset is not set up yet"** – add the `APP_URL` script property (step 3).
- **Verification email does not arrive** – check spam; check the daily quota; the user can press *Resend* on the sign-in page, or you can resend from the dashboard.
- **Verification link opens the wrong address** – set the `WEBAPP_URL` script property to your `/exec` URL.
- **`Authorization is required`** – run `setup` once from the editor and allow the permissions.
