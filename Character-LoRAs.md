# Character LoRAs

Training a person (or a character) is where RulzTrainer does the most. It can **measure** how much the samples look
like your references, and use that number to keep the best checkpoint, steer the learning rate and compare setups.

## 1. Pick references

On the **Dataset** tab tick **Face ref** on pictures with a clear face, and **Body ref** on pictures that show the body
from the neck to mid-thigh or lower (three-quarter and full-length shots; vary the outfits). Folders work too
(`face_refs` / `body_refs`).

## 2. Two scores

- **Face**: the largest face in the image, embedded with InsightFace (ArcFace), compared with every reference face; the
  best match counts. A same-person match is typically 50% or more.
- **Body** (default `appearance`): the body from the neck to mid-thigh, turned upright and cut out from the background
  (no head), embedded with DINOv2 and compared with the references that show the same part of the body. Hair, build,
  skin and clothing count. A portrait with no hips in the frame gets no body score. The `proportions` option compares
  skeleton ratios from MediaPipe, optionally with SAM 3 silhouettes (SAM 3 is gated on Hugging Face: accept its
  license and log in, or it falls back to MediaPipe).

Raw, the two live on different scales, so the likeness scale is **normalized**: **0 = what a stranger scores** (the
step-0 probe of the base model without your LoRA) and **100 = what a typical reference scores against the others**,
capped at 100. Everything the controller does, and everything the Monitor shows, uses that scale.

## 3. Likeness probes

Set **Probe every N steps** (it is off by default). Each probe renders a fixed-seed headshot and full-body image with
the turbo LoRA (cheap), scores them, smooths the scores and records them. The controller can, each on its own switch:

- keep `<job>_best.safetensors` at the best smoothed score;
- stop after N probes without improvement (off by default);
- nudge the learning rate up or down with the trend;
- when the face lags the body (or the other way round), sample close-ups more often and shift the noise levels.

The scores never enter the loss. Use the same references and prompts for a whole run so the numbers compare.

## 4. Race setups against each other

Not sure about rank, learning rate or LoRA vs LoKr? **Configuration race** trains several rows in one run; each trains
until its next probe, then the next one does, and after every round the lowest-scoring one is dropped. The winner trains
on to the end with the run's own file names. On two GPUs, *One configuration per GPU at the same time* runs two
contenders side by side. On the Monitor, the race table shows each contender's scores and the step they were probed at,
and a **Drop** button takes one out by hand. The gallery puts the same generation of every contender side by side.

## 5. Make the identity stick

- **Region-weighted loss** puts more weight on the face, then the person, than the background.
- **Automatic face and bust crops** add close-ups of every image with a face.
- **Weight average (`lora_ema`)** makes checkpoints and probes use a smoothed copy of the LoRA.
- **LoKr** instead of a LoRA is Fizgig's best measured likeness setting (factor 8).
- **LoRA Isolation** stops the look leaking onto other people: see [Dataset tools](Dataset-tools).

The README sections *Identity similarity*, *Likeness probes and controller* and *Configuration race* hold every option
and the measurements.
