# Model Library

The **My Models** page (Ctrl+2) lists every GGUF model in your models folder.

![My Models page](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/apps/rulz-llm-suite/docs/screenshots/my-models.png)

## How the folder is scanned

- The default folder is `C:\LLM`. Change it with **Change folder** on the page or in **Settings → Models**.
- The scan is recursive, down to about eight folders deep. Folders and files whose names start with a dot are skipped.
- RulZ reads only the header of each file, so a scan of hundreds of gigabytes takes seconds. The results are cached in `gguf-cache.json` and re-read only when a file's size or date changes.
- The folder is watched. New, removed or changed `.gguf` files show up a couple of seconds later; **Rescan** forces it.
- A folder whose *name* ends in `.gguf` is handled correctly; only real files count as models.

Each row shows the model's name (its file name without `.gguf`), architecture, parameter count, quantization, trained context length and size. A small eye icon marks models that have a vision projector.

Type in **Filter models** to narrow the list, and use **Sort** to order it by name, size or date modified. **Open folder** opens the models folder in Explorer.

## Sidecar files

Some models come with extra files. RulZ pairs them with the model automatically **when they are in the same folder**:

| Sidecar | How it is recognised | What it enables |
| --- | --- | --- |
| **Vision projector** | The file's architecture is `clip`, or its name contains `mmproj` | Image input. See [Chat](LLM-Suite-Chat#attachments). |
| **Draft head** | The file name starts with `mtp`, `eagle3`, `dflash` or `dspark` (or its architecture ends in `-assistant`) | [Speculative decoding](LLM-Suite-Loading-Models#speculative-decoding) |
| **Extra shards** | `name-00002-of-00005.gguf` and so on | Joined into one model; only the first shard is listed |

Keeping each model, with its own projector and draft head, **in its own folder** is simplest. In a folder with several models, each sidecar goes to the model whose name it matches (quantization tags and words like `mmproj` aside), so `mmproj-Qwen3.5-9B-F16.gguf` goes to `Qwen3.5-9B-Q4_K_M.gguf`. A sidecar with a generic name such as `mmproj-F16.gguf` is only used when the model name stored inside it matches, or when the folder holds one model or several quantizations of one model.

A model whose name merely contains "MTP" (for example `Some-Model-MTP-Q4_K_M.gguf`) is still treated as a model; draft heads are the small files that *start* with `mtp`.

## Adapters

Since **0.18.0**, LoRA adapter GGUFs (files whose type is `adapter`) are listed in their own **Adapters** section instead of as models. Each row shows the adapter's name, architecture, size, LoRA alpha and the base model it was trained on, when the file records one. Each model's details list the adapters that go with it: every adapter with the same architecture, anywhere in the models folder. How to load them is on [Loading Models](LLM-Suite-Loading-Models#lora-adapters).

**Move to Recycle Bin** works as for models, but is refused while a loaded model is using the adapter.

### Converting a PEFT adapter

Fine-tuning tools usually save adapters in Hugging Face's PEFT format: a folder with `adapter_config.json` and `adapter_model.safetensors`. **Convert PEFT adapter** turns one into a GGUF in your models folder, using llama.cpp's `convert_lora_to_gguf.py`, which RulZ looks for next to the llama.cpp build it uses.

- **Needs** Python with `torch`, `safetensors` and `transformers` installed.
- **Base model.** Give the base model's folder (only its `config.json` is read) or its Hugging Face model id. With neither, the converter downloads the base model's config from Hugging Face, using the base named in `adapter_config.json`.
- **Output.** Pick the type (`f16`, `bf16`, `q8_0`, `f32` or `auto`) and a file name. The converter's output is shown as it runs, and **Cancel** stops it. An existing file is never overwritten: if the name is taken, the conversion fails and says so. Commas and characters Windows doesn't allow are removed from the name.

## Model details and defaults

Click a row to open the details panel: architecture, layers, attention heads, experts, sliding window, whether a chat template is included, the sidecar files, and the file path.

At the bottom of the panel you can edit the model's **default load settings** and press **Save as default**. These are used whenever the model is loaded without opening the load panel, for example by a chat or by the [API server](LLM-Suite-Local-API-Server). **Reset** goes back to the app defaults from **Settings → Default load settings**.

## Other actions

- **Load** opens the load panel with that model selected.
- The row's **⋯** menu has **Show in Explorer**, which reveals the file, and **Move to Recycle Bin**.
- **Move to Recycle Bin** removes the model's files after a confirmation, and they can be restored from the Recycle Bin. A model that is currently loaded must be ejected first.
