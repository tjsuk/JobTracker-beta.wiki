# Troubleshooting

## Starting

**Windows says "Windows protected your PC".**
This beta isn't signed yet. Click **More info** → **Run anyway**. It only asks once.

**macOS says the app can't be opened, or is from an unidentified developer.**
See the macOS steps in [Installing and starting](Installing-and-Starting#macos).

**The browser says "This site can't be reached" at localhost:5080.**
JobTracker isn't running (check that its window is still open), or it moved to another port because
another program is using 5080. Start JobTracker again: it opens the address it's really on. To go
back to 5080 once the other program has stopped, stop JobTracker, delete `port.json` from the
[data folder](Your-Data-and-Backups#where-your-data-is) and start it again. **Settings → About** and
the bottom of every page show the port JobTracker is on, and an administrator can choose a port
there ([Choosing the port](Installing-and-Starting#choosing-the-port)).

**A different program opens at localhost:5080.**
Another program is using port 5080, so JobTracker moved to a free port such as 5081. Start
JobTracker the usual way, which opens the right address, and update your bookmark.

## Signing in

**I can't sign in.**
Check the email address, and that Caps Lock is off. After 5 wrong tries the account is locked for
15 minutes: wait, or ask an administrator to **Unlock** it. An administrator can also make you a
new **Password link**. If you're the only administrator, see
[Forgotten administrator password](Users-and-Security#forgotten-administrator-password).

**I lost my phone, so I can't get two-step codes.**
On the code page, click **Use one of your recovery codes**. No codes left? An administrator can
**Turn off two-step** for you from **Users**; then sign in and turn it on again.

**"Finish setting up JobTracker".**
The administrator's account hasn't been created yet, and that can only be done on the computer
JobTracker runs on. Open JobTracker there.

**I can't see Settings for the database, AI or email.**
Only administrators see them, because they apply to everyone.

## Errors

**"Something went wrong" with a reference such as E-7K2Q9XDM.**
The error has been logged. Tell your administrator the reference (or include it in a
[bug report](Reporting-Bugs)). Administrators find it in **Error log**.

**"The database could not be reached".**
The database server is switched off or unreachable, or its login changed. Start the server, or
click **Change database settings**. Your data is still there.

## Importing

**Importing from a link says the site blocked the request, or asks to log in.**
LinkedIn and Indeed often block automatic downloads. Use the **Send to JobTracker** bookmark, or
paste the page source (see [Importing jobs](Importing-Jobs)).

**The bookmark does nothing.**
Make sure JobTracker is running, and that you dragged the button to the bookmarks bar (not copied
the page address). If JobTracker's address changed, drag the button again. If a tab says "This site
can't be reached", JobTracker isn't running at the address in the bookmark. If your browser blocked
a new tab, allow pop-ups for that site.

**An import filled in the wrong details, or missed some.**
Correct the fields before saving. Pasting just the description text always works.

## CVs and files

**A CV import puts things in the wrong fields.**
Correct them before saving; nothing is stored until you click Save. Try the Word version rather than
the PDF, or tick **Use AI to read it**.

**"The PDF contains no text".**
It's a scanned image. Import the Word version instead.

**An upload fails.**
Files must be under 50 MB.

## AI and email

**An AI button says there's no API credit, or the allowance is used up.**
Claude and ChatGPT need API credit, which a Claude.ai or ChatGPT subscription doesn't include. Add
credit, or choose another AI in **Settings → AI assistant**. Copilot's free allowance resets daily.

**Local AI is very slow, or fails with a memory error.**
Close other programs, or choose a smaller model such as `llama3.2:3b`. Without a supported graphics
card, Local AI is slow.

**The test email fails.**
See [Email setup](Email-Setup#if-the-test-email-fails).

## Calendar, inbox and backups

**Linking my inbox says the sign-in was refused.**
Use an **app password**, not your normal password: the form says where to make one for your
provider. For Gmail, two-step verification must be on first. Some work Microsoft 365 accounts don't
allow linking at all.

**An employer's email wasn't logged.**
JobTracker only logs a message when it can tell which application it's about. Fill in the
application's **contact email**, or the company's **website** (so its email domain is recognised),
then click **Check now**. Replies from Gmail or other free email addresses are only matched by the
contact email or the company name in the subject. You can always paste an email in yourself.

**My calendar app doesn't show the feed.**
Add it as a **subscription**, not a one-off import, and give it a few hours: calendar apps don't
check often. Google Calendar and Outlook.com can't reach JobTracker on your computer, so use the
**📅 .ics** links instead.

**Importing a backup says the file isn't a JobTracker backup.**
Choose a `.zip` from **Download a backup** (or from **Delete this database… → Download a backup
copy first**), or a JobTracker `.db` file. Nothing was changed.

## Display

**JobTracker is dark (or light) and I didn't choose it.**
The theme follows your computer. Click **☀️/🌙**, or choose **Light** or **Dark** in
**Settings → Display & accessibility**.

**The text looks unusual, or my display choices have disappeared.**
Click **Aa** and choose **Standard**. Choices are kept by each browser, so a different browser or a
private window starts with the standard look.

Still stuck? [Report it](Reporting-Bugs).
