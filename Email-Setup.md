# Email setup (optional)

Without email, administrators give people their password links themselves. With email,
JobTracker can send:

- invitations with the password link;
- **Forgotten your password?** links (the link appears on the sign-in page);
- security alerts, such as "your password was changed";
- error reports to administrators (optional).

JobTracker doesn't run a mail server: it sends through an email service you already have. An
administrator sets it up in **Settings → Email**.

## With SendGrid

1. In SendGrid, verify the address you'll send from: **Settings → Sender Authentication**.
2. Create an API key: **Settings → API Keys → Create API Key**, with **Restricted Access** and only
   **Mail Send** turned on. Copy it (SendGrid shows it once).
3. In JobTracker, **Settings → Email**: **SendGrid** is already chosen, which fills in the server
   (`smtp.sendgrid.net`, port 587) and the username (the word `apikey`). Paste the API key, type the
   verified address as **From address**, and check **JobTracker's address for links in emails**.
4. Click **Save**, then **Send test email**.

## Other services

The list also has **Gmail** (needs an *app password*, not your normal password: Google Account →
Security → 2-Step Verification → App passwords), **Microsoft 365 / Outlook** (some organisations
turn this kind of sign-in off), **Brevo**, **Mailgun** and **Amazon SES**. **Other** is for any
other SMTP service.

The password or API key is encrypted before it's saved, and never shown again. **Turn email off**
deletes the settings.

## JobTracker's address for links in emails

This is the address people open JobTracker at, such as `http://localhost:5080`. Password emails
always link there. It's saved by the administrator rather than taken from each request, so nobody
can trick JobTracker into emailing a link to a site of their own.

## If the test email fails

The message says why. For SendGrid: the username must be `apikey`, the password a SendGrid API key
with **Mail Send** permission, and the From address one you've verified. For Gmail, use an app
password. If the server can't be reached, your network or firewall may block outgoing mail on port
587.
