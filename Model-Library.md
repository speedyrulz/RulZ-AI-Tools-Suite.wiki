# RulZ Model Library

Every AI model file on your PC in one table: checkpoints, LoRAs, VAEs, text encoders and GGUF language models, from
your ComfyUI models folder in WSL, RulZ AI Trainer outputs, the LLM Suite models folder, the Hugging Face cache and
any folder you add. It reads the training details stored in each file, finds duplicates and damaged copies, names
files from Civitai and the Hugging Face cache, and links each LoRA to the RulZ AI Trainer run that made it.

**Version 0.1 only reads your files.** It never renames, moves or deletes a model file. Its only file actions are
**Open folder** and **Copy path**. Rename, move and delete are planned for the next version.

![The library](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/catalog/model-library/screenshots/01-library.png)

## Getting started

1. Install it from the launcher, under **AI Training**.
2. Click **Launch**. A console window opens and the app opens in your browser at `http://localhost:8785`. Closing the
   console stops it.
3. On the first start it finds your model folders by itself and scans them. Each later start rescans; only new or
   changed files are read again.

Needs Python 3.10 or newer, and no GPU. For folders inside WSL the distro needs `python3` (Ubuntu has it).

## Folders it scans

Found by themselves (see **Settings > Folders to scan**):

| Folder | Where it is found |
| --- | --- |
| ComfyUI models (WSL) | `~/ComfyUI/models` in the distro that holds ComfyUI |
| Hugging Face cache | `~/.cache/huggingface/hub` in WSL and on Windows (or `HF_HOME` / `HF_HUB_CACHE`) |
| RulZ AI Trainer outputs | the `output` folder of the Trainer the launcher installed |
| LLM Suite models | the models folder set in RulZ LLM Suite (`C:\LLM` by default) |

**Add folder** adds any other folder, on Windows or inside WSL (give a WSL folder as a path like
`/home/you/models`). A folder inside one already in the list, or one that contains it, is refused. Switching a folder
off or removing it only changes the app's list; files on disk are never touched.

Folders inside WSL are read by a small helper that runs inside the distro with its own `python3`. That is much
faster than reading them from Windows through `\\wsl.localhost`: about 1 TB of model files is scanned in under a
minute.

## The Library tab

- **Filter chips** by source folder, kind (LoRA, checkpoint, diffusion model, VAE, text encoder, LLM...), base model
  and flags, plus **From a RulZ run** for LoRAs linked to a training run. The search box matches names, base models
  and paths.
- **The table** lists name, kind, base model, size, source, hash state, run and flags.
- **The detail panel** for the selected file shows its path, SHA-256, every training key stored in the file (the
  kohya `ss_*` keys and others), the Civitai match, the Hugging Face repo and the training run with its trigger word.

## Hashes, duplicates and damaged files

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

## Civitai and Hugging Face names

**Look up on Civitai** in the detail panel asks civitai.com which model and version the file is. Only the file's
SHA-256 is sent. **Settings > Hashing and Civitai** can look up every hashed file automatically; it is off by
default. Answers are kept for 30 days.

Files in the Hugging Face cache are named after their repository and file from the cache's own folders. There is no
network lookup for Hugging Face.

## LoRAs and training runs

A LoRA inside a RulZ AI Trainer job folder is linked to that run (job name, date, trigger word from the run's
settings). A copy elsewhere, for example in ComfyUI's `loras` folder, is linked by its SHA-256 once both copies are
hashed. The LoRA files themselves do not carry the run or the trigger word: the Trainer leaves those out of the file
on purpose.

## Settings and data

- Settings, the index and the log are kept in `%APPDATA%\RulZ-Model-Library` (`settings.json`, `index.sqlite`,
  `app.log`), separate from the program.
- **WSL distro**: Auto-detect picks the distro that holds ComfyUI, else the default one. The distro is chosen once
  when the app starts: a change in Settings is saved and takes effect after you restart the app, which then clears
  the WSL part of the index and rebuilds it with a scan.
- The app listens on `127.0.0.1` only and refuses requests that name another host.

## Recent versions

- **0.1.1:** The WSL distro is chosen once at start (a change applies after a restart), so a running scan or hash
  can never mix two distros. A WSL that does not answer no longer leaves the app waiting forever, and a read that
  stops making progress is stopped and reported. Settings are saved more safely.
- **0.1.0:** First version. Scans Windows and WSL folders, reads model headers, hashes in the background, finds
  duplicates and damaged copies, looks files up on Civitai, names Hugging Face cache files and links LoRAs to their
  RulZ AI Trainer run. Read-only: rename, move and delete come next.
