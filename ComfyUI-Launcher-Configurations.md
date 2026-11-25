# Configurations

Changes are saved as you make them. If you change a setting that needs a restart while the server runs, the launcher
says so under the name.

| Field | Meaning |
| --- | --- |
| WSL distro | The distro ComfyUI lives in. "Default distro" is what plain `wsl` opens. |
| ComfyUI folder | The Linux path of the folder that holds `main.py`, for example `~/ComfyUI`. |
| Python | A path inside the ComfyUI folder (`venv/bin/python`), a full path, or a command name. An `activate` script next to it is run first. |
| Port, Listen on | `--port` and `--listen`. |
| Linux user | Leave empty for the distro's default user. |
| Open the browser when the server is ready | Opens the page once the server accepts connections. |
| Open the RulZFlow page instead of ComfyUI's | See below. |
| GPUs | Selected GPUs, all GPUs, or CPU only. With several cards, choose the primary one. |
| ComfyUI options | Tick an option to pass it. Options with a value have a field next to them. |
| Environment | Names and values, applied from top to bottom. `$NAME` is replaced by bash. |
| Commands to run first | Bash lines run in the ComfyUI folder after the environment is set. |
| Extra arguments | Added at the end of the command. |

The **Command** box shows what will run.

## The RulZFlow page

With **Open the RulZFlow page instead of ComfyUI's** ticked, the launcher opens `<server address>/rulzflow/`:

- both when the server becomes ready and from **Open in browser**;
- for this configuration only: another one can open the normal page;
- at once, also for a server that is already running. No restart is needed.

It needs the RulZFlow extension on that ComfyUI. The launcher asks the server first. If RulZFlow is not installed
there, or its page files are missing, the normal ComfyUI page opens and the status bar says why. The normal page is
always at the server's plain address.

## Starting several

Tick the configurations and click **Start checked**. The pause between two starts is in **Preferences**.
