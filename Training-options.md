# Training options

A guide to the options beyond the basics. Every one is on the Train tab and in the YAML config; the
[README](https://github.com/speedyrulz/RulzTrainer#readme) has the full detail.

## Adapter

- **LoRA** (rank and alpha; rank 16 by default).
- **LoKr** (`network_type: lokr`): a Kronecker adapter with one dial, `lokr_factor` (8 is Fizgig's measured default: its
  best likeness and more natural skin, about 20% slower steps). Files load in ComfyUI.
- **Full fine-tune, then extract a LoRA** (`finetune`): trains the model's own weights one window of layers at a time
  and saves LoRAs extracted from the result (rank 64 by default). It needs a much lower learning rate (1e-5) and long
  runs, and has no race, data parallel or weight average. Fizgig found an extracted LoRA beats one trained at the same
  rank; not yet measured here.

## Noise levels (timestep sampling)

- **logit_normal** (the default), **sigmoid**, **uniform**, and the model families' own **reference** recipe.
- **identity**, **content**: more low-noise steps, where faces and detail form. **style** and **logsnr**: more very noisy
  steps, where an art style is learned (`logsnr` is the style-friendly sampler from a paper; for style LoRAs).
- **Clean-end share** (`clean_share`): sets what share of steps land in the clean half, and can change by epoch. Fizgig's
  *Slide* for MOSS-Image is `60:7:30:15:2`: 60% until epoch 7, sliding to 30% by epoch 15, then back to 60% every second
  epoch. A *Slide* button fills it in.

## Saving

- **Save every N steps** writes a checkpoint; **Checkpoints to keep** deletes the oldest beyond the newest N (0 keeps
  all). The final file, the best-likeness file and a race's dropped files are never deleted.
- **Training states** (`save_state`) let you resume exactly where a run stopped.
- **Weight average** (`lora_ema`) makes checkpoints and samples use a smoothed copy of the weights.

## The Wizard's recommendations

Besides memory and speed settings, the Wizard recommends: a learning rate of 1e-5 with adafactor for a full fine-tune
(and no rate for automagic3, which sets its own); LoKr for a character and LoRA otherwise; no rank or alpha for LoKr or a
fine-tune; the `logsnr` noise mode for a style; and a step count of about 100 epochs, counting repeats and crop images.
A fine-tune or block swap is recommended one GPU, since neither runs data parallel.

## Samples

Samples and probes use each model's own **turbo LoRA** by default so they render in 4 to 12 steps, at an aspect ratio and
a resolution in megapixels that you choose. Turn the turbo LoRA off in the Samples settings to sample the plain model
with its full steps and guidance.

## Learning rate and optimizers

AdamW, AdamW 8-bit, Adafactor and Automagic 3 (it sets its own rate per layer type). LoRA+ trains the up matrices faster.
The likeness controller can hill-climb a rate multiplier for you. See also the **per-image loss watch**, which flags
images that stop teaching the model and can throttle or exclude them.

## Several datasets and resolutions

Train at several resolutions at once (the images are bucketed by shape), or step up from low to high resolution as the
likeness plateaus. Each dataset can have its own resolutions and repeats.
