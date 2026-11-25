# Settings and Troubleshooting

## Preferences

- **Theme:** Dark or Light. The button at the bottom left and Ctrl+Shift+L switch it too.
- **Pause between simultaneous starts**, **Wait for a clean stop** and **Log lines kept per instance**.
- **Closing the window keeps the launcher in the tray:** the close button hides the window, and **Exit** in the tray
  menu quits.

## Where things are kept

| Path | Content |
| --- | --- |
| `%APPDATA%\RulZ ComfyUI Launcher\config.json` | Configurations and preferences |
| `%APPDATA%\RulZ ComfyUI Launcher\catalogs.json` | The option lists read from your ComfyUI installs |
| `%APPDATA%\RulZ ComfyUI Launcher\error.log` | Details of unexpected errors, if any happened |

## Good to know

- **Exiting the launcher stops the servers it started.** It asks first while something runs.
- A ComfyUI started somewhere else is never touched. The launcher shows **Port in use (not started here)** and does not
  start a second server on that port. **Open in browser** still works for it.
- GPU numbers in the **Command** box are `nvidia-smi` numbers. They can differ from the number you would type by hand,
  because CUDA sorts cards differently by default.

## Problems

| Problem | What to do |
| --- | --- |
| The normal page opens instead of RulZFlow | Read the status bar. "Not installed" means the extension is missing or ComfyUI was not restarted after installing it; "missing page files" means the extension's built page is not there. |
| RulZFlow opens but the page does not load | The server did not answer within 3 seconds. Check the **Log** tab, then use **Open in browser** again. |
| No GPUs are listed | Install the NVIDIA driver on Windows, so that `nvidia-smi` works. |
| A server fails at start | The **Log** tab has ComfyUI's own message. Check the folder and the Python path. |
| Updating says the app is running | Exit it from its tray icon first. |
