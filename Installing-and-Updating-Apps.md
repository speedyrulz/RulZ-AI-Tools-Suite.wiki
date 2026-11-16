# Installing and Updating Apps

## Browsing

The home page lists the apps: the ones you have installed first, then the others by category (AI Training, Images,
Video, LLM). Each card shows a screenshot, a one-line description, the version and the status: installed, update
available, or running.

- **Filter** with the buttons above the list: **All**, one category, **Installed**, or **Updates** (shown while an
  installed app has a newer release). Each button shows how many apps it lists.
- **Cards or list:** the two buttons at the right end of that row switch between cards and a compact list with one
  row per app, which fits every app on one screen. The launcher remembers the choice.
- **Search** with the box in the top bar (Ctrl+K, Ctrl+F or `/` puts the cursor in it). It looks for every word you
  type in the apps' names, descriptions and highlights, and lists apps whose name matches first. Esc clears it.
- **Coding Agent for Android**, at the right of the banner, shows the QR code that downloads the phone app (see
  [Android App](Coding-Agent-Android-App)).

![The home page as a list](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/docs/screenshots/home-list.png)

Click a card or row for the app's page: its highlights, a screenshot gallery (click for full size, arrow keys to
browse), the full README, version details, requirements and shortcuts.

- A bar at the top stays in view while you scroll. It has **All apps** (also Esc, Alt+Left or the mouse's Back
  button), arrows to the previous and next app, and, once the page's header has scrolled away, the app's name with
  its **Launch**, **Update** or **Install** button. Click the name to jump back to the top.
- **On this page**, in the right column, lists the README's sections and marks the one you are reading. Click a
  section to jump to it, or **Top** to go back up.
- Coming back to the home page puts you where you left it: same filter, same place in the list.

![An app's page](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/docs/screenshots/app-page.png)

## Installing

**Install** asks:

- **Where to put the app.** The default is `%LOCALAPPDATA%\Programs\RulZ AI Tools\<app>` (change the parent folder
  in [Settings](Settings-and-Launcher-Updates)). A folder you pick has to be empty, or not exist yet; a file or a
  whole drive (such as `D:\`) isn't accepted. A path pasted from Explorer's *Copy as path*, with quotes or a trailing
  `\`, is fine. It also can't overlap another app's folder (the same folder, one inside it, or one around it): one
  app's update or uninstall would take the other with it. A path with a `%name%` pair in it, or a folder ending in
  `.rulz-new` or `.rulz-old` (the launcher's own working folders), isn't accepted either.
- **Shortcuts.** Desktop and Start Menu (the Start Menu ones go in a *RulZ AI Tools Suite* folder).
- **Optional parts**, for apps that have them.

![The install dialog](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/docs/screenshots/install-dialog.png)

Progress, download speed and the setup log show on the card and the app's page; the **×** next to the progress bar
cancels. Missing [prerequisites](Prerequisites) are installed first.

If a download receives nothing for 60 seconds, it stops with *nothing arrived for 60 seconds*. Check the connection
and install again: the download carries on from where it stopped. Leftover downloads in the launcher's temp folder
are cleared at startup (unfinished ones after 7 days, so they can still be resumed).

The Desktop and Start Menu shortcut switches on an app's page are locked while that app is installing or updating.

Apps install in one of three ways:

| Kind | What happens |
| --- | --- |
| Portable zip | The latest release's zip is downloaded and unpacked |
| Setup program | The latest release's installer runs silently |
| From source | The repository is downloaded, then its own setup (for example a Python venv) runs |

Some apps download more during setup: [RulZ Image Crawler](Image-Crawler-Installation), for example, fetches its
9.7 GB AI model. If such a download is interrupted, **Repair** (in the ⋯ menu) picks it up where it stopped.

If an app installed from source stops during its setup, its card shows **Finish setup**. That runs the setup again
and then adds what the install still owed: the shortcuts and optional parts (such as llama.cpp) you picked.

Others set up their optional extras from inside the app instead: [RulZ Image Preparer](Image-Preparer-Getting-Started#setting-up-best-quality-ai-mode)
installs its AI parts (about 3 GB) only the first time you pick its AI mode.

## Launching

**Launch** starts the installed app. If *Close the launcher when an app is opened* is on in Settings, the launcher
closes afterwards (it stays open while something is installing).

Some apps have **launch options**: switches under the app's name on its page that change how **Launch** starts it.
RulZ AI Trainer has *Tailscale remote access*, which also serves its WebUI to your own Tailscale devices (see
[Cloud and remote](RulzTrainer-Cloud-and-remote#from-your-phone-or-another-computer-tailscale)). A switch is
remembered and applies the next time you press **Launch**; desktop and Start Menu shortcuts start the app without it.

## Updating

The launcher checks GitHub for newer versions when it starts (if that setting is on) and when you click
**Check for updates** (the circular arrow in the top bar). Answers are cached for 30 minutes so opening the launcher
often doesn't use up GitHub's request limit; the button always asks GitHub again.

When an app has a newer release (or newer commits, for apps installed from source), its card shows **Update**.
Apps installed from source update with `git pull` when Git is installed; without Git, the launcher downloads the
latest source as a zip instead. A portable or setup-program app's update replaces or empties its folder, so it stops
while another app is installed inside that folder: uninstall or move that one first.

### Update all

*New in 1.4.0.* When at least one installed app has an update, the top bar shows **Update all (N)**, where N is the
number of apps that will be updated. One click updates them all:

- **One at a time.** Several setup programs running at once tend to get in each other's way, so each update
  finishes before the next starts. The button shows *Updating…* until the last one is done.
- **A failure doesn't stop the rest.** If an app's update fails, you see its error and the launcher moves on to the
  next app. Each app is tried once per click.
- **Cancelling stops the queue.** Cancelling the update in progress (the **×** on its card) also skips the apps still
  waiting.
- At the end, a message says how many apps were updated, for example *Updated 2 of 3 apps* if one failed.

Apps that still show **Finish setup** aren't included; finish their setup first.

## The ⋯ menu

Each app's page has a **⋯** menu. What it shows depends on whether the app is installed:

- **Open install folder** (installed apps)
- **Repair (run setup again)** for apps installed from source, or **Reinstall** for the others (apps the launcher
  installed itself)
- **Locate an existing install…** (apps that aren't installed): registers a copy you already have (for example a dev
  checkout) by picking its program file
- **Check for updates**: asks GitHub again for this app's latest version
- **View on GitHub**
- **Show last install log**
- **Uninstall…** for apps the launcher installed, or **Remove from launcher…** for installs it found or that you
  located

## Uninstalling

Uninstall moves the app's folder to the Recycle Bin, then removes the shortcuts. Apps with a setup program run their
own uninstaller first. If the files can't be removed (for example because the app is still open), the app and its
shortcuts stay as they were. A folder Windows won't move to the Recycle Bin (one on a network drive, say) can be
deleted by hand; **Uninstall** then only removes the shortcuts and forgets the app. Uninstall also stops while
another app is installed inside the folder: uninstall or move that one first. Installs the launcher found, or that you located, show **Remove from launcher…** instead: they are only forgotten, and
their files are never touched.
