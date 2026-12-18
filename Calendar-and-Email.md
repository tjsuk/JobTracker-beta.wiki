# Calendar feed and email inbox

New in v1.0 beta 2.1.1. Both are on **👤 your name (top right) → Calendar & email**, and both are
optional.

## Your calendar feed

A private link that your calendar app **subscribes** to. Your follow-up dates and interviews then
appear in your calendar and stay up to date by themselves.

1. Click **Make my calendar link** and copy the link.
2. Add it to your calendar app **as a subscription** (not a one-off import):
   - **Outlook (Windows):** Add calendar → Subscribe from web.
   - **Apple Calendar:** File → New Calendar Subscription.
   - **Outlook.com / Microsoft 365:** Add calendar → Subscribe from web.
   - **Google Calendar:** Other calendars + → From URL.

Calendar apps check for changes every few hours. Only applications that are still open are in the
feed: when one is rejected, withdrawn, ghosted or accepted, its events leave your calendar.

**Which calendar apps work?** The calendar app has to reach JobTracker to read the link. That works
for apps on the same computer, such as Outlook or Apple Calendar. Google Calendar and Outlook.com
read links from their own servers on the internet, so they can't reach JobTracker on your computer.
For those, use the **📅 .ics** links on each application and interview instead.

**Keep the link private.** Anyone who has it can see these dates. **Make a new link** stops the old
one working, and **Turn off the calendar feed** removes it.

## Linking your email inbox

JobTracker can read your inbox and log employers' replies on the right application for you, so you
don't have to paste them in.

1. Under **Email inbox**, choose your provider: Gmail, Outlook.com / Hotmail, Yahoo, iCloud or
   another (IMAP) provider.
2. Enter your email address and an **app password**. Most providers ask for an app password rather
   than your normal one; the form says where to make it. (Some work Microsoft 365 accounts don't
   allow this. Your IT department can tell you.)
3. Click **Test and link inbox**.

JobTracker then checks every 15 minutes, or when you click **Check now**. The first check looks at
the last 14 days. A message is logged when it's clearly about one of your open applications:

- it's from the application's **contact email**, or from someone who has written to you about it
  before;
- it's from the company's own email domain (taken from the company's **website**; Gmail,
  Outlook.com and other free email don't count);
- or the company's name is in the subject.

Logged messages appear on the application's timeline, and an interview invitation, offer or
rejection is recognised, so JobTracker can suggest the status change.

**JobTracker only reads.** It doesn't mark messages as read, move or delete anything, or send
email. Messages that aren't about your applications are ignored and never stored. The app password
is saved encrypted. **Unlink** removes the link and the password.
