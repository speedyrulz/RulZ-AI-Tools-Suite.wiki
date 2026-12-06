# Projects and Tasks

A **project** is a folder on your computer. Each request you send is a **task**: the agent works on it step by step until it's done, needs your answer, or you stop it.

## Your projects

The start screen has two parts:

- **New project**: type a name and click **Create**. The folder goes in your projects folder (see [Getting Started](Coding-Agent-Getting-Started#3-the-first-run-wizard)), or click **Choose folder** to put it somewhere else. A folder of that name that already has files in it isn't reused: pick another name, or open it as an existing folder.
- **Your projects**: the projects you opened recently. Click one to open it. **Open existing folder** works on any folder, such as an app you already have. The **×** next to a project only removes it from the list; its folder is kept.

The arrow at the top left of a project goes back to this screen (not while a task is running).

## The workspace

The conversation on the left; the task's progress, its steps and the files it changed on the right.

<details>
<summary>More details</summary>

![Workspace](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/apps/rulz-coding-agent/docs/screenshots/conversation-light.png)

| Area | What it shows |
| --- | --- |
| **Conversation** (left) | What you asked and what the agent says, in plain words. |
| **Task** (top right) | Which task the Steps and Files changed show: the latest one, or pick an earlier one from the list. |
| **Plan** (right, above Steps) | *New in 0.20.0.* The agent's own checklist for a bigger task, ticked off as it goes. See [The plan](#the-plan). |
| **Steps** (right) | Each action, such as "Installing the pieces your app needs", with a status icon. Click a step to see the exact command and its output. |
| **Files changed** | Every file the task created, changed or deleted. Click one to see the changes. |
| **Memory** (under the message box) | How full the model's context is, for example "23% of 100K", using the exact token counts RulZ reports. |
| **Drafts** (next to Memory) | *New in 0.10.0.* When the model drafts tokens ahead (a [draft model or MTP](Coding-Agent-Model-Settings#draft-model-mtp)): the share of drafted tokens it accepted and about how much writing time that saved. Hidden when the task didn't draft. |
| **Model** (top bar) | The model in use and whether it's ready. Click it to switch ([Model Settings](Coding-Agent-Model-Settings)). |

While the server reads a long request (more than about 4,000 tokens), the status line shows how far it has got, for example *Reading the project notes… 40%* (since 0.19.0).

</details>

### The plan

For a longer task the agent first writes a short checklist and ticks it off as it works.

<details>
<summary>More details</summary>

*New in 0.20.0.* For a task that takes more than three or four steps, the agent first writes itself a short checklist in plain words, such as "Build the main window", "Add the buttons", "Check that it works". It shows as **Plan** above the steps, with a count like "2 of 5 done":

- a tick: done,
- a spinner: the step it is working on,
- an empty circle: not started yet.

The agent updates the list whenever it finishes a step or changes its mind, so the list can change during a task. Small tasks have no plan. The plan is saved with the task: pick an earlier task under **Task** to see its plan again.

The plan is the agent's own note of what it means to do, not proof that it was done. A step still shown as started (a dot instead of a tick) after the task ended was never ticked off; read the agent's last message and try your app.

On a long task the plan also helps the agent itself: when older parts of the conversation are [summarised](#long-conversations), it gets its unfinished checklist back, so it knows what is left.

</details>

### Drafts

With a draft model, shows how many of the model's guesses were right and how much time that saved.

<details>
<summary>More details</summary>

*New in 0.10.0.* With a draft model or built-in MTP layers, the model guesses a few tokens ahead and keeps the guesses that turn out right. The **Drafts** readout shows that for the selected task (or the latest one): the acceptance rate, for example "94% accepted", and the time saved. Hover over it for the drafted, accepted and generated token counts and the writing time. The numbers are saved with the task.

The time saved is an estimate. Until the Coding Agent has seen this model write without drafting, it shows an upper limit ("≤ 3.1 s saved"), because the server doesn't report what drafting itself costs. Turn **Speed up with a draft model** off for one task and it learns the model's plain speed, after which the figure is exact and can even say "slower" when drafting doesn't pay off.

![A changed file as a diff](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/apps/rulz-coding-agent/docs/screenshots/file-diff.png)

</details>

## PDFs

Since **0.23.0** you can attach PDFs to the message that starts a task: the paperclip in the message box, or drop them on it. Up to 10 per message, 50 MB each. The text may be empty.

- The agent reads them with its `read_pdf` tool, in parts for long ones, and can search them. It reads PDFs in the project the same way.
- Text only: scanned pages without text can't be read.
- Attached PDFs are copied into the app's data folder. Deleting the message removes them, and **Run again** keeps them. PDFs you attached but never sent are cleared after a day.
- Practice tasks don't get the tool.
- With a model on a [rented computer](Coding-Agent-Model-Settings#models-on-a-rented-computer), what is read goes there.

## Thinking

Models that reason before answering show their thinking in a box above each reply, live, folding away when they start answering.

<details>
<summary>More details</summary>

Models that reason before they answer (such as Qwen3, Gemma 4, gpt-oss or DeepSeek-R1) get a **Thinking…** box above each of their replies in the conversation:

- It **opens and fills in live** while the model thinks, so you can follow its reasoning as it works.
- It **folds away** once the model starts answering (or moves straight on to a step), and then reads **Thought process**. To leave it open instead, turn on **Settings → Keep thinking open after the answer** (since 0.11.0); you can still fold it by hand.
- **Click it** to open or close it at any time, including for earlier replies. The thinking is saved with the project's conversation.
- Models that write their thinking inline as `<think>…</think>` get the same box; that text no longer appears in the reply.
- Once thoughts start arriving, the box replaces the **Thinking…** status line, so it isn't shown twice.
- If thinking is turned off for the model, or its **Thinking budget** is 0, nothing is thought, and the status says *Working… (thinking is off in the model settings)* instead (since 0.10.0).
- The thinking is **only shown to you**. It is never sent back to the model, so it doesn't use up the model's memory.

Coder models usually don't think, so they show no box. To turn thinking on or off or limit how long it lasts, see [Model Settings → Thinking](Coding-Agent-Model-Settings#thinking). The [Android app](Coding-Agent-Android-App) shows it too, since its 0.4.0.

</details>

## Adding a note while it works

Type while a task runs and the note reaches the agent before its next step.

<details>
<summary>More details</summary>

Since 0.12.0 you can type in the message box while a task runs, for example to say "use blue" or to tell it something it is thinking about that you already know.

- **Enter** (or **Add note**) puts the note in the conversation **before the agent's next step**. Until then it waits above the message box, where **×** cancels it.
- **Ctrl+Enter** (or **Now**, or the arrow on a waiting note) also **cuts the model's current reply short**, so the note applies at once. The cut reply stays in the conversation, and the agent gets a quote of its thinking so far with your note, so it carries on instead of starting over.
- A command or tool that is running is **never** cut by a note; the note goes in as soon as it finishes. Only **Stop** ends a running command.
- Notes show in the conversation where the agent read them, marked *Note added while I was working* (or *stopped my reply to add this*).
- A note sent while the agent is writing its final answer makes it keep going, so it can act on the note.
- If the task ends before a note was read, a notice shows the note that wasn't sent.

When the agent asks you a question, the box answers the question instead.

</details>

## Working with messages

Hover a message to copy it, or edit and re-run your latest request.

<details>
<summary>More details</summary>

Since 0.13.0, hover a message in the conversation for its buttons. They are unavailable while a task runs (except Copy).

- **Copy** copies the text of your request or of the agent's reply (without its thinking).
- **Edit** and **Run again** appear on your latest request. Edit lets you change the wording first. If that task changed files, they are put back first (the same as **Undo last task**) and a notice says so; if there is no restore point, the agent refuses instead of dropping your changes. History keeps the first try, marked as undone.
- **Delete** on a request removes it, the notes you added while it ran and the agent's replies from the conversation, and the agent forgets them. History still lists the task and its steps. A request whose file changes are still in your project can't be deleted: undo it first, or the agent would forget what it did to your files. Notes are deleted with their request.
- **Delete** on a reply removes just that reply. The steps it took stay.

Deleting asks for confirmation and can't be undone.

</details>

## Stopping

**Stop** or **Esc** stops the task right away, even in the middle of a command, and kills the command's whole process tree. Whatever was done so far is kept, and **Undo last task** can remove it.

**Esc** in an open dialog or menu only closes it; it stops the task only when nothing else is open (since 0.15.0).

## Undo and History

**Undo last task** puts the project back as it was before the last task; **History** can take it back to before any earlier task.

<details>
<summary>More details</summary>

- **Undo last task** puts the project back exactly as it was before the last task, after you confirm. Press it again to go further back. If **Run my app** is running, it is stopped first.
- **History** lists the project's tasks (the latest 60), newest first, with when it ran, how many files it changed, and whether it was stopped, didn't finish or was undone. Click a task to see its steps and changed files. **Go back to before this** on any task puts the project back to how it was then. It undoes that task and every later one in a single step, after a confirmation that lists them.

The agent is told what was undone at the start of its next task.

Your own Git repositories are never touched: restore points live in a private repository in the app's data folder, not in a `.git` inside your project. `node_modules`, `dist`, `.venv`, `target` and files over 50 MB are left out.

Since 0.15.0:
- Your project's `.gitignore` doesn't decide what is kept, because it often lists files that matter, such as `.env` or a data folder. Only a whole ignored folder with more than 1,000 files or 100 MB (build output) stays out.
- Files are put back byte for byte: `.gitattributes` can't change their line endings.
- A folder inside the project that has a Git repository of its own (after `git init web` or `cargo new app`) is covered file by file, and its own `.git` is left alone.

Since 0.19.0:
- The agent won't delete a folder that has a Git repository of its own (its files can still go one by one).
- A new task can't start while Undo, **Go back to before this** or a redo is putting files back.
- Without Git for Windows, the files the agent changes with its file tools are copied aside before it changes them; what its commands change can only be undone with Git installed. The Undo notice says so.

</details>

## When the agent gets stuck

The agent pauses and asks whether to keep going, try another way, or stop when it:
- makes the same call three times in a row (updates to its [plan](#the-plan) in between don't count as something different),
- only updates its plan four times in a row without doing any work (since 0.20.0),
- fails five times in a row, or
- reaches the step limit (40 by default; change it in **Settings → Show details → Most steps per task**).

Choose **Keep going**, **Try another way** (you can type what to try instead) or **Stop**. At the step limit the choice is only **Keep going**, which allows the same number of steps again, or **Stop**.

## Long conversations

Requests stay under about 80% of the model's context. Older tool results are shortened first. If that isn't enough, older turns are summarised. Your current task, the safety rules and your [Notes](Coding-Agent-Notes-and-Instructions) are never dropped. If the model is loaded with 16K context or less, the agent says once that bigger projects need more. You can raise it in [Model Settings](Coding-Agent-Model-Settings#how-it-loads).
