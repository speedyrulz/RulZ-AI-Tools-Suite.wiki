# RulZ LLM Trainer

A LoRA trainer for local language models, with a WebUI. It is a sister app of RulZ AI Trainer and RulZ Music Trainer and
installs and runs on its own.

Version 0.2 trains LoRA adapters on one or two 16 GB NVIDIA cards (on Windows or Linux, including mismatched cards), and
it is built for long agent sessions: you give it the Reverse Engineering export of RulZ LLM Suite (or chats, writing or
plain text), pick a base model, and it trains at up to 16,384 tokens a sample with a base held in int8, 4 bit or bf16.
It measures a held-out loss while it trains, saves checkpoints you can resume from exactly, and exports a PEFT folder
and a GGUF adapter that RulZ LLM Suite and llama.cpp load. A Fit planner tells you before you start whether a setting
fits your card or cards.

The app has five pages: **Data**, **Train**, **Monitor**, **Export** and **Settings**. The WebUI opens at
`http://localhost:7890`. Pictures of every page are on the app's catalog page in the launcher.

## Install

Install it from the RulZ AI Tools Suite launcher, or by hand:

- **Windows:** double-click `install.bat`. It creates `venv\`, installs CUDA PyTorch (pass an index URL as the first
  argument to choose one), the requirements and the Liger kernels, and fetches llama.cpp's GGUF converter into
  `llama.cpp\` with git. A CUDA build of PyTorch 2.14 or newer that is already in `venv\` is kept. Then double-click
  `run_webui.bat` (optional first argument: port).
- **Linux:** `./install.sh`, then `./run_webui.sh`. When `git`, `cmake` and a C++ compiler are present, `install.sh`
  also builds llama.cpp's `llama-perplexity` (needed by the GGUF logits check); without them it says so and GGUF export
  still works. On Windows, RulZ LLM Suite's llama.cpp engine folder already includes `llama-perplexity`.

You need Python 3.12 and an NVIDIA GPU. Setup downloads about 4 GB. Git is optional: without it the GGUF export looks for
a llama.cpp folder you name in **Settings**, or the one RulZ LLM Suite already has. Base models come from Hugging Face
the first time a run needs them (Qwen3-8B is about 16 GB), or from a folder on your disk.

Closing the WebUI's console window stops the WebUI; a training run keeps going in its own process, and the WebUI picks it
up again when you start it.

## A first LoRA

1. **Data:** choose the model (a Hugging Face repo id such as `Qwen/Qwen3-8B`, or a folder) and the files or folders to
   train on, then press **Check data**. It reads the files with the model's tokenizer only (no weights, no GPU) and shows
   how many rows it read, refused, kept, cut and dropped, how the split into train and held-out went, how many assistant
   turns will be trained, and a histogram of the sample lengths against your token limit.
2. **Train:** check the settings, press **Estimate fit** for an instant estimate and **Check fit on the GPU** for the real
   number (it loads the model and runs one step on the longest sample; nothing is saved), then press **Start training**.
3. **Monitor:** follow the loss, the held-out loss, the speed and the memory. **Stop** finishes the step, saves a
   checkpoint, exports and ends; **Resume** continues a stopped, failed or interrupted run from its newest checkpoint.
4. **Export:** pick a checkpoint and press **Export** for a PEFT folder and a GGUF adapter. **Copy GGUF to folder** puts
   the adapter where RulZ LLM Suite loads models from.

Training writes its own export at the end of a run, so step 4 is only needed to export another checkpoint. If a run was
copied from another PC, the Monitor lists its checkpoints with a note ("not on this PC") for the ones whose folders are
missing, and the Export page says they cannot be exported.

## What it trains on

Each source is one file or folder, with a kind. **auto** reads the first rows and decides.

| Kind | What it is |
| --- | --- |
| `re` | The Reverse Engineering export of RulZ LLM Suite (`train.jsonl`): long agent sessions with tools. A task is held out whole, so no task is split between train and held out. |
| `chat` | Chats: OpenAI `messages` rows (with optional `tools`), ShareGPT `conversations` rows and Alpaca `instruction` rows. A `.json` file holding one array of rows works too. |
| `writing` | The Writing export of RulZ LLM Suite. Its `pairs.jsonl` is counted but not trained yet (DPO is planned). |
| `text` | Plain `.txt` and `.md` files, or a folder of them, cut into windows with an overlap. Every token is trained. |

For chats and sessions only the assistant's turns are trained (reasoning, tool calls, answers and the end token). A turn
that the model's chat template renders differently once later turns follow cannot be trained from the whole session, so
it is left untrained and counted as **Not prefix-stable** on the Data page. A row whose tool-call arguments are not a JSON
object is refused with that reason. A session longer than **Longest sample** is cut at the last assistant turn that fits
(the default), dropped, or has middle turns dropped, which loses context.

## Models and base weights

| Model | State |
| --- | --- |
| Qwen3 (dense) | Tested on real weights: Qwen3-8B, Qwen3-14B |
| Gemma 4 (dense), Granite 4.1, Qwen3.6 (dense, hybrid) | Load and are tested on tiny test models only; not run on real weights yet |

The frozen base can be held as **int8** (the default; prepared once on the CPU and cached), **4 bit** (the smallest) or
**bf16**. The LoRA factors and the optimizer stay in fp32 whichever you pick.

## Memory

The aim is 16,384 tokens a sample on a 16 GB card for an 8B model. Measured on a rented RTX 5060 Ti with 16 GB:
Qwen3-8B with an int8 base and a rank 16 LoRA on every decoder layer, trained at 16,384 tokens, peaked at 12.6 GiB
allocated under a limit of 14.8 GiB, at about 540 tokens a second.

- **Memory limit (GiB)** on the Train page (default 14.8, `memory.vram_limit_gb` in YAML) caps what the training
  process may take on each card. The Monitor shows memory as numbers against that limit.
- The MLP is cut into tiles, the checkpointed layer inputs wait in RAM (**Activation offload**), and the frozen weights
  of some layers can wait there too (**Block swap**).
- **Layers that keep activations** is measured before step 1 (**Auto**). If a step still runs out of memory, the trainer
  keeps one layer fewer and repeats the step; at zero it stops and says what to change.

The **Fit planner** estimates the peak per card for each base format and the chosen GPU mode from the model's
configuration alone (no weights, no GPU), shows Split's layer ranges and suggests a mode and setting that fit; **Check
fit on the GPU** then measures each card.

## Two GPUs

Version 0.2 uses one or two NVIDIA cards in the same PC, on Windows or Linux; the two cards do not need to be the same
model. On the Train page, the **GPUs** card sets Mode (**One card**, **Two copies** or **Split model**), primary and
second card pickers showing free memory, **Balance** (**auto** or **even**, Two copies only) and an advanced manual
split plan (Split only). In YAML this is `gpus: {mode, devices, balance, split_plan}`, where `devices` are the card
numbers as `nvidia-smi` shows them and the first entry is the primary card.

- **Two copies** puts a full copy of the model on each card and trains each card's share of every step's samples. With
  **auto** balance, the trainer measures each card's tokens per second and gives the faster card more samples. The LoRA
  gradients from both cards are added and one optimizer step is made, so it is the same training as on one card, only
  faster. Use it when the model fits each card on its own.
- **Split model** divides one model's layers across both cards (the primary also holds the embedding, the head and the
  loss). It fits a model about twice the size, but it is not faster because the cards take turns. Use it when the model
  does not fit one card, such as Qwen3-14B int8 at 16,384 tokens.

**Tokens per step in Two copies:** whole samples go to a card, so a step needs at least two samples, and an even number
balances best. RE sessions exported from RulZ LLM Suite at 16,384 tokens are about one sample per 16,384 tokens, so the
default 16,384 tokens per step leaves the second card idle; the Train page warns and suggests 2 x or 4 x the max
tokens. Raising tokens per step changes the training (bigger, fewer steps), so it applies to a new run and a resume
refuses a change.

**Fit planner, Monitor and resume:** the Fit planner answers per card for the chosen mode (showing Split's layer ranges
and suggesting a mode), and **Check fit on the GPU** measures each card. The **Monitor** shows a table with one row per
card (role, layers, tokens per second, the last step's tokens and samples, step time, wait, memory against the limit
and kept layers) and a balance line. A **resume** may switch modes (One card, Two copies or Split) on the same run;
memory is measured again then.

**First steps of a run:** a card may run alone (the other waits) the first time it meets a new kind of sample length
while GPU kernels compile; this stops after a few steps. Models with linear-attention layers (Qwen3.5/3.6 hybrid) do
this on every new length in Two copies, so their first epoch is slower.

**Measured runs:**

- **Rented Linux box, 2 x RTX 5060 Ti 16 GB:** on Qwen3-8B int8 with RE sessions exported from RulZ LLM Suite at 16k,
  Two copies gave the same losses as one card (held-out 1.4149 to 1.0832 vs 1.0831 after 20 steps) and ran 1.93x as
  fast when both cards worked (about 990 instead of 515 tokens per second). Qwen3-14B int8 at 16k did not fit one card;
  in Split it trained at about 320 tokens per second (layers 0-16 on the first card, 17-39 on the second; about 13.8
  and 12.7 GiB reserved), and its GGUF adapter passed the logits check.
- **Windows PC, RTX 5060 Ti + RTX 4060 Ti:** Qwen3-8B trained at about 375 tokens per second on one card; in Two copies
  with about five samples a step (81,920 tokens) it ran at about 620-650 tokens per second (about 1.7x), with the
  balancer measuring 376 vs 339 tokens per second and giving the 5060 Ti 53% of the tokens. Qwen3-14B in Split trained
  at about 228 tokens per second with either card as the primary. On Windows the same card trained about 27% slower
  than on the Linux rental (measured; cause not pinned down yet).
- **Small numeric differences:** the two cards do not compute exactly alike. The same sample's loss differed by about
  1% between an RTX 5060 Ti and an RTX 4060 Ti, and by about 0.5% between Windows and Linux on the same card model.
  That is rounding in the int8 kernels, not an error; runs on two cards stay within that range of one-card runs.

## Outputs

A run lives in a folder named after it in the output folder (set in **Settings**): `config.yaml`, `status.json`,
`train.log`, `console.log`, `checkpoints/step-N/` (enough to resume exactly), `export/` (`peft/`, a GGUF adapter and
`logits_check.json`) and `exports/step-N-<time>/` for each export started on the Export page. Nothing is overwritten.

A **resume** refuses a run whose data, model or relevant settings changed since the checkpoint, so it can never continue
silently on different tokens. Switching GPU mode or cards (One card, Two copies, Split) is allowed on resume; memory is
measured again then. A run on a Hugging Face model records the commit it trained on and resumes on that commit even
after the repo moves on; a resume is refused only when **Revision (optional)** (Train page) names another commit, or the
recorded commit can no longer be found or downloaded. Use **Revision (optional)** to start a new run on a set branch,
tag or commit.

**The logits check** compares llama.cpp (the base GGUF plus your GGUF adapter) with the trained model (the base plus the
PEFT adapter, in full precision on the CPU) on a few prompts. It passes when the gap with the adapter is at most twice
the gap llama.cpp has on the base alone, and the adapter's own effect is far above that noise. A switch on the Train
page turns it off. It proves that the conversion to GGUF kept the adapter's behaviour. It does
not prove that the adapter makes the model better at your task; the held-out loss falling is a sign of learning the data,
not of better answers. It needs a lot of RAM (about 32 GB for an 8B model) and refuses to start without it.

## Limits

- **Up to two cards** in 0.2.0 (one or two GPUs; more than two cards is not supported yet). `memory.vram_limit_gb` caps
  each card.
- **Split model limits:** Split does not combine with block swap yet (planned with 24-32B models), and refuses models
  with KV-shared layers (Gemma 4 E2B/E4B are small enough for Two copies or one card).
- **Still planned:** MoE models, DPO and full fine-tuning (later milestones).
- Gemma 4, Granite 4.1 and Qwen3.6 are tested on tiny models only. Block swap, 4 bit and bf16 bases have not been run
  on a real card.
- **rsLoRA** is folded into the weights when you export. **DoRA and LoKr** are not offered, because llama.cpp cannot load
  them as GGUF adapters.

## Command line

Every page runs one of these, in the app's folder with its `venv`:

```bat
venv\Scripts\python -m rulzllm.train config.yaml
venv\Scripts\python -m rulzllm.train config.yaml --check
venv\Scripts\python -m rulzllm.train config.yaml --fit-check --out fit.json
venv\Scripts\python -m rulzllm.train config.yaml --resume
venv\Scripts\python -m rulzllm.prepare config.yaml --out report.json
venv\Scripts\python -m rulzllm.fitplan config.yaml
venv\Scripts\python -m rulzllm.export <run folder> --step 75 --gguf --check --out <folder>
```

A config is the YAML the Train page writes into the run folder; `configs\qwen3-8b-re-example.yaml` is a commented
example. `--job-dir` puts the run folder somewhere other than the config's `output_dir`, and `--device cuda:1` picks a
card in one-card mode (for two cards, set `gpus` in the YAML).

To stop a run from outside the WebUI, create an empty file named `STOP` in the run folder. The built dataset is cached in
the run folder (`data_cache\`), so a resume starts without reading and tokenizing the files again.

## Settings

The **Settings** page holds:

- **Look:** dark or light.
- **Output folder:** where run folders go. Empty means an `output` folder in the app's folder.
- **llama.cpp folder:** used for the GGUF adapter. Empty means the `llama.cpp` folder the installer made, then RulZ LLM
  Suite's engine folder. **Check this folder** shows what was found (the converter scripts `convert_lora_to_gguf.py` and `convert_hf_to_gguf.py`, and `llama-perplexity`).
- **Models folder:** where **Copy GGUF to folder** starts. Empty means RulZ LLM Suite's own models folder.
- **This server:** the host and port, shown for reading only. Set them with `--host` and `--port` when starting the
  WebUI (the default port is 7890).

## Recent versions

- **0.2.1 (2026-12-07): tests only.** Nothing changes in the app. The tests that compare a tiled MLP with the plain
  model now compare in float64, so they give the same result on every CPU. In fp32 the result depended on the CPU
  of the machine running them, and one test failed on some build machines and passed on others.
- **0.2.0 (2026-12-05): two cards.** Two GPUs in one PC on Windows or Linux, including mismatched cards: Two copies
  with automatic token balancing for speed, and Split model for larger models such as Qwen3-14B int8 at 16k. Adds a
  per-card Fit planner and fit check, a per-card Monitor table with balance line, resume across GPU modes, and Linux
  `install.sh` building `llama-perplexity` for the GGUF logits check.
- **0.1.0 (2026-12-03): first release.** The WebUI with five pages (Data, Train, Monitor, Export, Settings); LoRA on one
  16 GB card for Qwen3, Gemma 4, Granite 4.1 and Qwen3.6 with an int8, 4 bit or bf16 base; RE, chat, writing and text
  data with a data check; the Fit planner (estimate and a real check on the GPU); held-out loss, checkpoints, exact
  resume and Stop; PEFT and GGUF export with the logits check against llama.cpp; a dataset cache; `model.revision` pin;
  the launcher entry. Qwen3-8B is tested on real weights on a rented Linux card; Windows GPU training is not verified.
