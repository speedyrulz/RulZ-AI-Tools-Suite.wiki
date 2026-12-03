# ComfyUI

## Using your LoRA

Copy the `.safetensors` file into `ComfyUI/models/loras/` and add a **Load LoRA** node. FIBO 2.0 and PAN 2 are the exceptions.

<details>
<summary>More details</summary>

Copy the trained `.safetensors` into `ComfyUI/models/loras/` and add a standard **Load LoRA** node after *Load Diffusion
Model*. MOSS-Image, Krea 2, Qwen-Image 2.1, FLUX 3 Klein, FLUX.2 Klein 9B, Ideogram 4, MiniMax H3, P-H3-Image and MiniMax-H3-Image are supported by current ComfyUI
builds, so no plugin is needed. Z-Image, FLUX.2 Klein 4B, SDXL, Wan 2.2 and LTX-2.3 / LTX-2.5 LoRAs are made for ComfyUI too (SDXL below; the
Wan 2.2 and LTX ones have not been tried in ComfyUI yet, see the
[README](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/blob/main/apps/RulzTrainer/README.md#readme) for each). FIBO
2.0 and PAN 2 are the exceptions (below). LoKr files
(`lokr_w1` / `lokr_w2`) load too; diffusers has no LoKr loader, so a FIBO 2.0 LoKr loads only back into RulZ AI Trainer.

**Copy to ComfyUI** (since v4.14.0, in Monitor > Log & files and Previous Runs > Saved files) does the copy for you:
it puts the picked LoRA in your ComfyUI `models/loras` folder, in a subfolder per model family unless you switch that
off. The gear button beside it sets the folder; **Detect** finds it through the RulZ ComfyUI Launcher (a ComfyUI in
WSL is reached as `\\wsl.localhost\<distro>\...`). A file of the same name and content is reported as already there;
a different one asks whether to replace it or keep both. The copy is written under a temporary name and renamed when
it is complete, so ComfyUI never reads half a file.

- **Krea 2**: train on Raw, use on Turbo (8 steps, no guidance) or on Raw. Since 3.18.0 the file carries alpha / rank in its weights (as for Qwen-Image 2.1), so any alpha loads at the trained strength; a file from an earlier version whose alpha differs from its rank loads in ComfyUI at rank / alpha times that strength (set the LoRA strength to alpha / rank to make up for it).
- **FIBO 2.0**: train on dev, use on Edit Turbo (about 4 steps) in diffusers, not ComfyUI. ComfyUI runs FIBO 2.0 itself, in its own fused layout, but RulZ AI Trainer saves FIBO LoRAs in the diffusers layout with Bria's module names, and ComfyUI's LoRA loader has no map from those names to its layers, so the file is not expected to load there (not tried). The README's [FIBO 2.0 section](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/blob/main/apps/RulzTrainer/README.md#fibo-20-bria-training-on-dev-using-the-lora-on-edit-turbo) shows how to load it in diffusers.
- **Qwen-Image 2.1**: use on the base model (25 steps, CFG 1) or Turbo / the Turbo LoRA (8 steps, CFG 1). The file uses diffusers names; ComfyUI maps the feed-forward's gate and up halves onto its fused layer. The training adapter is not in your file and is not needed to use the LoRA. Alpha / rank is in the weights since 3.18.0, as for Krea 2 above.
- **FLUX 3 Klein**: use on Base (50 steps, CFG 3.5) or on the distilled Klein (16 steps, CFG 1). The file uses BFL's own names with alpha folded in, which ComfyUI and diffusers both read.
- **FLUX.2 Klein 9B**: use on Base (20 steps, CFG 3.5) or on the distilled Klein (4 steps, CFG 1). The file uses BFL's own names with alpha folded in, as ai-toolkit writes them. Loading one in ComfyUI has not been tried yet.
- **Ideogram 4**: use *LoraLoaderModelOnly* on the conditional model (`ideogram4_*`). Community trainers also apply it to the unconditional model (`ideogram4_unconditional_*`) at a lower strength (main 1.0, unconditional about 0.2-0.5), and judge checkpoints this way rather than by training previews. The file keeps the checkpoint's names (fused `attention.qkv`), as ai-toolkit's Ideogram LoRAs do.
- **MiniMax H3**: a standard Load LoRA on the FL2VA model; the file uses the `lora_A` / `lora_B` layout (alpha = rank) that ComfyUI, musubi-tuner and diffusers read. It was trained on stills; how well it carries into motion is not known yet.
- **P-H3-Image**: a standard Load LoRA on PrunaAI's P-H3-Image files, at 8 steps, CFG 1. The file uses H3's `lora_A` / `lora_B` layout (alpha = rank). Loading one in ComfyUI has not been tried yet.
- **MiniMax-H3-Image**: a standard Load LoRA on Comfy-Org's MiniMax-H3-Image files, at 6 steps, CFG 1, at 4 megapixels or more (the model is made for 4 to 20). The file uses H3's `lora_A` / `lora_B` layout (alpha = rank). Loading one in ComfyUI has not been tried yet. Fizgig reports that ComfyUI's default loading (dynamic VRAM) applies a LoRA about 15% weaker on this model, so the same seed looks cleaner and a little less like the subject than in the trainer's samples ([ComfyUI issue 17690](https://github.com/Comfy-Org/ComfyUI/issues/17690)); starting ComfyUI with `--disable-dynamic-vram` applies it in full.
- **PAN 2**: stock ComfyUI does not know this model. Use a build with PAN 2 support, such as [speedyrulz/ComfyUI](https://github.com/speedyrulz/ComfyUI), with the single files `scripts/pan2/convert_pan2.py` makes, and a standard Load LoRA (model only) after *Load Diffusion Model*. Tried with a trained file: the console reports "524 patches attached" for the default targets and the LoRA changes single frames and a 49-frame clip; the scene and the motion kept following the prompt, and the likeness was clearer in single frames than in a small 480 x 704 clip. Write the prompt in PAN 2's structured JSON format (ComfyUI does not wrap a plain one, and a plain prompt gives an unreadable picture) and put your trigger word in `init_frame_visual_description`, in the event descriptions and as the subject's `display_name`. 50 steps, CFG 2.5, with the model's default negative prompt.
- **SDXL**: a standard Load LoRA after *Load Checkpoint*. The file uses the kohya layout with diffusers module names (`lora_unet_down_blocks_1_..._attn1_to_q` with `.alpha`), which ComfyUI maps for SDXL. Loading one in ComfyUI or A1111/Forge has not been tried yet.
- **LoRA Isolation**: prompt with the joined trigger (`gweltman`, not `gwelt, a man`).
- **A fine-tune's extracted LoRA** is a normal LoRA at the rank you chose.

</details>

## Likeness scoring nodes

A ComfyUI node pack that scores any pictures for likeness the same way the trainer's probes do.

<details>
<summary>More details</summary>

The repo ships a ComfyUI node pack, `comfyui/rulztrainer_likeness`, that runs the trainer's own face and body scoring on
**any images**, so you can score a finished LoRA's outputs the same way the probes did.

**Install:** link the folder into ComfyUI's `custom_nodes` and restart ComfyUI.

```bash
ln -s /path/to/RulzTrainer/comfyui/rulztrainer_likeness ~/ComfyUI/custom_nodes/rulztrainer_likeness
```

On Windows: `mklink /J <ComfyUI>\custom_nodes\rulztrainer_likeness <RulzTrainer>\comfyui\rulztrainer_likeness`. The nodes find
the RulZ AI Trainer checkout through the link; a copied folder instead needs the checkout's path in `repo_path.txt` next to
`__init__.py`, or in the `RULZTRAINER_DIR` environment variable. ComfyUI's
Python needs `insightface`, `onnxruntime`, `mediapipe`, `transformers` and `openpyxl`; `mediapipe` 1.1 or newer is
recommended. Then load `workflows/RulzTrainer Likeness Scoring.json` from that folder.

**Three nodes:**

| Node | What it does |
|---|---|
| **Likeness References** | The person to score against: shared references, or separate face and body references; files, folders or connected images. *gold_face* also loads the held-out gold face recognizer: AdaFace (the default since 3.14.0) or FaceNet. *face_model* (since 3.19.0) picks the face score's model as the trainer's `face_model` does: ArcFace R50 (`buffalo_l`) or R100 (`antelopev2`). *body_score* is `appearance` (the default) or `proportions`; the trainer's other body scores are not in the nodes. |
| **Likeness Score** | Scores one image, a batch or folders. Gives overall, face, gold face and body averages and every image's own scores, on the normalized scale. Since 3.19.0 a face is left unscored, as in the trainer's probes, when a second face is at least 60% the size of the largest or the largest is under 48 pixels. |
| **Likeness Export** | A toggle that writes an .xlsx (Summary, Images and References sheets) or CSV files to ComfyUI's output folder (under `likeness/` by default). |

The scale is the trainer's, including the stretched, curved face scale (see [Character LoRAs](RulzTrainer-Character-LoRAs)).
Optional base-model images set the 0 of the scale, like the step-0 probe does, and a trainer job folder gives that run's
exact scale. Paths are as the ComfyUI process sees them (a ComfyUI in WSL reads `C:\ai` as `/mnt/c/ai`).

**Gold face.** The trainer's probes can score each face a second time with AdaFace (FaceNet before 3.14.0), which nothing ever
trains on (`face_gold`). A run that trains against ArcFace (the reward stage, the identity loss, identity alignment) can
raise the ArcFace face score without the person looking more alike; the gold face shows when that happens. The nodes
score it too, on its own scale shaped like the face's (the weights download into the checkout's `models/` the
first time). When you load a trainer run's scale, pick the same recognizer the run used: a FaceNet run's gold scale is
not applied to AdaFace scores. *overall_face* on the Score node picks the face in the overall score: **gold** as the trainer does when its
gold scorer is on, **arcface** as a run without it, or **auto**, which follows the trainer job folder when you give one
and uses ArcFace otherwise. The overall with ArcFace's face is always in the details and the spreadsheet.

</details>
