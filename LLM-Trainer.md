# RulZ LLM Trainer

A LoRA trainer for local language models, with a WebUI. It is a sister app of RulZ AI Trainer and RulZ Music Trainer and
installs and runs on its own.

Version 0.1 trains LoRA adapters on one 16 GB NVIDIA card, and it is built for long agent sessions: you give it the
Reverse Engineering export of RulZ LLM Suite (or chats, writing or plain text), pick a base model, and it trains at up
to 16,384 tokens a sample with a base held in int8, 4 bit or bf16. It measures a held-out loss while it trains, saves
checkpoints you can resume from exactly, and exports a PEFT folder and a GGUF adapter that RulZ LLM Suite and llama.cpp
load. A Fit planner tells you before you start whether a setting fits the card.

The app has five pages: **Data**, **Train**, **Monitor**, **Export** and **Settings**. The WebUI opens at
`http://localhost:7890`. Pictures of every page are on the app's catalog page in the launcher.

## Install

Install it from the RulZ AI Tools Suite launcher, or by hand:

- **Windows:** double-click `install.bat`. It creates `venv\`, installs CUDA PyTorch (pass an index URL as the first
  argument to choose one), the requirements and the Liger kernels, and fetches llama.cpp's GGUF converter into
  `llama.cpp\` with git. A CUDA build of PyTorch 2.14 or newer that is already in `venv\` is kept. Then double-click
  `run_webui.bat` (optional first argument: port).
- **Linux:** `./install.sh`, then `./run_webui.sh`.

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
| Qwen3 (dense) | Tested on real weights: Qwen3-8B |
| Gemma 4 (dense), Granite 4.1, Qwen3.6 (dense, hybrid) | Load and are tested on tiny test models only; not run on real weights yet |

The frozen base can be held as **int8** (the default; prepared once on the CPU and cached), **4 bit** (the smallest) or
**bf16**. The LoRA factors and the optimizer stay in fp32 whichever you pick.

## Memory

The aim is 16,384 tokens a sample on a 16 GB card for an 8B model. Measured on a rented RTX 5060 Ti with 16 GB:
Qwen3-8B with an int8 base and a rank 16 LoRA on every decoder layer, trained at 16,384 tokens, peaked at 12.6 GiB
allocated under a limit of 14.8 GiB, at about 540 tokens a second.

- **Memory limit (GiB)** on the Train page (default 14.8) caps what the training process may take. The Monitor shows
  memory as numbers against that limit.
- The MLP is cut into tiles, the checkpointed layer inputs wait in RAM (**Activation offload**), and the frozen weights
  of some layers can wait there too (**Block swap**).
- **Layers that keep activations** is measured before step 1 (**Auto**). If a step still runs out of memory, the trainer
  keeps one layer fewer and repeats the step; at zero it stops and says what to change.

The **Fit planner** estimates the peak for each base format from the model's configuration alone (no weights, no GPU) and
suggests a setting that fits; **Check fit on the GPU** then measures it on this card.

## Outputs

A run lives in a folder named after it in the output folder (set in **Settings**): `config.yaml`, `status.json`,
`train.log`, `console.log`, `checkpoints/step-N/` (enough to resume exactly), `export/` (`peft/`, a GGUF adapter and
`logits_check.json`) and `exports/step-N-<time>/` for each export started on the Export page. Nothing is overwritten.

A **resume** refuses a run whose data, model or relevant settings changed since the checkpoint, so it can never continue
silently on different tokens.

**The logits check** compares llama.cpp (the base GGUF plus your GGUF adapter) with the trained model (the base plus the
PEFT adapter, in full precision on the CPU). It proves that the conversion to GGUF kept the adapter's behaviour. It does
not prove that the adapter makes the model better at your task; the held-out loss falling is a sign of learning the data,
not of better answers. It needs a lot of RAM (about 32 GB for an 8B model) and refuses to start without it.

## Limits

- **One card only** in 0.1.0. Two cards, DPO, full fine-tuning and MoE models are planned.
- **Windows GPU training is not verified on a real card yet.** The trainer was run end to end (training, stop, resume,
  export and the logits check) on a rented Linux card; on Windows the tests run on the CPU.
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

To stop a run from outside the WebUI, create an empty file named `STOP` in the run folder.

## Recent versions

- **0.1.0 (2026-12-03): first release.** The WebUI with five pages (Data, Train, Monitor, Export, Settings); LoRA on one
  16 GB card for Qwen3, Gemma 4, Granite 4.1 and Qwen3.6 with an int8, 4 bit or bf16 base; RE, chat, writing and text
  data with a data check; the Fit planner (estimate and a real check on the GPU); held-out loss, checkpoints, exact
  resume and Stop; PEFT and GGUF export with the logits check against llama.cpp; a dataset cache; `model.revision` pin;
  the launcher entry. Qwen3-8B is tested on real weights on a rented Linux card; Windows GPU training is not verified.
