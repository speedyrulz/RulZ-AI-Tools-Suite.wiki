# RulZ Music Trainer

Trains LoRAs for local music models from a folder of songs, with a guided WebUI. It renders sample songs while it
trains, with a player for each, and exports LoRAs that load in ComfyUI.

**Version 0.1 trains ACE-Step 1.5 (2B, MIT weights).** Stable Audio 3, MiniMax-Music3, HeartMuLa and YuE2 are planned.

![The Monitor: progress, loss chart and a player for every sample](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/catalog/music-trainer/screenshots/01-monitor.png)

## What you need

- Windows or Linux, Python 3.10 to 3.12 and an NVIDIA GPU. A 16 GB card has room for ACE-Step 1.5 2B: on an
  RTX 5090, whole songs of 3 to 4 minutes trained in about 5 GB and 30 second crops in about 6.5 GB.
- About 4 GB for setup (CUDA PyTorch and libraries) and about 11 GB for ACE-Step 1.5, which the first run downloads
  into the Hugging Face cache.
- Songs you have the rights to train on: your own work, music licensed to you for this, or public-domain recordings.

## Getting started

1. Install it from the launcher, under **AI Training**, and launch it. A console opens and the WebUI opens in your
   browser at `http://localhost:7880` (RulZ AI Trainer uses 7870, so both can run at once).
2. **Wizard:** choose your song folder. It counts the songs and their lyrics and captions, reads your GPU, and fills
   in the Train page with starting settings.
3. **Dataset:** open a song to hear it, correct its caption and lyrics (**Save** writes them next to the song), and
   say where the music comes from under **Rights**. The rights are written into every LoRA trained on that folder.
4. **Train:** check the settings and press **Start training**.
5. **Monitor:** follow the loss and listen to the samples as they arrive. **Stop** ends early after saving a
   checkpoint and exporting the LoRA.

Closing the console stops the WebUI but not a running training job; the WebUI picks the job up again when you start
it.

## The song folder

One audio file per song (WAV, FLAC, MP3, OGG, M4A, AAC or Opus), with ACE-Step's sidecar files next to it:

| File | What it holds |
| --- | --- |
| `song.caption.txt` | A description of the sound: genre, instruments, mood, tempo |
| `song.lyrics.txt` | The lyrics with section tags such as `[Verse]` and `[Chorus]`; `[Instrumental]` or an empty file for none |
| `song.json` | Optional: caption, bpm, keyscale, time signature, language, a custom tag |

Files and folders whose names start with a dot are skipped. The encoded copy of the songs is kept in `.rulz_cache`
inside the folder and is made again when a song or its sidecars change.

## Settings worth knowing

- **Crop length:** 30 seconds per step is about twice as fast as whole songs. The wizard picks 30 s on cards under
  24 GB and whole songs on bigger ones.
- **Rank 8, alpha 16, learning rate 1e-4:** ACE-Step's own starting values.
- **Batch size is always 1** (ACE-Step's model does not mask padding); use **Gradient accumulation** for a larger
  effective batch.
- **Samples:** a set at the start (the model before training), every N steps and at the end.
- **Variant:** train on **base** (recommended) or **sft**. Turbo is for fast generation, not for training.

## The LoRA

Each run writes `<name>.safetensors`, which loads with ComfyUI's LoRA loader on ACE-Step 1.5, and `<name>_peft/`, a
PEFT adapter folder for ACE-Step's own tools. Both record the base model, the training settings and the dataset's
rights.

## Recent versions

- **0.1.0:** first release. ACE-Step 1.5 LoRAs; WebUI with Wizard, Dataset, Train, Monitor and Settings; samples
  during training with players; Stop at any point; ComfyUI-ready export.

[README (full reference)](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/blob/main/apps/rulz-music-trainer/README.md#readme)
