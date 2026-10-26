# RulZ LLM Suite

RulZ LLM Suite is a Windows desktop app for running large language models on your own computer. It keeps a library of your GGUF model files, loads them into **your own [llama.cpp](https://github.com/ggml-org/llama.cpp) build**, and adds a chat interface, MCP tool calling and a local OpenAI- and Anthropic-compatible API on top. It is modelled on LM Studio's feature set and open source under the MIT License.

| Dark (default) | Light |
| --- | --- |
| ![Chat in the dark theme](https://raw.githubusercontent.com/speedyrulz/rulz-llm-suite/master/docs/screenshots/chat-dark.png) | ![Chat in the light theme](https://raw.githubusercontent.com/speedyrulz/rulz-llm-suite/master/docs/screenshots/chat-light.png) |

<sub>Screenshots use demo content: made-up chats and header-only model files.</sub>

## What you can do

- **Manage models** — point the app at a folder; it finds every `.gguf`, reads its metadata, and pairs vision projectors and draft heads with the right model. → [Model Library](Model-Library)
- **Load models your way** — context length, GPU offload and split, flash attention, KV-cache quantization, speculative decoding and more, with a memory estimate before you load. → [Loading Models](Loading-Models)
- **Chat** — streaming replies, reasoning blocks, Markdown and code, image and file attachments, editing and branching, presets, and a context meter. → [Chat](Chat)
- **Hand off long chats** — when a chat nears the context limit, the model writes a summary and a new chat carries on from it. → [Chat](Chat#handoff-to-a-new-chat)
- **Use tools through MCP** — connect MCP servers, approve each call, and let the model load only the tools it needs from large servers. → [MCP Tools](MCP-Tools)
- **Serve a local API** — OpenAI- and Anthropic-compatible endpoints that load models on request and unload them when idle. → [Local API Server](Local-API-Server)

## Start here

1. [Getting Started](Getting-Started) — install the app and load your first model.
2. [Building the Engine](Building-the-Engine) — get a `llama-server.exe` build for your GPU.
3. [Troubleshooting](Troubleshooting) — the problems people actually hit, and their fixes.

All pages are listed in the sidebar. [Keyboard Shortcuts](Keyboard-Shortcuts) and [Settings and Data](Settings-and-Data) are reference pages; [Development](Development) is for people building from source.

## Status and roadmap

Download the latest installer from the [Releases page](https://github.com/speedyrulz/rulz-llm-suite/releases/latest). The app is young and moves quickly, so check the release notes when you update.

Planned next:

- **Discover** — search Hugging Face for GGUF models, pick a quantization that fits your GPUs, and download it into your models folder.
- **RAG** — chat with your documents using an embedding model.
- **A command-line tool** — load, unload and serve models from a terminal.

Found a bug or want a feature? Open an [issue](https://github.com/speedyrulz/rulz-llm-suite/issues).
