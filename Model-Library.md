# RulZ Model Library

Every AI model file on your PC in one table: checkpoints, LoRAs, VAEs, text encoders and GGUF language models, from
your ComfyUI models folder in WSL, RulZ AI Trainer outputs, the LLM Suite models folder, the Hugging Face cache and
any folder you add. It reads the training details stored in each file, finds duplicates and damaged copies, names
files from Civitai and the Hugging Face cache, and links each LoRA to the RulZ AI Trainer run that made it.

Since 0.2.0 it can also **rename, move and delete** model files. Delete never removes anything at once: files go to
a private holding folder on the same drive, where you can restore them, and are removed for good only when you empty
it or after 30 days. Hugging Face cache files are look-only.

![The library](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/catalog/model-library/screenshots/01-library.png)

## Getting started

1. Install it from the launcher, under **AI Training**.
2. Click **Launch**. A console window opens and the app opens in your browser at `http://localhost:8785`. Closing the
   console stops it.
3. On the first start it finds your model folders by itself and scans them. Each later start rescans; only new or
   changed files are read again.

Needs Python 3.10 or newer, and no GPU. For folders inside WSL the distro needs `python3` (Ubuntu has it).

Outside the launcher, double-click `start-windows.bat` (Windows) or run `./start-linux.sh` (WSL / Ubuntu; it opens
your Windows browser). Options: `--port` (another port), `--host`, `--no-browser` and `--version`. Starting the app a
second time opens the instance that is already running; if another program holds the port, the app takes the next
free one and prints it in the console.

## Folders it scans

Your ComfyUI models folder in WSL, RulZ AI Trainer's outputs, the LLM Suite models folder, the Hugging Face cache and any folder you add.

It lists `.safetensors`, `.sft`, `.gguf`, `.ckpt`, `.pt`, `.pth`, `.bin` and `.onnx` files. Small `.bin`, `.pt` and
`.pth` files (under 1 MB) are skipped: they are configs and optimizer bits, not models.

<details>
<summary>More details</summary>

Found by themselves (see **Settings > Folders to scan**):

| Folder | Where it is found |
| --- | --- |
| ComfyUI models (WSL) | `~/ComfyUI/models` in the distro that holds ComfyUI |
| Hugging Face cache | `~/.cache/huggingface/hub` in WSL and on Windows (or `HF_HOME` / `HF_HUB_CACHE`) |
| RulZ AI Trainer outputs | the `output` folder of the Trainer the launcher installed |
| LLM Suite models | the models folder set in RulZ LLM Suite (`C:\LLM` by default) |

**Detect folders** looks for the default folders again and adds any new ones. **Add folder** adds any other folder:
pick **Windows** or **WSL** as the side, give the path (for a WSL folder a path like `/home/you/models`) and an
optional label. A folder inside one already in the list, or one that contains it, is refused. Switching a folder
off or removing it only changes the app's list; files on disk are never touched.

Folders inside WSL are read by a small helper that runs inside the distro with its own `python3`. That is much
faster than reading them from Windows through `\\wsl.localhost`: about 1 TB of model files is scanned in under a
minute.

</details>

## The Library tab

- **Filter chips** by source folder and kind (LoRA, checkpoint, diffusion model, VAE, text encoder, CLIP vision,
  ControlNet, upscaler, LLM, embedding, other), a **base model** dropdown, and flags (**Damaged?**, **Copies
  differ**, **Hash mismatch**, **Duplicate**), plus **From a RulZ run** for LoRAs linked to a training run and
  **Clear filters**. The search box at the top matches names, base models and paths.
- **The table** lists name, kind, base model, size, source, hash state, run and flags, and sorts on any column.
- **The detail panel** for the selected file shows its path, SHA-256, every training key stored in the file (the
  kohya `ss_*` keys and others), the Civitai match, the Hugging Face repo and the training run with its trigger word.
  It has **Open folder**, **Copy path**, **Hash file** (hash just this one now, shown while it is not hashed) and the **Rename**, **Move** and
  **Delete** buttons.
- **The top bar** has **Rescan** (read the folders again; only new or changed files are read), **Hash all** (it
  becomes **Pause** while hashing), a dark/light theme switch and **Settings**.

## Hashes, duplicates and damaged files

Every file is hashed in the background, so copies of the same model and damaged copies are found.

<details>
<summary>More details</summary>

The app works out each file's SHA-256 in the background (**Hash all** in the top bar, **Pause** to stop for a
while). A hash is remembered until the file's size or modified time changes.

Hashing starts by itself after each scan while **Settings > Hashing and Civitai > Hash new or changed files
automatically after each scan** is on, which it is by default. The first time, that means reading every model file
once: smallest files first, so LoRAs are done early and big checkpoints last. On a large library (around 1 TB) expect
it to run for an hour or so; the app stays usable meanwhile, and later starts only hash new or changed files. In a
test, 208 LoRAs and cache files (87 GB) took about 2 minutes on a fast SSD with part of them still in memory.

- **Duplicates** lists files with the same SHA-256 in more than one place, biggest waste first.
- **Problems** lists:
  - **Damaged?**: a header that cannot be read, or a file shorter than its header says (a cut-off download).
    Hugging Face cache links whose file is missing (an unfinished download) show here too.
  - **Copies differ**: the same file (same name, size and header) in two sources, or in folders of the same name,
    with different bytes. One of the copies may be damaged.
  - **Hash mismatch**: a Hugging Face cache file whose SHA-256 differs from the one the cache stored for it.

Files listed there are only reported, never removed. Some Hugging Face caches store files under a name that is not
their SHA-256; those files are not checked.

</details>

## Rename, move and delete

Rename, move or delete model files, with their side files. Every action first shows what it will do and waits for your OK; nothing is overwritten, and deleted files wait in a holding folder.

<details>
<summary>More details</summary>

Select a file in **Library** and use **Rename**, **Move** or **Delete**. The **Duplicates** tab has **Delete this
copy** on each copy, never on the last one. Every action first shows a plan: every file it touches with its size,
where it goes, warnings, or why it is refused. Nothing happens until you confirm. If the files changed since you
looked, the app shows the new plan and asks again.

- **Side files travel with the model:** a preview image, `.json`, `.yaml`, `.txt`, `.civitai.info` and similar files
  with the model's name go with it. When two models share a name (`x.safetensors` and `x.gguf`), their side files stay
  where they are.
- **Nothing is overwritten:** an action is refused as a whole when any target name already exists.
- **Rename** keeps the extension. ComfyUI workflows that use the old name need the new one, and a LoRA moved out of
  its Trainer job folder keeps its run link only through its hash.
- **Move within one drive** is a plain move. **Move to another drive, or between Windows and WSL,** copies the files,
  reads the copy back and checks it against an independent SHA-256 of the original (hashing it first if needed). Only
  then does the original go to the holding folder. If the copy does not match, the copy is removed and the original
  is kept: that can mean disk or memory damage, and **Hash the original again** lets you retry. A move can be
  cancelled; the half-made copy is removed.
- **Delete** moves the files to the holding folder on the same drive (a hidden `.rulz-model-trash` folder at the top
  of a Windows drive, or in your WSL home folder). It frees no space yet. Drives without file permissions (FAT/exFAT)
  and network paths cannot hold files, so delete is not offered there.

</details>

## The Holding tab

Deleted files wait here until you empty it or 30 days pass (you choose how many), so you can still restore them.

<details>
<summary>More details</summary>

**Holding** lists deleted files and the originals of files moved to another drive: name, original path, size, why it
is there, when it was held and when it will be removed for good.

- **Restore** puts the files back where they were (or under a new name if that name is taken), as long as that folder
  is still one of the app's sources and switched on. Rescan afterwards to list them again.
- **Empty** and **Empty all** remove entries for good, after a confirm that lists every file and the total size.
- **Auto-empty:** at each start, entries older than **Settings > Keep deleted files for N days** (default 30; 0 = keep
  until you empty them; up to 3650) are removed for good. Damaged or incomplete entries are shown with a note and never removed
  automatically.
- Holding folders are private to your Windows account (and to your user in WSL).

</details>

## Civitai and Hugging Face names

**Look up on Civitai** in the detail panel asks civitai.com which model and version the file is. Only the file's
SHA-256 is sent, so the file must be hashed first. **Settings > Hashing and Civitai** can look up every hashed file
automatically (**Look up hashed files on Civitai automatically**; off by default), or once with **Look up all hashed
files on Civitai**. Answers are kept for 30 days.

Files in the Hugging Face cache are named after their repository and file from the cache's own folders. There is no
network lookup for Hugging Face.

## LoRAs and training runs

A LoRA inside a RulZ AI Trainer job folder is linked to that run (job name, date, trigger word from the run's
settings). A copy elsewhere, for example in ComfyUI's `loras` folder, is linked by its SHA-256 once both copies are
hashed. The LoRA files themselves do not carry the run or the trigger word: the Trainer leaves those out of the file
on purpose.

## Settings and data

- Settings, the index and the logs are kept in `%APPDATA%\RulZ-Model-Library` (`settings.json`, `index.sqlite`,
  `app.log`, and `actions.log` with every rename, move, delete, restore and empty), separate from the program. When
  the app runs inside WSL or Linux the folder is `~/.config/rulz-model-library`; set `RULZ_ML_HOME` before starting
  to use another one.
- **WSL distro**: Auto-detect picks the distro that holds ComfyUI, else the default one. The distro is chosen once
  when the app starts: a change in Settings is saved and takes effect after you restart the app, which then clears
  the WSL part of the index and rebuilds it with a scan.
- The app listens on `127.0.0.1` only and refuses requests that name another host or come from another site. To allow
  another host name, set `RULZ_ML_ALLOWED_HOSTS=name1,name2` before starting. `--host 0.0.0.0` makes it listen on
  the network (not recommended: anyone who can reach the port can see your model library).
- **Appearance** in Settings (also the switch in the top bar) chooses the dark or light theme.

## Recent versions

- **0.2.0:** Rename, move and delete. Moves to another drive or between Windows and WSL copy, verify by SHA-256 and
  keep the original in a holding folder. Deleted files go to a private holding folder with Restore and Empty, and are
  removed for good after 30 days (adjustable). Side files travel with the model; nothing is ever overwritten; every
  action shows its plan first. Also fixes from an outside review of 0.1.1: a second detected folder with the same kind
  no longer replaces the first after a restart, settings that fail to save are not kept, and closing the app waits
  for a running scan.

- **0.1.1:** The WSL distro is chosen once at start (a change applies after a restart), so a running scan or hash
  can never mix two distros. A WSL that does not answer no longer leaves the app waiting forever, and a read that
  stops making progress is stopped and reported. Settings are saved more safely.
- **0.1.0:** First version. Scans Windows and WSL folders, reads model headers, hashes in the background, finds
  duplicates and damaged copies, looks files up on Civitai, names Hugging Face cache files and links LoRAs to their
  RulZ AI Trainer run. Read-only: rename, move and delete come next.
