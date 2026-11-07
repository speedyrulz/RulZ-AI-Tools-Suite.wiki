# Settings and Launcher Updates

Open Settings with the gear button in the top bar.

| Setting | What it does | Default |
| --- | --- | --- |
| Appearance | Dark or light. Also switchable with the sun/moon button in the top bar | Chosen on first launch (dark) |
| Default install folder | Each app gets its own folder inside it. You can still pick another place when installing | `%LOCALAPPDATA%\Programs\RulZ AI Tools` |
| Check for updates when the launcher starts | Checks for a newer launcher and newer app versions at startup | On |
| Close the launcher when an app is opened | Closes the launcher after **Launch** starts an app | Off |
| Show the latest README from GitHub | Falls back to the copy shipped with the launcher when offline | On |

Settings and the list of installed apps are stored in `%APPDATA%\RulZ AI Tools Suite`.

## Launcher updates

At startup (if the update check is on) the launcher checks its own latest GitHub release and asks whether to update:

- **Update now** downloads the new installer, closes the launcher, installs over the current copy and reopens it.
  The update is logged in `self-update.log` in the settings folder.
- **Skip this version** stops asking about that version. Clicking **Check for updates** in the top bar offers it
  again.

## Release history

| Version | What changed |
| --- | --- |
| 1.10.0 | Added [RulZ Huggingface Manager](HF-Manager) |
| 1.9.1 | RulZ Image Grid's description covers its 1.1 update, and its Export screenshot no longer shows blank label bands |
| 1.9.0 | Added [RulZ Image Grid](Image-Grid) |
| 1.8.1 | The GPU check needs NVIDIA driver 580 or newer and an RTX 20-series card or newer (the apps' CUDA 13 builds); downloads resume after a break and are checked against the release's checksums; the window opens faster; closing during an install asks first; a failed update check keeps the versions it knew; RulzTrainer updates no longer download PyTorch again when it's already installed |
| 1.7.2 | RulZ Image Preparer's description mentions its new [Shadow areas](Image-Preparer-Shadow-Areas) |
| 1.7.1 | RulZ Image Preparer's description mentions its new [Auto crop](Image-Preparer-Auto-Crop) |
| 1.7.0 | Added [RulZ Image Preparer](Image-Preparer) |
| 1.6.0 | Added [RulZ Image Crawler](Image-Crawler) |
| 1.5.0 | Apps install and update from the suite repository, where all their source, releases and guides now live; apps installed from source switch over on their next update |
| 1.4.0 | **Update all** button updates every installed app with a newer release, one at a time |
| 1.3.0 | Added RulZ Coding Agent |
| 1.2.1 | Fixed launcher self-update; GitHub answers cached for 30 minutes |
| 1.2.0 | The launcher offers its own updates at startup; optional close on launch |
| 1.1.0 | Light mode, chosen on first launch |

Full notes for each version are on the [Releases page](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/releases).
