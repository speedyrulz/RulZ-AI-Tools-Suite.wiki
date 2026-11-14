# RulZ AI Tools Suite

One launcher for the RulZ apps. Browse every tool with screenshots and its full README, install it with one click,
keep it updated, and launch it, all from one window.

![The launcher's home page](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/docs/screenshots/home-dark.png)

**Latest version: 1.13.1.** The README shown on [RulZ Image Grid](Image-Grid)'s page when you're offline matches Image Grid 1.2.0. Since 1.13.0: apps can have [launch options](Installing-and-Updating-Apps#launching), switches on their page that change how **Launch** starts them; RulzTrainer's *Tailscale remote access* also serves its WebUI to your own Tailscale devices. Since 1.12.0: fixes from a review of the launcher, including Windows user names with accented letters and folders with `&` or brackets in their name (see the [release history](Settings-and-Launcher-Updates#release-history)). Since 1.11.3: updating, repairing or removing an app that is still open (also one the launcher started before it closed itself) now asks you to close it first, instead of failing half-way; updating [RulZ Huggingface Manager](HF-Manager) while it ran stopped at *Creating the Python environment*. Since 1.11.2: the [RulzTrainer](RulzTrainer) card names the PAN 2 video model, new in RulzTrainer 3.8.0. Since 1.11.1: the [RulzTrainer](RulzTrainer) card names all ten models it trains (MiniMax-H3-Image is new in RulzTrainer 3.3.0), and the README shown on its page when you're offline is up to date. Since 1.11.0: a QR code on the home page (and on the RulZ Coding Agent page) downloads the newest [RulZ Coding Agent for Android](Coding-Agent-Phone-Access#setup) APK to your phone; it switches to each new Android release by itself. Since 1.10.3: the [RulzTrainer](RulzTrainer) card names all nine models it trains, the [RulZ Image Crawler](Image-Crawler) card asks for a 12 GB graphics card (it said 16 GB), and the README shown on each app's page when you're offline is up to date again. Since 1.10.2: the [RulZ Simple Video Clip Extractor](Clip-Extractor) card describes its 1.4 update, the Distortion repair window, with a new screenshot. Since 1.10.1: launcher fixes: updating the launcher waits for app installs to finish, old installers
no longer pile up in the temp folder, frozen downloads stop with a message and resume when retried, and a damaged list
of installed apps is restored from its backup. Since 1.10.0: [RulZ Huggingface Manager](HF-Manager), which manages
your Hugging Face models, datasets, spaces and buckets from one page. Since 1.9.1: RulZ Image Grid's card describes its 1.1 update with a new
Export screenshot. Since 1.9.0: [RulZ Image Grid](Image-Grid), which lays pictures out in a
labelled grid and saves it as one image. Since 1.8.1: every app got a round of memory, speed and bug fixes (see each app's page), and the
launcher now checks that your NVIDIA driver and card can run the apps' CUDA 13 builds before downloading them.
Since 1.7.2: RulZ Image Preparer 0.3.0 adds [Shadow areas](Image-Preparer-Shadow-Areas): paint over
a shadow to brighten it. Since 0.2.0: [Auto crop](Image-Preparer-Auto-Crop), which crops pictures to something you
describe. Since 1.7.0: [RulZ Image Preparer](Image-Preparer), which cleans up training
images. Since 1.6.0: [RulZ Image Crawler](Image-Crawler), which finds the pictures you describe on a website or in a
folder. Every app lives in this repository: its source in `apps/`, its downloads on
this repository's Releases page and its guide in this wiki.

## Get it

Download `RulZ-AI-Tools-Suite-Setup-<version>.exe` from the
[Releases page](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/releases/latest) and run it. Once installed, the
launcher keeps itself up to date (see [Settings and Launcher Updates](Settings-and-Launcher-Updates)).

## The apps

| App (guide) | Category | What it does |
| --- | --- | --- |
| [RulzTrainer](RulzTrainer) | AI Training | LoRA trainer for MOSS-Image, FIBO 2.0, Krea 2, Qwen-Image 2.1, FLUX 3 Klein, FLUX.2 Klein 9B, Ideogram 4, MiniMax H3, P-H3-Image, MiniMax-H3-Image and the PAN 2 video model, with a guided WebUI |
| [Rulz Training Captioner](Training-Captioner) | AI Training | Captions image datasets with a local vision LLM |
| [RulZ LLM Suite](LLM-Suite) | LLM | Local LLMs with llama.cpp: models, chat, MCP tools, API server, reverse engineering |
| [RulZ Coding Agent](Coding-Agent) | LLM | Describe an app in plain English and a local model builds it |
| [RulZ Image Organizer](Image-Organizer) | Photos | Offline face grouping and search for your photo library |
| [RulZ Image Tournament](Image-Tournament) | Photos | Finds your favorite image, two at a time |
| [RulZ Simple Video Clip Extractor](Clip-Extractor) | Video | Frame-accurate clips with lossless cuts, NVENC export and distortion repair |
| [RulZ Image Crawler](Image-Crawler) | Photos | Crawls a website or folder and keeps the images that match your description |
| [RulZ Image Preparer](Image-Preparer) | AI Training | Cleans up training images (color noise, JPEG damage, lost detail) and crops them to what you describe with AI |
| [RulZ Image Grid](Image-Grid) | Photos | Arranges pictures into a labelled grid and saves it as one PNG or JPG |
| [RulZ Huggingface Manager](HF-Manager) | AI Training | Manages your Hugging Face models, datasets, spaces and buckets: browse, upload, download, move, copy and rename files, and send models straight to a vast.ai instance |

Every app's source is in [apps/](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/tree/main/apps) in this repository, and its downloads are on the [Releases page](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/releases) (tagged with the app's name).

## Pages

- [Installing and Updating Apps](Installing-and-Updating-Apps): install, launch, update, Update all, repair, uninstall
- [Prerequisites](Prerequisites): Python, FFmpeg, Git, GPU drivers, and how the launcher installs them
- [Settings and Launcher Updates](Settings-and-Launcher-Updates): every setting, dark and light mode, how the launcher updates itself, release history
