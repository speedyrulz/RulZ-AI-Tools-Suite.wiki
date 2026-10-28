# Getting started

## Install

You need an NVIDIA GPU, Python and a CUDA build of PyTorch (the installers handle it).

**Windows:** download the source from the [latest release](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/releases),
double-click `install.bat`, then `run_webui.bat`. It opens the WebUI in your browser. (A different CUDA build: pass its
PyTorch index URL to `install.bat`, for example `install.bat https://download.pytorch.org/whl/cu128`.)

**Linux:** `./install.sh`, then `./run_webui.sh [port] [host]`. On a machine with no display there are no native Browse
dialogs: type paths, or upload your dataset on the Dataset tab.

You can also install and update it from the [RulZ AI Tools Suite](https://github.com/speedyrulz/RulZ-AI-Tools-Suite)
launcher.

Or by hand: `pip install -r requirements.txt`, then `python webui.py --port 7870` and open http://127.0.0.1:7870.

## Your first LoRA

1. **Make a dataset.** On the **Dataset** tab click *Create dataset*, name it, open it and upload your images. A caption
   is a `.txt` file with the same name as the image; you can also type captions in the grid. 20 to 60 varied images is
   a normal range for a person.
2. **Open the Wizard.** It walks through goal, model, GPUs, dataset, training, samples and review, explains each
   setting and recommends a value from your GPU memory and your dataset. *Apply recommended* takes them all. For a person it also
   asks whether the face, the body or both should count (see [Character LoRAs](RulzTrainer-Character-LoRAs)). The wizard covers the
   adapter (LoRA or LoKr), block swap for a card the model does not fit, the noise levels (`logsnr` for styles), LoRA
   Isolation, the look warm-up and how many checkpoints to keep. For a person it can also set up a **race** instead
   of one run: pick *Race several setups*, set up the base racer on the usual pages, then choose how many racers, what
   each one changes, and the race's rules (see [Character LoRAs](RulzTrainer-Character-LoRAs#4-race-setups-against-each-other)).
3. **Pick the model.** The default is single safetensors files from Comfy-Org, downloaded on the first run (about
   10 to 20 GB depending on the model and the quantization). *Download now* fetches them ahead of time.
4. **Start training.** The **Monitor** tab shows progress, the loss curve, sample images and, for a character, the
   likeness scores. Training runs as its own process, so closing or reloading the page does not stop it.
   **Add to queue** instead lines the run up to start by itself once the current one (and any queued before it) is
   done. The Monitor's *Queue* section reorders, removes, pauses and resumes waiting runs. *Kill* pauses the queue,
   *Stop* moves on to the next run. Each queued run keeps a copy of the settings it was added with, so you can set up
   the next one right away. Keep the WebUI running: it is what starts the next run (a WebUI restarted with runs
   waiting pauses the queue until you resume it).
5. **Collect the result.** `output/<job>/<job>.safetensors` is the final LoRA, and `output/<job>/<job>_<step>.safetensors`
   are the checkpoints saved along the way. The Monitor's *Log and saved files* section has a download button for each
   of them.

The **Train** tab holds every option, grouped by topic, with rarely changed ones folded under *Advanced*. *Save* and
*Load* keep the whole form as a YAML file in `configs/`. The same settings run from the command line:

```bash
python -m rulztrainer.train --config configs/example.yaml --set steps=1000 --set job_name=my_lora
```

## Which model?

| Model | Size | Notes |
|---|---|---|
| **Krea 2** | 12B | Train on **Raw**, use the LoRA on **Turbo** (or Raw). |
| **MOSS-Image** | 5B | Base or SFT checkpoints. The lightest of them. |
| **FIBO 2.0** (Bria) | 8B | Train on **dev**, use the LoRA on **Edit Turbo**. |
| **Qwen-Image 2.1** | 7B | Text-to-image LoRAs on one 16 GB card, with Fizgig's training adapter (on by default). Use the LoRA on the base model or Turbo. |

Each model has its own sample defaults and turbo LoRA (`turbo_lora: auto` downloads it), so previews take 4 to 12
steps (Qwen-Image 2.1: 8). Sample size is an aspect ratio plus a resolution in megapixels.

## Look and feel

The WebUI has a dark and a light look; the sun / moon button at the top right switches. *Stop* saves the LoRA and
ends the run, *Kill* ends it at once without a save.

Next: [Models and memory](RulzTrainer-Models-and-memory) if the card is small, or [Character LoRAs](RulzTrainer-Character-LoRAs) if you are
training a person.
