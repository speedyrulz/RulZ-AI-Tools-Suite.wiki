# RulZ Coding Agent

RulZ Coding Agent is a Windows desktop app that builds software from plain English. You describe an app ("make a video upscaler with a drag-and-drop window"), and a local AI model creates the files, installs what they need, runs the app, reads the errors and fixes them. It asks for your OK before risky steps.

Everything runs on your computer. [RulZ LLM Suite](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/tree/main/apps/rulz-llm-suite) serves the model, and this app is the "hands" that edit files and run commands. There are no cloud services and no accounts.

![Conversation, Steps and Files changed](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/apps/rulz-coding-agent/docs/screenshots/conversation-dark.png)

## Start here

- [Getting Started](Coding-Agent-Getting-Started): install, connect to RulZ LLM Suite, and make your first project.
- [Projects and Tasks](Coding-Agent-Projects-and-Tasks): the conversation, steps, changed files, Undo and History.
- [Approvals and Safety](Coding-Agent-Approvals-and-Safety): what the agent asks before doing, and what it never does.
- [Model Settings](Coding-Agent-Model-Settings): switch models, and tune how the model writes, thinks and loads.
- [Phone Access](Coding-Agent-Phone-Access): let your phone connect, over Tailscale.
- [Android App](Coding-Agent-Android-App): install RulZ Coding Agent for Android, pair it, and control your projects from the phone.

## What's new

| Version | Highlights |
| --- | --- |
| Android 0.6.0 | Fixes from a review of the [Android app](Coding-Agent-Android-App): a question answered on the computer (or a second one that came meanwhile) can't get your old answer from the phone, and what you type stays in the box until it was sent. After a wrong pairing code it no longer tries again by itself (each try counts towards the computer's limit); **Try again** does. It reconnects more slowly in the background to save battery, the notification and keep-awake follow the connection, long diffs show 2,000 lines first, streaming replies redraw less, and its data is left out of Android backups. Works with older versions of this app too. |
| **0.19.0** | Fixes from a review of the app. **Safety:** more ways of hiding what a command runs are [asked about every time](Coding-Agent-Approvals-and-Safety#always-asks-every-time); the way to run your app that the AI works out is checked like its commands (not saved if it would be refused or hides what it runs), and `open:` only opens a web page in the project; the agent won't delete a folder that has a Git repository of its own. **Tasks:** stops when the model's replies keep getting cut off, tries once more with a smaller request when the server says it's too long, keeps the newest results whole in small contexts, reuses the server's prompt cache more, and tells the model when background commands stop; a task can't start while Undo is putting files back; a command that can't be stopped is given up after 5 seconds; quitting waits up to 3 seconds so the running task is saved as stopped. **[Phone access](Coding-Agent-Phone-Access#security):** wrong codes tried side by side count, web pages from other sites can't connect, and one device can't fill the slots meant for your phone. **Also:** a percentage while the server reads a long prompt, much faster diffs of big files, and a slow answer during a task no longer drops the connection. |
| Android 0.5.0 (suite) | The Android app moved into the RulZ AI Tools Suite repository and is released there as `coding-agent-android-v<version>`. Install it by scanning the QR code in the launcher (1.11.0 or later); see [Phone Access](Coding-Agent-Phone-Access#setup). Same APK as before. |
| Android 0.5.0 | [RulZ Coding Agent for Android](Coding-Agent-Android-App) gets **Reverse engineering** in the ⋮ menu: start analyse, clone and practice tasks on the computer, and see every RE session with its grade. Needs this app's 0.18.0 and RulZ LLM Suite 0.15.0. |
| **0.18.2** | [Phone access](Coding-Agent-Phone-Access#security) fix: a paired phone can no longer change the RulZ LLM Suite address. Before, a changed address would have made this computer send its LLM Suite API key to that server. The Android app's settings never offered the address, so nothing changes on the phone. |
| **0.18.1** | Fixes tasks that kept failing with "Failed to parse tool call arguments as JSON" after the model's reply was cut off in the middle of a tool call. Tasks already stuck this way carry on after updating. |
| **0.18.0** | New **[Reverse engineering](Coding-Agent-Extra-Tools-MCP#reverse-engineering-tasks)** button: analyse or clone a program, start the RE training kit's practice tasks (checked automatically when the agent finishes), and see every RE session RulZ LLM Suite knows with its grade. A new project's first screen shows a summary card too. Needs RulZ LLM Suite 0.15.0. |
| Android 0.4.0 | [RulZ Coding Agent for Android](Coding-Agent-Android-App) shows the thinking box, the Drafts readout and the thinking-budget warning, and has **Keep thinking open after the answer**. Needs this app's 0.10.0 (0.11.0 for keeping thinking open) on the computer. |
| **0.17.0** | [Expert offload (MoE)](Coding-Agent-Model-Settings#how-it-loads) under **How it loads**: keep a mixture-of-experts model's experts in system RAM and the rest on the graphics card. Needs RulZ LLM Suite 0.14.0. |
| **0.16.0** | New **Settings → [Record tasks for reverse-engineering training](Coding-Agent-Extra-Tools-MCP#recording-tasks-for-reverse-engineering-training)** (off by default): RulZ LLM Suite 0.13.0 records each task as a reverse-engineering session, to grade and export for fine-tuning. |
| **0.15.0** | Safer and more dependable. The "never do this" list can no longer be dodged by how a command is written (quotes, escape characters, aliases, line breaks, encoded scripts), every risk in a command is named, and hidden code is asked about every time. The question now starts on **Don't allow**, and **Esc** in a dialog or menu only closes it. **Undo** now also puts back files your `.gitignore` lists (such as `.env`) and works with a project inside your project. A command can no longer hang when a program it started keeps running, **Stop** works while extra tools are starting, and a damaged settings file is kept aside instead of being replaced. |
| **0.14.0** | Tasks no longer fail with a "context too large" error after you reload a model with a different context size. Faster steps (no full project scan after every edit), smoother streaming, background commands left over from a crash are cleaned up at the next start, and the phone app is no longer sent your API key. |
| **0.13.0** | [Copy, delete and run again](Coding-Agent-Projects-and-Tasks#working-with-messages) on the messages in the conversation: **Edit** or **Run again** your latest request (its file changes are undone first), **Delete** a request with its replies, or a single reply. |
| 0.12.0 | [Add a note while the agent works](Coding-Agent-Projects-and-Tasks#adding-a-note-while-it-works): it is read before the agent's next step, or right away with **Now**, which cuts the model's current reply short (running commands are never cut). |
| 0.11.0 | New setting **Keep thinking open after the answer**: the [thinking box](Coding-Agent-Projects-and-Tasks#thinking) stays open once the model starts answering instead of folding away. Off by default. |
| 0.10.0 | A [Drafts](Coding-Agent-Projects-and-Tasks#drafts) readout next to the Memory meter shows how many drafted tokens the model accepted and about how much time drafting saved, per task. When thinking is turned off (or its budget is 0) the status now says so instead of just "Thinking…", and thoughts from more kinds of servers show up. |
| 0.9.2 | Pick the [draft model](Coding-Agent-Model-Settings#draft-model-mtp): automatic, the MTP layers built into the model, or any draft file in RulZ's models folder. Needs RulZ LLM Suite 0.3.9 or later. |
| 0.9.1 | The model's [thinking](Coding-Agent-Projects-and-Tasks#thinking) is shown live in a box above each reply that folds away when it answers. |
| 0.8.0 | Thinking settings (on/off, reasoning effort, budget), GPU split with a slider per GPU, draft (MTP) tuning and a live memory estimate in [Model Settings](Coding-Agent-Model-Settings). The new load controls need RulZ LLM Suite 0.3.7 or later. |
| 0.7.0 | Model quick switch in the top bar; **Settings → Model settings** for generation and load settings ([Model Settings](Coding-Agent-Model-Settings)). Load settings need RulZ LLM Suite 0.3.5 or later. |
| 0.6.0 | [Phone access](Coding-Agent-Phone-Access) over Tailscale for RulZ Coding Agent for Android. |
| 0.5.0 | [Extra tools](Coding-Agent-Extra-Tools-MCP): tool servers (MCP) set up in RulZ LLM Suite, such as REA. |
| 0.4.0 | Memory meter, project [Notes](Coding-Agent-Notes-and-Instructions), instructions for every project, and [Share my app](Coding-Agent-Run-and-Share). |
| 0.3.0 | History panel with **Go back to before this**. |
| 0.2.0 | **Fix this** button and page checking. |

Downloads are on the [Releases](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/releases) page.
