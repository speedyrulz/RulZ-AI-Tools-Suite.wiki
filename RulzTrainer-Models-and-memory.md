# Models and memory

## Where the models come from

By default (`model_source: files`) the model you pick is downloaded as ComfyUI's **single safetensors files** from
Comfy-Org's Hugging Face repackages on the first run, and reused after that. None of those repos is gated. You choose the
format of the diffusion model and the text encoder separately; **int8 ConvRot** is the default (about half of bf16,
trains as fast, under 1% error).

| Model | Repo | Diffusion model | Text encoder |
|---|---|---|---|
| MOSS-Image Base / SFT | Comfy-Org/MOSS-Image | int8 5.4 GB, bf16 10.2 GB | Qwen3.5-9B int8 9.8 GB, bf16 19.3 GB |
| Krea 2 Raw / Turbo | Comfy-Org/Krea-2 | int8 13.5 GB, fp8 13.1 GB, bf16 26.3 GB | Qwen3-VL-4B int8 4.9 GB, bf16 8.9 GB |
| FIBO 2.0 dev / Edit Turbo | Comfy-Org/Fibo-2.0 | int8 8.4 GB, bf16 16.5 GB | Qwen3-VL-4B (Krea 2's file) |
| Qwen-Image 2.1 / Turbo | Comfy-Org/Qwen-Image-2.1 | int8 7.3 GB, bf16 14.2 GB | Qwen3-VL-8B int8 9.4 GB, bf16 17.5 GB |

Already have the files? Point the optional file fields (`transformer_file`, `text_encoder_file`, `vae_file`) at them;
only the empty ones are downloaded. The original diffusers repos work too (`model_source: hf`).

## Fitting a 16 GB card

From the cheapest change to the most involved:

1. **Quantize.** int8 ConvRot halves the model's memory; **nvfp4** goes further and uses native FP4 on RTX 50-series
   cards. `transformer_quant: auto` keeps a quantized file's format where it fits.
2. **Gradient checkpointing** (on by default) recomputes activations instead of storing them. `checkpoint_keep_blocks: -1`
   measures your card and keeps as many of the last blocks' activations as fit, which makes steps faster.
3. **Batch size 1** with gradient accumulation for a bigger effective batch.
4. **Block swap** keeps the frozen weights of some blocks in system RAM and streams them to the GPU as they run. On
   Krea 2 int8, swapping 14 of 28 blocks cut the training step's peak from 10.8 to 7.7 GB at about the same speed.
   It needs gradient checkpointing and a single GPU, and not a fine-tune. The Wizard's Hardware step recommends a
   block count when the model plus about 4.5 GB for a step does not fit your card.
5. **Lower the training resolution** (0.25 to 1 megapixel).

## Two GPUs

| Mode | What it does |
|---|---|
| **Data parallel** | A model copy per GPU, each trains its own images, gradients are averaged. About 1.7 to 2x throughput. Each GPU must fit the whole model. |
| **Model split** | The blocks are divided across GPUs: half the memory each, not faster. |

Samples and probes are rendered on both GPUs at once (`parallel_jobs`). If the two cards differ in speed, `dp_balance`
gives the faster one more batches per step.

## Speed

- **torch.compile** (`compile_model: auto`) pays off on runs of 100+ steps.
- **cuDNN attention** is picked automatically on Blackwell cards.
- **Native FP4 / W8A8 int8** matmuls are used where the card supports them.

Details and measurements for every item: the README sections *Model sources and quantization*, *Using two GPUs*,
*VRAM guidance* and *Block swap*.
