# Installing and starting

The downloads include everything JobTracker needs, so there's nothing else to install.

## Which download?

Open the **[Releases](https://github.com/tjsuk/JobTracker-beta/releases)** page and, under the
newest release, open **Assets**:

| Your computer | Download |
|---|---|
| **Windows** 10 or 11 (64-bit) | `JobTracker-1.0.0-beta.2.1.1-win-x64.zip` |
| **Mac with Apple silicon** (M1 or later), macOS 12 or later | `JobTracker-1.0.0-beta.2.1.1-osx-arm64.tar.gz` |
| **Mac with Intel**, macOS 12 or later | `JobTracker-1.0.0-beta.2.1.1-osx-x64.tar.gz` |
| **Linux** (64-bit, e.g. Ubuntu 22.04 or later) | `JobTracker-1.0.0-beta.2.1.1-linux-x64.tar.gz` |

Not sure which Mac you have? Apple menu → **About This Mac**. "Chip: Apple M…" means Apple silicon;
"Processor: Intel" means Intel.

Ignore the **Source code** links that GitHub adds to every release: they only contain the README
and licence. To check your download arrived intact, see **Check your download** in the release
notes on the Releases page.

## Windows

1. Right-click the downloaded `.zip` → **Extract All…**, and choose a folder you'll keep, for
   example `Documents\JobTracker`.
2. Open that folder, then the `JobTracker-1.0.0-beta.2.1.1-win-x64` folder inside it, and double-click
   **Start JobTracker**.
3. Windows may say **"Windows protected your PC"**, because this beta isn't signed yet. Click
   **More info** → **Run anyway**. It only asks once.
4. A small JobTracker window opens (minimised) and your browser opens JobTracker.

**Closing that JobTracker window stops JobTracker.** Leave it open (minimised) while you use it.

## macOS

1. Double-click the downloaded `.tar.gz`. It unpacks into a folder. Move the folder somewhere you'll
   keep it, for example your Documents folder.
2. macOS blocks programs from developers it doesn't know, and this beta isn't signed yet. To allow
   it, open **Terminal** and type `xattr -dr com.apple.quarantine ` (with a space at the end). Then
   drag the JobTracker folder onto the Terminal window to fill in its location, and press Return.
   For example:

   ```bash
   xattr -dr com.apple.quarantine ~/Documents/JobTracker-1.0.0-beta.2.1.1-osx-arm64
   ```

   Or: double-click **Start JobTracker.command**, click **Done** at the warning, then go to
   **System Settings → Privacy & Security** and click **Open Anyway**. You may need to do this for
   JobTracker itself too.
3. Double-click **Start JobTracker.command**. A Terminal window opens, then your browser.

**Closing that Terminal window (or pressing Ctrl+C in it) stops JobTracker.**

## Linux

The download unpacks into a folder called `JobTracker-1.0.0-beta.2.1.1-linux-x64`. From the folder you
downloaded it to (usually `~/Downloads`):

```bash
tar -xzf JobTracker-1.0.0-beta.2.1.1-linux-x64.tar.gz -C ~
~/JobTracker-1.0.0-beta.2.1.1-linux-x64/start-jobtracker.sh
```

Your browser opens JobTracker. Press **Ctrl+C** in the terminal to stop it.

## The address JobTracker opens at

JobTracker opens in your web browser at [http://localhost:5080](http://localhost:5080). If another
program is already using port 5080, JobTracker picks the next free port (5081 and so on), remembers
it, and opens that address instead. Bookmark the address your browser shows.

### Seeing which port is in use

- **Settings → About → Address**, for example `http://localhost:5081 (port 5081)`, says why if it
  moved off a busy port;
- the bottom of every page shows it, for example `JobTracker v1.0 beta 2.1.1 · port 5081`;
- JobTracker's window (or Terminal) shows `JobTracker is running at http://localhost:5081` when it
  starts. On Windows, the minimised JobTracker window's title shows the address too.

### Choosing the port

- **Every time:** an administrator can type a port under **Settings → About → Port** and click
  **Save port**. It's used from the next start: close JobTracker and start it again. **Use the
  default (5080)** goes back.
- **Just this once:** start it with `--port`, for example `./start-jobtracker.sh --port 5081` on
  Linux, or in Command Prompt on Windows, from the JobTracker folder: `"Start JobTracker.cmd" --port 5081`.

Choose a number from 1024 to 65535. If the port you chose is busy, JobTracker still moves to the next
free one. The **Send to JobTracker** bookmark contains the address, so drag it to your bookmarks bar
again after the port changes.

JobTracker only answers on the computer it runs on. To use it from other computers, see
[Users and security](Users-and-Security#using-jobtracker-from-other-computers).

## Updating to a new beta

Stop JobTracker, delete (or keep) the old program folder, unpack the new download and start it.
Your data is kept separately (see [Your data and backups](Your-Data-and-Backups)), so it's picked up
automatically.

Next: [First start](First-Start).
