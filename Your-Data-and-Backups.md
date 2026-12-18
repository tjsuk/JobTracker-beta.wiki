# Your data and backups

## Where your data is

Your applications, companies, CVs and documents are kept in the database you chose at the
[first start](First-Start). With the suggested SQLite file, they're in your **data folder**:

- **Windows:** `%APPDATA%\JobTracker` (for example `C:\Users\you\AppData\Roaming\JobTracker`)
- **macOS and Linux:** `~/.config/JobTracker`

It holds `jobtracker.db` (your job data), `jobtracker-accounts.db` (user accounts and logs), your
settings, the `keys` folder that protects saved passwords, and the `logs` folder.

This is **not** in the JobTracker program folder, so you can delete or replace the program folder
and your data stays. **Settings** shows the exact paths on your computer.

**Nothing is sent to the author.** JobTracker only contacts a job site when you import from it, and
an online AI only if you set one up.

## Backing up

It's a beta, so back up now and then:

- **Easiest (any database):** **Settings → Database → ⬇ Download a backup**. It downloads one
  `.zip` with all the job data: applications, companies, interviews, offers, CVs, documents, emails
  and notes. (Sign-in accounts are kept separately and aren't in it.)
- **A SQLite file, with the accounts too:** **Settings → Database → Delete this database… → ⬇
  Download a backup copy first** downloads a zip with both database files. **Nothing is deleted**
  unless you then type `DATABASE` and confirm. **Cancel** closes it.
- **Or:** stop JobTracker and copy the whole data folder somewhere safe.
- **On a database server:** use the server's own backup tools on **both** databases (`JobTracker`
  and `JobTracker_Accounts`).

Keep your own copies of your CV files too.

## Importing a backup

**Settings → Database → Import a backup** takes a backup `.zip` (either kind above) or a JobTracker
`.db` file, from this or any other computer, and from any kind of database. It shows what the
backup holds before anything changes:

- **If your database is empty,** click **Import** and the backup is imported as it is.
- **If your database already has data,** click **Append to my existing data**. The backup's records
  are added alongside yours. Nothing of yours is changed or deleted, and anything already there
  (the same company, application, document or CV) is skipped, so nothing is duplicated.
- **Cancel** leaves everything as it was.

If anything goes wrong part-way, nothing is imported.

## Moving to SQL Server, PostgreSQL or MySQL

Set up the server, then use **Settings → Database → Move my data to another database…**. It shows
what will be moved, copies everything in one go (undone completely if anything fails), checks every
table, and moves the user accounts into their own database on the server. It never writes into a
database that already has data, and your SQLite file is left as it was, as a backup.

## Starting again with an empty database

**Settings → Database → Delete this database…** shows what will be lost, offers the backup, and
deletes the SQLite files only once you type `DATABASE` in capitals. It can't be undone. Databases on
a server are never deleted by JobTracker; use the server's own tools.

## Removing JobTracker

1. If you installed Local AI (Ollama) from Settings, remove it first: **Settings → AI assistant →
   Local AI (Ollama) → Remove…**.
2. Stop JobTracker and delete its program folder.
3. To remove your data as well, delete the data folder above.
