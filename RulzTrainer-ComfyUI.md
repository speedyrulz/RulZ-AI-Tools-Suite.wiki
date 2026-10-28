# ComfyUI

## Using your LoRA

Copy the trained `.safetensors` into `ComfyUI/models/loras/` and add a standard **Load LoRA** node after *Load Diffusion
Model*. MOSS-Image, Krea 2, FIBO 2.0 and Qwen-Image 2.1 are supported by current ComfyUI builds, so no plugin is needed. LoKr files
(`lokr_w1` / `lokr_w2`) load too; diffusers has no LoKr loader, so a FIBO 2.0 LoKr loads only back into RulzTrainer.

- **Krea 2**: train on Raw, use on Turbo (8 steps, no guidance) or on Raw.
- **FIBO 2.0**: train on dev, use on Edit Turbo (about 4 steps).
- **Qwen-Image 2.1**: use on the base model (25 steps, CFG 1) or Turbo / the Turbo LoRA (8 steps, CFG 1). The file uses diffusers names; ComfyUI maps the feed-forward's gate and up halves onto its fused layer. The training adapter is not in your file and is not needed to use the LoRA.
- **LoRA Isolation**: prompt with the joined trigger (`gweltman`, not `gwelt, a man`).
- **A fine-tune's extracted LoRA** is a normal LoRA at the rank you chose.

## Likeness scoring nodes

The repo ships a ComfyUI node pack, `comfyui/rulztrainer_likeness`, that runs the trainer's own face and body scoring on
**any images**, so you can score a finished LoRA's outputs the same way the probes did.

**Install:** link the folder into ComfyUI's `custom_nodes` and restart ComfyUI.

```bash
ln -s /path/to/RulzTrainer/comfyui/rulztrainer_likeness ~/ComfyUI/custom_nodes/rulztrainer_likeness
```

On Windows: `mklink /J <ComfyUI>\custom_nodes\rulztrainer_likeness <RulzTrainer>\comfyui\rulztrainer_likeness`. ComfyUI's
Python needs `insightface`, `onnxruntime`, `mediapipe`, `transformers` and `openpyxl`; `mediapipe` 1.1 or newer is
recommended. Then load `workflows/RulzTrainer Likeness Scoring.json` from that folder.

**Three nodes:**

| Node | What it does |
|---|---|
| **Likeness References** | The person to score against: shared references, or separate face and body references; files, folders or connected images. |
| **Likeness Score** | Scores one image, a batch or folders. Gives overall, face and body averages and every image's own scores, on the normalized scale. |
| **Likeness Export** | A toggle that writes an .xlsx (Summary, Images and References sheets) or CSV files to ComfyUI's output folder. |

The scale is the trainer's, including the stretched, curved face scale (see [Character LoRAs](RulzTrainer-Character-LoRAs)).
Optional base-model images set the 0 of the scale, like the step-0 probe does, and a trainer job folder gives that run's
exact scale. Paths are as the ComfyUI process sees them (a ComfyUI in WSL reads `C:\ai` as `/mnt/c/ai`).
