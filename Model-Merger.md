# RulZ Model Merger

Merges image models with ComfyUI: checkpoint with checkpoint, LoRA with LoRA, and LoRA into a checkpoint, with sample
grids at different mixes so you can compare results before you save one.

**Version 0.3 merges checkpoints and diffusion models and bakes LoRAs into them.** LoRA+LoRA merges and sample grids
come in the next versions.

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

## Merging

The **Merge** page merges two models through the connected ComfyUI and saves the result. It takes diffusion-model files
(`models/diffusion_models`) or full checkpoints (`models/checkpoints`, with text encoder and VAE).

| Mode | What it computes |
| --- | --- |
| Weighted | `A x r + B x (1 - r)`. The slider is the share of A. |
| Add difference | `A + (B - C) x m`: adds what C changed to make B (for example a fine-tune) onto A. |
| Per block | A different share of A per block, through ComfyUI's block merge node for that model type. The app picks the node that fits model A and shows only the blocks the model has. |

1. Pick the source type, then A and B (and C for add difference).
2. The check panel reads the files' headers (the weights are not loaded) and blocks the merge if A and B are different
   model types or have layers of different shapes. It also shows whether the files are quantized and how much memory
   the merge needs against what is free in WSL.
3. Set the mix, name the result and click **Merge and save**. The jobs list shows progress; **Cancel** removes or stops
   only this merge, also on a server you share.
4. On the own server, **Move into models** puts the file into `models/diffusion_models/merged/` or
   `models/checkpoints/merged/` so ComfyUI lists it. An existing file is never overwritten; the new one is named `-2`,
   `-3`... instead.

- **Quantized files** (int8, fp8, nvfp4) can be merged: ComfyUI unpacks the weights, merges them and saves the result in
  A's format again, which adds a little loss. Merging the bf16 originals is best when you have them.
- **Full checkpoints:** the text encoder is merged with the same share or taken from A or B; the VAE is taken from A or
  B, never merged.
- **The recipe** (sources, mode, numbers, app version) is stored in the saved file's header and, on the own server, in a
  `.recipe.json` next to it. The app then checks that the saved file is this merge's and has the same layers as A.
- One merge runs at a time. On the CPU, two 5 GB models take about three minutes.

## Baking LoRAs

**Bake LoRAs** applies up to 10 LoRAs to model A, in list order, each with its own strength (and a text-encoder
strength for full checkpoints), and saves the result as a new model. LoRAs can also be added in the other modes; they
are then applied to the merge result.

- **Before baking** the app reads each LoRA's header: format (LoRA, LoKr, LoHa, DoRA), rank, and how many of its layers
  are in model A. A LoRA made for another model type (none of its layers in A) blocks the bake. LoRAs with diffusers
  layer names (`transformer.…`) are mapped by ComfyUI itself, so the app cannot check them beforehand and says so.
- **After baking** (own server) the app counts the LoRA weights ComfyUI could not place (`lora key not loaded` in its
  log). If any were skipped, the result is marked as failed, with a few of the names.
- The LoRA names and their header hashes are stored in the recipe with the saved file.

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

- **0.3.0:** Bake LoRAs: up to 10 LoRAs into a model or on top of a merge, fit check before and skipped-weight
  check after the bake.
- **0.2.0:** the Merge page: weighted, add-difference and per-block merges of diffusion models and checkpoints,
  header checks before merging, recipe saved with the file, move into models without overwriting.
- **0.1.0:** first version: own ComfyUI server in WSL or a running server by URL, checks before starting, GPU picker,
  live log, server capabilities, dark and light theme.

[README (full reference)](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/blob/main/apps/rulz-model-merger/README.md#readme)
