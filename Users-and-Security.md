# Users and security

Everyone signs in, and **each person sees only their own job search**. Administrators manage
accounts and settings, but can't see anyone else's applications or CVs.

## Signing in

Sign in with your email address and password. Tick **Keep me signed in on this computer for 14
days** only on your own computer. Otherwise you're signed out when you close the browser, or after
8 hours without using JobTracker. To sign out: **👤 your name → Sign out**.

- After **5 wrong passwords** in a row, the account is **locked for 15 minutes**. An administrator
  can unlock it sooner.
- Passwords must be at least 12 characters. The 10,000 most common passwords are refused, also with
  numbers, symbols or look-alike letters added.

## My account

**👤 your name → My account**:

- **Change password.** Every other browser signed in to your account is signed out.
- **Two-step sign-in (recommended).** Signing in then needs your password **and** a 6-digit code
  from an authenticator app (Microsoft Authenticator, Google Authenticator, Authy, or your password
  manager). You get **10 recovery codes**: save them somewhere safe. Each one lets you sign in once
  without your phone.
- **Sign out everywhere** signs your account out on every computer and browser.

## Your sign-ins

**👤 your name → Your sign-ins** lists when you signed in and out (date and time), how each sign-in
ended, where from and with which browser. Your current browser is marked **This browser**. If you
see a sign-in you don't recognise, click **Sign out** next to it and change your password.

## For administrators

### Users

**👤 your name → Users**:

- **Add someone:** their email address and name. JobTracker makes a **one-time password link**
  (it works once, within 24 hours). Give it to them privately, or tick **Email them the link** if
  [email is set up](Email-Setup). People can't sign themselves up.
- **Password link** (forgotten password), **Unlock**, **Turn off two-step** (lost phone),
  **Make admin / Remove admin**, **Disable / Enable**.
- **Delete…** deletes the account and everything that person saved. Type `DELETE` to confirm.
- **Everyone must use two-step sign-in:** turn yours on first.

### Activity log

**👤 your name → Activity log** has one line per sign-in: who, when they signed in and out, how
long, how it ended (signed out, timed out, ended by an administrator, password changed…), the
sign-in method, and where from. **End session** signs that browser out within 30 seconds. Each
sign-in has its own ID in the sign-in cookie, checked on every request, so a session that has
ended can't be used again, even with a copied cookie.

### Security log

**👤 your name → Security log** lists sign-ins, failed attempts, lockouts, password and two-step
changes, and every change an administrator made to an account. Passwords and codes are never
recorded.

### Error log

When something goes wrong, people see **"Something went wrong"** with a reference such as
`E-7K2Q9XDM`. **👤 your name → Error log** (a red number shows how many are waiting) lists each
error with when, who, which page and the technical details. Search for the reference someone quotes
to you, and **Mark as dealt with** when it's sorted. Errors are also written to a monthly file in
the data folder's `logs` folder. With email set up, administrators can get an email about new errors
(at most one every 30 minutes).

### Forgotten administrator password

Another administrator can make you a **Password link**, or use **Forgotten your password?** if email
is set up. If you're the only administrator, open a terminal in the JobTracker program folder and
run (with your own email address):

- **Windows:** `.\JobTracker.exe --password-link alex@example.org`
- **macOS and Linux:** `./JobTracker --password-link alex@example.org`

It prints a one-time link (valid for 24 hours) and unlocks the account.

## Accounts are kept apart

Accounts, password hashes (never the passwords themselves), two-step keys and the logs are kept in
a **separate accounts database**, never with your job data: `jobtracker-accounts.db` beside the
SQLite file, or `JobTracker_Accounts` on a database server. Back up both.

## Using JobTracker from other computers

JobTracker only answers on the computer it runs on. To let people use it from their own computers,
it must be reached over **HTTPS**, so passwords are never sent unencrypted: JobTracker refuses plain
HTTP from other computers. Put it behind a web server that provides HTTPS (such as IIS, nginx or
Caddy). This needs some IT knowledge; if you're unsure, use JobTracker on one computer.
