# RulZ AI Tools Suite

One launcher for the RulZ apps. Browse every tool with screenshots and its full README, install it with one click,
keep it updated, and launch it, all from one window.

![The launcher's home page](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/docs/screenshots/home-dark.png)

**Latest version: 1.23.0**, which adds [RulZ Model Library](Model-Library) to the **AI Training** category: every model file on your PC in one table (ComfyUI in WSL, RulZ AI Trainer outputs, LLM Suite, the Hugging Face cache, your own folders), with duplicates, damaged copies, Civitai names and links from LoRAs to their training runs. 1.22.1 fixed **Check for updates** missing a newer app version when several came out on one day. 1.22.0 added [RulZ Music Trainer](Music-Trainer) to the **AI Training** category: it trains LoRAs for local music models, starting with ACE-Step 1.5, and plays the samples it renders while it trains. 1.21.0 added [RulZ Model Merger](Model-Merger) to the **ComfyUI** category: it will merge checkpoints and LoRAs through ComfyUI, and its first version sets up the connection (its own ComfyUI in WSL, or a server you already run). 1.20.1 has fixes that keep your installed apps and settings safe when an update or a locked file goes wrong. 1.20.0 adds [RulZ ComfyUI Launcher](ComfyUI-Launcher), which starts and manages ComfyUI servers inside WSL, in a new **ComfyUI** category. 1.18.0 lets you drag the tiles of your installed apps into the order you like (or move a selected tile with Alt+arrow keys); the launcher remembers it. 1.17.0 added [RulZ AI Trainer Optimizer](Trainer-Optimizer), which recommends starting settings for a character LoRA in RulZ AI Trainer. 1.16.0 gave every app the same RulZ look and new icons. READMEs and screenshots update from GitHub on their own, without a launcher update. 1.14.0 brought a home page that fits more apps on screen: installed apps first, the others by
category, filter buttons with counts, and a compact list view. An app's page keeps its Launch button in view and
lists its README's sections. What changed in earlier versions is in the
[release history](Settings-and-Launcher-Updates#release-history).

Every app lives in this repository: its source in `apps/`, its downloads on this repository's Releases page and its
guide in this wiki.

## Get it

Download `RulZ-AI-Tools-Suite-Setup-<version>.exe` from the
[Releases page](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/releases/latest) and run it. Once installed, the
launcher keeps itself up to date (see [Settings and Launcher Updates](Settings-and-Launcher-Updates)).

## The apps

| App (guide) | Category | What it does |
| --- | --- | --- |
| [RulZ AI Trainer](RulzTrainer) | AI Training | LoRA trainer for nine image models (MOSS-Image, FIBO 2.0, Krea 2, Qwen-Image 2.1, FLUX 3 Klein, FLUX.2 Klein 9B, Ideogram 4, P-H3-Image, MiniMax-H3-Image) and two video models (MiniMax H3, PAN 2), with a guided WebUI |
| [RulZ Music Trainer](Music-Trainer) | AI Training | LoRA trainer for local music models (ACE-Step 1.5), with a guided WebUI, a player for every sample and ComfyUI-ready exports |
| [RulZ AI Trainer Optimizer](Trainer-Optimizer) | AI Training | Recommends starting settings for a character LoRA in RulZ AI Trainer, queues the run locally or on vast.ai, analyses finished runs and asks Claude Code, Codex, Grok Build or Antigravity for a second opinion |
| [Rulz Training Captioner](Training-Captioner) | AI Training | Captions image datasets with a local vision LLM |
| [RulZ LLM Suite](LLM-Suite) | LLM | Local LLMs with llama.cpp: models, chat, MCP tools, API server, reverse engineering, models on rented vast.ai GPUs |
| [RulZ Coding Agent](Coding-Agent) | LLM | Describe an app in plain English and a local model builds it |
| [RulZ Coding Agent for Android](Coding-Agent-Android-App) | LLM | Watch and control RulZ Coding Agent from your phone, over Tailscale. Not installed by the launcher: press **Coding Agent for Android** on its home page and scan the QR code with the phone |
| [RulZ Image Organizer](Image-Organizer) | Images | Offline face grouping and search for your photo library |
| [RulZ Image Tournament](Image-Tournament) | Images | Finds your favorite image, two at a time |
| [RulZ Simple Video Clip Extractor](Clip-Extractor) | Video | Frame-accurate clips with lossless cuts, NVENC export and distortion repair |
| [RulZ Image Crawler](Image-Crawler) | Images | Saves the images from a website or folder that match your description |
| [RulZ Image Preparer](Image-Preparer) | AI Training | Cleans up training images (color noise, JPEG damage, lost detail) and crops them to what you describe with AI |
| [RulZ Image Grid](Image-Grid) | Images | Arranges pictures into a labelled grid and saves it as one PNG or JPG |
| [RulZ Huggingface Manager](HF-Manager) | AI Training | Manages your Hugging Face models, datasets, spaces and buckets: browse, upload, download, move, copy and rename files, and send models straight to a vast.ai instance |
| [RulZ Model Library](Model-Library) | AI Training | Every model file on your PC in one table: training details, duplicates and damaged copies by hash, Civitai names, LoRAs linked to their training run; rename, move and delete with a holding folder you can restore from |
| [RulZ ComfyUI Launcher](ComfyUI-Launcher) | ComfyUI | Starts and stops ComfyUI servers inside WSL, one saved configuration per server, and opens ComfyUI or the RulZFlow page |
| [RulZ Model Merger](Model-Merger) | ComfyUI | Merges checkpoints and LoRAs through ComfyUI; version 0.1 sets up the connection (its own ComfyUI in WSL or a running server) |

Every app's source is in [apps/](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/tree/main/apps) in this repository, and its downloads are on the [Releases page](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/releases) (tagged with the app's name).

## Pages

- [Installing and Updating Apps](Installing-and-Updating-Apps): install, launch, update, Update all, repair, uninstall
- [Prerequisites](Prerequisites): Python, FFmpeg, Git, GPU drivers, and how the launcher installs them
- [Settings and Launcher Updates](Settings-and-Launcher-Updates): every setting, dark and light mode, how the launcher updates itself, release history
