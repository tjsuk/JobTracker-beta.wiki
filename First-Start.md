# First start

The first time you open JobTracker, it asks two things.

## 1. Where to keep your data

The **Database setup** page looks for database servers on your computer (and, if you tick
**Also scan my local network**, on your network).

- **Not sure? Choose the SQLite file.** It needs no database server and keeps everything in one
  file in your data folder. It's right for most people, and it's chosen automatically when no
  server is found. Click **Save and create database** and you're done.
- **Have SQL Server, PostgreSQL or MySQL/MariaDB?** Click the server in the list (or type its
  details), fill in the login, click **Test connection**, then **Save and create database**.
  JobTracker creates the database for you. The password is encrypted before it's saved.

User accounts are always kept in a **separate database** from your job data: a second SQLite file
beside the first (`jobtracker-accounts.db`), or a second database on the server
(`JobTracker_Accounts`). See [Users and security](Users-and-Security#accounts-are-kept-apart).

You can move to a different database later; see
[Your data and backups](Your-Data-and-Backups#moving-to-sql-server-postgresql-or-mysql).

## 2. The administrator's account

Next, create **your administrator account**: your name, your email address (you sign in with it)
and a password of **at least 12 characters**. Three or four random words work well, for example
`violet tractor harbour 42`, or let your password manager make one. Common passwords are refused.

You're signed in straight away. Until this account exists, JobTracker only accepts connections
from the computer it runs on, so nobody else on your network can create it first.

## What next?

- Turn on **two-step sign-in**: **👤 your name → My account** (see
  [Users and security](Users-and-Security)).
- Import your CV: **CVs & documents → Resumes (CVs) → Import your CV** (see [CVs and ATS checks](CVs-and-ATS-Checks)).
- Add your first job: **+ Import job** (see [Importing jobs](Importing-Jobs)).

## Finding your way around

The bar at the top of every page has **Dashboard**, **Applications ▾**, **Find jobs**,
**CVs & documents ▾**, **Reports** and **Settings**. The two with ▾ open a menu:

- **Applications:** All applications, Offers, Companies, Import a job and Add a job by hand.
- **CVs & documents:** Resumes (CVs), and Documents and cover letters.

The menu you're in is highlighted. On a narrow window the bar folds into the ☰ button.

**⏻ Close** (administrators only) stops JobTracker. It asks *"Are you sure?"* first, because it
closes JobTracker for everyone using it and anything unsaved is lost. To use JobTracker again, open
the JobTracker icon.

The bar's buttons:

- **+ Import job** and **+ Add manually**: the quickest ways to add a job from anywhere.
- **☀️/🌙**: light or dark mode. **Aa**: display and accessibility options.
- **👤 your name**: your account, your sign-ins, sign out, and (for administrators) Users and the
  logs.

The **dashboard** shows your totals, a coloured badge for each status, with the stages in progress on one line
and the outcomes (Accepted, Rejected, Withdrawn, Ghosted) on the next (click one to see those
applications), follow-ups due in the next 7 days (with how soon each one is, overdue ones in red, and **✓ Done** to
mark one as done), and
your latest activity.
