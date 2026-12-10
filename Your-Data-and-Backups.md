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

- **Easiest:** **Settings → Database → Delete this database… → ⬇ Download a backup copy first**.
  It downloads a zip with both database files while JobTracker runs. **Nothing is deleted** unless
  you then type `DATABASE` and confirm. **Cancel** closes it.
- **Or:** stop JobTracker and copy the whole data folder somewhere safe.
- **On a database server:** use the server's own backup tools on **both** databases (`JobTracker`
  and `JobTracker_Accounts`).

Keep your own copies of your CV files too.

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
