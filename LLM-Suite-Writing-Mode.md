# Writing Mode

The **Writing** page (`Ctrl+7`, or **Writing** in the left rail) is for writing a novel with a local model. You write; the model drafts, continues and rewrites when you ask, and nothing it writes goes into your text until you accept it.

New in 0.21.0. Not yet tried with a real model.

## Projects

A project is a plain folder of Markdown files, so you can also open it in Obsidian, VS Code or a sync client while LLM Suite is open.

| In the folder | What it is |
| --- | --- |
| `manuscript/` | One Markdown file per scene. |
| `bible/` | One Markdown file per story-bible entry. |
| `style.md` | Your style notes; they go into every request. |
| `outline.json`, `project.json` | The outline and the project settings. LLM Suite keeps these; edit them by hand only if you know the format. |
| `.rulz/` | History snapshots, the unsaved-text journal and the trash. |

Projects live in `Documents\RulZ Novels` unless you pick another folder in **Settings → Writing**. Use **New project**, a recent project, or **Open folder…** on the left of the page.

## Outline

Chapters hold scenes. Each scene has a title, **beats** (what happens), a **POV** character, the characters **present**, a target word count, a status and a summary. Add, rename, reorder (drag, or the up and down buttons) and delete chapters and scenes in the tree. Files in `manuscript/` that are not in the outline are listed with **Add to outline**.

- **Plan chapters** asks the model for a chapter plan of the book; **Plan scenes** asks for the scenes of one chapter.
- **Summarize** writes a scene's summary from its text, or a chapter's from its scene summaries. A summary is marked out of date when the scene's text changes.

Each of these comes back as a card with **Accept**, **Edit** and **Reject**; only **Accept** changes the outline. Names the model gives that are not in your story bible are shown on the card and left out.

## Story bible

Entries for characters, places, objects and anything else, each with a name, aliases, keyword triggers, a priority and an **Always include** switch. An entry is put into a request when:

- it is set to **Always include**, or it is the scene's POV or one of the characters present;
- its name, an alias or a trigger appears in the scene's beats, the text before the cursor, the selection or your note (whole words, any letter case);
- it was used earlier in the same scene;
- another included entry mentions it (at half priority).

## The editor

Scene text is Markdown with soft wrap. `Ctrl+F` searches. The toolbar has:

| Action | What it does |
| --- | --- |
| **Draft scene** | Writes the scene from its beats (when the scene is empty). |
| **Continue** | Writes on from the cursor. |
| **Rewrite** | Rewrites the selection: **Tighter**, **More vivid**, **Different tone…**, **Show, don't tell** or **Custom…** with your own note. |
| **Expand** / **Condense** | Makes the selection longer or shorter. |
| **Dialogue** | Writes dialogue for the current beat. |

Add a note for the model, and ask for up to four alternatives. The result shows as a pending change, with **Accept** or **Reject** for each change, **Accept all** and **Reject all**, and a tab for each alternative. The text cannot be edited while a change is pending; if it changed some other way since the request was sent, **Accept** is refused and you can regenerate. **Stop** ends a request.

## Side panel

`Ctrl+B` shows or hides it.

- **Scene**: the scene's title, beats, POV, present, target words, status and summary.
- **Context**: what the last request was made of: each part's tokens against its share of the context, the bible entries included and why, and what was shortened or left out to fit. A request that does not fit is not sent.
- **Project**: title, a point-of-view and tense line, the model (the active chat model or a loaded one), sampling (including [Repetition and variety](LLM-Suite-Chat#repetition-and-variety)), adapters, the token budget and `style.md`.

## How a request is put together

A novel does not fit in a model's context, so each request is assembled, in this order: system text with your style notes, always-included entries, the story so far (summaries of earlier chapters and scenes), this scene, the other entries that matched, the latest text, and the task. The parts at the start change least, so llama-server can reuse its prompt cache between requests. The latest text is taken in steps, so it does not shift with every new paragraph.

## Your text is kept safe

- Saves are atomic: a crash or a full disk never leaves half a file.
- Unsaved text is journalled a few hundred milliseconds after each edit. After a crash, the page offers **Restore** or **Discard**.
- If another program changed a file you are editing, a banner offers **Reload from disk** or **Keep mine**; keeping yours first stores the other version in history.
- **History** lists snapshots of each file, with a preview and **Restore**.
- Deleted scenes, chapters and entries go to **Trash** in the project, where **Restore** puts them back. **Empty trash** moves them to the Windows Recycle Bin.
- If `project.json` or `outline.json` cannot be read, the project opens read-only with a message and **Show in folder**, and nothing is written until the file is fixed.
- Closing the window or quitting first saves or journals the open text.

## Coming next

A consistency check, tracked state per scene (who knows what, where things are), character interviews and voice notes; then recording of your choices for fine-tuning data and a writing benchmark.
