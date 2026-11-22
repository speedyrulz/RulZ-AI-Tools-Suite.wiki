# RulZ LLM Suite

RulZ LLM Suite is a Windows desktop app for running large language models on your own computer. It keeps a library of your GGUF model files, loads them into **your own [llama.cpp](https://github.com/ggml-org/llama.cpp) build**, and adds a chat interface, MCP tool calling and a local OpenAI- and Anthropic-compatible API on top. It is modelled on LM Studio's feature set and open source under the MIT License.

| Dark (default) | Light |
| --- | --- |
| ![Chat in the dark theme](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/apps/rulz-llm-suite/docs/screenshots/chat-dark.png) | ![Chat in the light theme](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/apps/rulz-llm-suite/docs/screenshots/chat-light.png) |

<sub>Screenshots use demo content: made-up chats and header-only model files.</sub>

## What you can do

- **Manage models** — point the app at a folder; it finds every `.gguf`, reads its metadata, and pairs vision projectors and draft heads with the right model. You can also benchmark load settings to find the fastest for your hardware. → [Model Library](LLM-Suite-Model-Library)
- **Load models your way** — context length, GPU offload and split, flash attention, KV-cache quantization, speculative decoding, LoRA adapters and more, with a memory estimate before you load. → [Loading Models](LLM-Suite-Loading-Models)
- **Chat** — streaming replies, reasoning blocks, Markdown and code, image and file attachments, editing and branching, presets, and a context meter. → [Chat](LLM-Suite-Chat)
- **Hand off long chats** — when a chat nears the context limit, the model writes a summary and a new chat carries on from it. → [Chat](LLM-Suite-Chat#handoff-to-a-new-chat)
- **Use tools through MCP** — connect MCP servers, approve each call, and let the model load only the tools it needs from large servers. → [MCP Tools](LLM-Suite-MCP-Tools)
- **Write a novel** — an outline of chapters and scenes, a story bible pulled in by keyword, and a scene editor where the model drafts, continues and rewrites as changes you accept or reject. → [Writing Mode](LLM-Suite-Writing-Mode)
- **Reverse engineer programs** — a local model takes a program apart with the REA tools, and each session can be recorded and graded to build fine-tuning data. → [Reverse Engineering](LLM-Suite-Reverse-Engineering)
- **Serve a local API** — OpenAI- and Anthropic-compatible endpoints that load models on request and unload them when idle. → [Local API Server](LLM-Suite-Local-API-Server)

## What's new

| Version | Highlights |
| --- | --- |
| **0.24.1** | Fix: with **DRY** on (it is on in the Writing defaults), some llama-server builds refused every reply with "dry_penalty_last_n ... got -1", so Writing actions, writing benchmark outputs and chats failed. -1 (the whole context) is the server's default, so it is no longer sent. |
| **0.24.0** | **[Writing benchmark](LLM-Suite-Writing-Mode#writing-benchmark)**: **Adjust settings** on each candidate changes its sampling and its load settings (context, GPU layers, KV cache and more) for that run only, without touching your presets or the model's saved settings. Every candidate now loads with exactly its own settings. |
| **0.23.1** | Fix: a model whose load settings had **DRY look-back** set to -1 (the whole context) failed to load with "invalid dry-penalty-last-n = -1". -1 is the server's default, so it is no longer passed when loading. |
| **0.23.0** | **[Writing mode](LLM-Suite-Writing-Mode)** stage 4: **[Recording](LLM-Suite-Writing-Mode#recording-and-training-data)** of what you do with each AI suggestion, and **Export training data** as SFT and DPO files; adapter base-model hints; a blind **[Writing benchmark](LLM-Suite-Writing-Mode#writing-benchmark)** that ranks models, adapters and sampling settings by your votes. Not yet tried with a real model. |
| **0.22.0** | **[Writing mode](LLM-Suite-Writing-Mode)** stage 3: **[Check](LLM-Suite-Writing-Mode#consistency-check)** a scene or chapter for continuity, character, timeline, POV and tense problems, marked in the text; **[Tracked state](LLM-Suite-Writing-Mode#tracked-state)** of who is where and knows or carries what, scene by scene, which goes into every request; **Update state** proposals you accept per change; **[Character interviews](LLM-Suite-Writing-Mode#character-interview)** and voice notes for dialogue. Not yet tried with a real model. |
| **0.21.0** | **[Writing mode](LLM-Suite-Writing-Mode)** (`Ctrl+7`): write a novel with a local model. Projects are plain Markdown folders with an outline of chapters and scenes, a story bible whose entries are pulled into requests by keyword, and a scene editor where **Continue**, **Draft scene**, **Rewrite**, **Expand**, **Condense** and **Dialogue** come back as changes you accept or reject. Requests are assembled to fit the model's context, and your text is protected by atomic saves, an unsaved-text journal, conflict warnings, history and a trash. Not yet tried with a real model. |
| **0.20.0** | **[Repetition and variety](LLM-Suite-Chat#repetition-and-variety)** samplers for fiction: **DRY** stops the model repeating whole phrases, **XTC** now and then drops the most likely word for less predictable prose, and **Avoid words** discourages words you list (such as "tapestry"). Set them per chat, in **Settings → New chats** or as a model's defaults; they are off unless you turn them on. Not yet tried with a real model. |
| **0.19.0** | **[Benchmark load settings](LLM-Suite-Model-Library#benchmarking-load-settings)** from My Models: pick values for GPU layers, MoE offload, KV cache type, draft tokens, context and batch sizes, and the app loads the model with every combination (up to 48), runs the same prompt, and shows load time, time to first token, prompt and generation speed, draft acceptance and peak VRAM next to the memory estimate. The fastest row is marked, and any row can be saved as the model's defaults. Not yet tried on a real GPU. |
| **0.18.0** | **[LoRA adapters](LLM-Suite-Loading-Models#lora-adapters).** Load a model with one or more adapters from your models folder, each with a default strength, and change the strengths [per chat](LLM-Suite-Chat#chat-settings-right-panel) without reloading. **My Models** lists the [adapters](LLM-Suite-Model-Library#adapters) and can **convert a Hugging Face PEFT adapter** to GGUF. Other apps can pick adapters through the [load-config API](LLM-Suite-Local-API-Server#load-settings-from-other-apps), and [batch runs](LLM-Suite-Reverse-Engineering#batch-runs) record which adapters a model had. Not yet tried with a real adapter. |
| **0.17.0** | **New look and icon.** The same dark and light colours, fonts, buttons and keyboard focus outline as the launcher. The app has its own icon, a brain circuit. |
| **0.16.0** | **[Batch runs](LLM-Suite-Reverse-Engineering#batch-runs)** on the Reverse Engineering page: run the practice tasks one after another without you (family, task cap, tries per task, a time limit per task, only unsolved) and compare models on a scoreboard with a score per family and each task's result. Tool calls that would ask are refused instead of waiting, and a stopped run can be carried on later. Not yet tried on a real model. |
| 0.15.1 | Fixes from an audit. Sending while a model is still loading waits for that load instead of restarting it with the saved settings, and reloading a model keeps it the active one. A follow-up question no longer turns a solved practice task into a failed one. A clone's output folder can't be inside the target, and a target path pasted in quotes is protected too. A tool error no longer leaves a chat stuck on **Stop**, typed sampling values stay within the slider's range, and RE recordings stay in order and disappear with their chat. The API server answers bad requests with `400` and too-large ones with a `413` the client actually receives. Long replies stream more smoothly: Markdown is re-read block by block instead of whole on every update. |
| **0.15.0** | **[Clone](LLM-Suite-Reverse-Engineering#cloning-a-program)** on the Reverse Engineering page: rebuild specific pieces of a program (file format, protocol, algorithm, …) or the whole program as new code, in a language you pick, into an output folder. The model gets write and read tools that only work in that folder, and up to 400 tool rounds. Other apps can now [list RE sessions and practice tasks and start practice tasks](LLM-Suite-Reverse-Engineering#sessions-from-other-apps) through the API, which **RulZ Coding Agent** 0.18.0 and its phone app use. |
| **0.14.0** | [MoE expert offload](LLM-Suite-Loading-Models#moe-expert-offload): keep a mixture-of-experts model's experts (all, or those of the first N layers) in system RAM while the rest runs on the GPU, with the memory estimate counting them. New **Tensor overrides** field under Advanced. Other apps, such as **RulZ Coding Agent** 0.17.0, can set it through the API (`cpuMoe`). |
| **0.13.0** | [Reverse Engineering](LLM-Suite-Reverse-Engineering#sessions-from-other-apps) sessions run from **RulZ Coding Agent** (0.16.0) are recorded through the API server too, and listed, graded and exported on the Reverse Engineering page. Other apps can do the same with the `x-rulz-re-session` header and `/v1/re/sessions/{id}`. New option **Record sessions from other apps**. |
| **0.12.0** | New **[Reverse Engineering](LLM-Suite-Reverse-Engineering)** mode (**Ctrl+6**): pick a program and a goal, and a local model analyses it with the REA tools, using a built-in calculator, RE sampling settings and up to 80 tool rounds. Read-only tools run without asking. Sessions can be recorded, graded and exported as `train.jsonl` for fine-tuning, and practice tasks from the RE training kit are checked automatically. New and not yet tried on a real model. |
| 0.11.0 | Long chats keep your latest question: **Truncate middle** now drops whole older exchanges and always keeps the current one with its tool calls, and it works with Gemma 3. Tool use is faster (the model no longer re-reads the whole chat every round), **Stop** cancels a running tool, and the approval question shows on every page. **Esc** only stops a reply when it isn't closing something else, and number fields let you finish typing. The API server never unloads a model that is in use and restarts itself when you change its port. In a folder with several models, each gets its own vision projector, memory estimates for Gemma and similar models are much closer, a damaged settings file is kept aside instead of replaced, and the download is smaller. |
| **0.10.0** | New loads use a `Q8_0` KV cache by default (about half the memory); the **Save VRAM** button switches an existing model's settings to it. New **Keep vision projector on CPU** option. Two loads started together take turns instead of leaving two models in memory; stopping a model makes sure its process ends. Smoother streaming and a faster model library. |
| 0.9.1 | Claude Code works with models whose chat templates only allow a system message at the start, such as Qwen 3.5-based ones: the [API server](LLM-Suite-Local-API-Server#using-claude-code-with-your-local-models) moves its later system messages into the system prompt. |
| 0.9.0 | Each model has its own [sampling defaults](LLM-Suite-Loading-Models#sampling-defaults) (temperature, top P and more) for programs using the API, with a switch to [override what programs like Claude Code send](LLM-Suite-Loading-Models#sampling-defaults). |
| 0.8.0 | Other programs can [unload a model](LLM-Suite-Local-API-Server#endpoints) with `POST /v1/models/{id}/unload` to free its memory when they're done with it. |
| 0.7.0 | The [API server answers model names you don't have](LLM-Suite-Local-API-Server#a-model-you-dont-have) with your loaded or default model, so [Claude Code can use your local models](LLM-Suite-Local-API-Server#using-claude-code-with-your-local-models) with two settings. |
| 0.6.0 | [Deleting a message](LLM-Suite-Chat#working-with-messages) also deletes the reply that answers it, and a pop-up offers **Undo** to put them back. |
| 0.5.0 | [Send a message while the model is replying](LLM-Suite-Chat#sending-while-it-replies): **Send now** stops the reply, keeps what it had (thinking included) and carries on with your note; **Send after reply** queues the note until the reply ends. |
| 0.4.0 | New setting **Settings → New chats → Keep reasoning open after the answer**: the [reasoning block](LLM-Suite-Chat#reasoning) stays open once the answer starts instead of folding away. Off by default. |
| 0.3.9 | First release from the suite repository. [Choose the draft model](LLM-Suite-Loading-Models#choosing-the-draft-model) for speculative decoding, including a model's [built-in MTP layers](LLM-Suite-Loading-Models#built-in-mtp-layers), also from other apps through the [API](LLM-Suite-Local-API-Server#load-settings-from-other-apps) (`draftFile`, `draft_choices`). |

## Start here

1. [Getting Started](LLM-Suite-Getting-Started) — install the app and load your first model.
2. [Building the Engine](LLM-Suite-Building-the-Engine) — get a `llama-server.exe` build for your GPU.
3. [Troubleshooting](LLM-Suite-Troubleshooting) — the problems people actually hit, and their fixes.

All pages are listed in the sidebar. [Keyboard Shortcuts](LLM-Suite-Keyboard-Shortcuts) and [Settings and Data](LLM-Suite-Settings-and-Data) are reference pages; [Development](LLM-Suite-Development) is for people building from source.

## Status and roadmap

Download the latest installer from the [Releases page](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/releases). The app is young and moves quickly, so check the release notes when you update.

Planned next:

- **Discover** — search Hugging Face for GGUF models, pick a quantization that fits your GPUs, and download it into your models folder.
- **RAG** — chat with your documents using an embedding model.
- **A command-line tool** — load, unload and serve models from a terminal.

Found a bug or want a feature? Open an [issue](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/issues).
