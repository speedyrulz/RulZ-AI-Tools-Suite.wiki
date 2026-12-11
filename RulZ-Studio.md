# RulZ Studio

Renders pictures with your own models and LoRAs on your own ComfyUI servers, without building workflows. Pick a
recipe, write a prompt, stack LoRAs, choose how many pictures and on which card, and Studio shares the work out over
your servers, shows live previews and files every result in a gallery that remembers exactly how it was made.

## Recent versions

- **0.2.0**: LoRA tests. A new **Test** page for strength sweeps, checkpoint compares, X/Y grids and saved prompt
  sets; each test ends in one labelled grid picture in the gallery, with every cell picture filed and tagged. Gallery
  grid badge, **Grids only** filter, **Show pictures** and **Test these settings**. Also fixes a rare second copy of a
  picture after a retried collect. The gallery index is rebuilt once from the pictures' settings files at the first
  start (`RulZ-Studio-Setup-0.2.0.exe`).
- **0.1.0**: first release. Recipes for Krea 2 Turbo, Qwen-Image 2.1, Qwen-Image 2.1 Turbo and MiniMax H3 Image; a
  LoRA stack with trigger words; jobs shared over several servers under a RAM safety rule; gallery with filters,
  ratings, tags, **Use these settings**, Recycle Bin and handoff to RulZ Image Tournament and RulZ Image Grid. Not in
  the launcher yet: install it from the GitHub release (`RulZ-Studio-Setup-0.1.0.exe`).

## What it needs

- One or more running ComfyUI servers, version 0.48.0 or newer. Studio never starts, stops or restarts them; servers
  set up in RulZ ComfyUI Launcher are found automatically, and others can be added by address in Settings.
- The models each recipe uses, in the server's model folders. Studio checks before it sends anything and says which
  model file or node is missing.
- For RulZ combined adapter files (OFT + LoRA and similar): the `RulZOFTLoRALoader` node from ComfyUI-RulZnodes.

## Using it

1. **Create:** pick a recipe, write the prompt, set size, steps and seed. Add LoRAs: the list shows only those that
   fit the recipe's model family, with their trigger words (switch single words off if you like). Choose the batch
   size, the seed mode and the card: one server or **Both**, then **Generate**.
2. **Queue:** every job with its server, a live preview and, when it waits, the reason. Cancel a job, a batch or
   everything.
3. **Gallery:** filter by prompt, recipe, family, model, LoRA, tag, rating or date. Open a picture to see every
   setting; **Use these settings** puts them back on the Create page (same seed, same card gives the same picture),
   **Same with a new seed** does the same with a new seed. Rate, tag, move to the Recycle Bin, send to Image
   Tournament or Image Grid, or **Open in ComfyUI**.
4. **Test:** try a LoRA in a grid.
   - **Strength sweep:** one LoRA at several strengths (0 to 1.25 by default), same seeds in every column.
   - **Checkpoint compare:** the files one training run saved, found by the step number at the end of their names,
     as columns. Each file uses its own trigger words.
   - **X/Y grid:** columns and optional rows over LoRA file, LoRA strength, variant, steps, guidance, sampler, seed or
     a find-and-replace in the prompt.
   - **Prompt sets:** saved lists of prompts that add rows, each prompt with each seed.

   Studio shows the picture count first, asks above 64 and refuses above 400. A test runs on one card (the RTX 50
   card by default). When it ends, Studio draws one grid picture labelled with the columns, rows, test name, recipe,
   LoRAs and seeds, and files it in the gallery next to every cell picture. If a picture cannot be loaded, no grid is
   saved and the test shows **Draw grid again**; trash a grid to get a new one.

## How jobs are shared out

- Studio keeps at most one of its own jobs waiting per server, so your own ComfyUI jobs are never stuck behind a long
  list, and the next job can still go to whichever server is free first.
- **RAM rule:** ComfyUI servers inside WSL share the WSL VM's memory, and two big model loads at once can crash WSL.
  Before a job makes a server load models, Studio checks that free WSL RAM covers what the recipe needs plus a safety
  margin (12 GiB by default, set in Settings). Otherwise the job waits and the Queue page says why.
- A server that already has the job's models loaded gets it first. nvfp4 recipes (Krea 2 Turbo, MiniMax H3 Image)
  prefer an RTX 50 card.
- Free VRAM never makes a job wait: ComfyUI keeps the last models on the card and frees them when the next job asks.

## Where things are kept

- Settings, the job list, tests and prompt sets: `%APPDATA%\RulZ Studio\`. A damaged test or prompt-set entry is
  kept in a `.bad` file next to its file.
- Pictures: the library folder (default `RulZ Studio` in your Pictures folder), one folder per day, each picture
  with a `.json` file holding everything needed to make it again. ComfyUI also keeps its own copy in its output
  folder, under `RulZ Studio`.
- After a restart, Studio collects pictures that finished while it was closed and carries on with the rest of the
  queue.

[README (full reference)](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/blob/main/apps/rulz-studio/README.md#readme)
