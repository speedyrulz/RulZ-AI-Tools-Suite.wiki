# RulZ Model Merger

Merges image models with ComfyUI: checkpoint with checkpoint, LoRA with LoRA, and LoRA into a checkpoint, with sample
grids at different mixes so you can compare results before you save one.

**Version 0.1 sets up the ComfyUI connection.** Merging and sample grids come in the next versions.

![The Server page](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/catalog/model-merger/screenshots/01-server-dark.png)

## What it does

- **Its own ComfyUI (default):** the app starts a ComfyUI inside WSL from your ComfyUI folder, on a GPU you pick or on
  the CPU. It reads your models but keeps its own output, input and user folders, listens on `127.0.0.1` only, and uses
  the first free port from 8288. Your other ComfyUI servers and their queues are not touched. Closing the app stops it.
- **Or a server you already run:** enter its address. Before the first job the app asks once whether it may put jobs in
  that server's queue. It never clears that queue, cancels other jobs or unloads its models.
- **Checks before starting:** free WSL memory, a free port (checked on Windows and in WSL), which GPUs your other
  ComfyUI servers use, and whether the folders and Python exist. Anything that needs your OK has to be ticked first.
- **GPU picker** with memory and load, a live server log, and a summary of what the server can do (models found, merge
  and save nodes, per-model block merge nodes).

## Getting started

1. Install it from the launcher, under **ComfyUI**.
2. Open the **Server** page. The defaults expect ComfyUI in `~/ComfyUI` of the `Ubuntu-24.04` distro, with its Python in
   `venv/bin/python`. Change them if yours differ.
3. Pick **CPU** or a GPU, click **Check**, tick anything that needs your OK, then **Start server**. The top bar shows
   **Connected** when it is ready.

To use a server you already run instead, choose **Server URL**, enter its address and click **Check connection**.

## Good to know

- **GPU numbers** are the ones `nvidia-smi` shows. The app starts its server with `CUDA_DEVICE_ORDER=PCI_BUS_ID`, so the
  number means the same card. A GPU that another ComfyUI server already uses is marked **In use by :port**; starting a
  second server on it can run out of memory and slow its renders down.
- **Node packs:** the own server loads none by default. Turn on **Load my custom nodes** for models whose loaders come
  from a node pack.
- **Memory:** a second ComfyUI that loads large models can use up WSL's memory, which stops the whole WSL machine. The
  app asks you to confirm when free memory is below the minimum you set (24 GiB by default).
- **Extra options** may not repeat the flags the app sets itself (port, listen, base or models folder, GPU, CPU).
- **Stopping:** the app sends Ctrl+C, then forces the server to stop after the wait you set. It only ever signals its
  own server, recognised by its base folder and start time, never one you started yourself.

## Requirements

- Windows 10 or 11 with WSL 2 and a distro that already has ComfyUI. The app installs neither.
- The NVIDIA driver on Windows (for `nvidia-smi`) to run the server on a GPU.

## Recent versions

- **0.1.0:** first version: own ComfyUI server in WSL or a running server by URL, checks before starting, GPU picker,
  live log, server capabilities, dark and light theme.

[README (full reference)](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/blob/main/apps/rulz-model-merger/README.md#readme)
