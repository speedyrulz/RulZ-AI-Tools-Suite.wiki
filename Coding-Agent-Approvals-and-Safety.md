# Approvals and Safety

![Approval prompt before a command](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/apps/rulz-coding-agent/docs/screenshots/approval.png)

## Approval levels

Choose a level in the first-run wizard or in **Settings → When should I ask you first?**

| Level | Asks before |
| --- | --- |
| Careful | every file change and every command |
| **Balanced** (default) | every command and every delete. File edits run freely, because Undo covers them. |
| Hands-off | deletes and risky commands only |

## Always asks, at every level

- deleting anything (deleted files go to the Recycle Bin)
- installing software for the whole computer
- using admin rights
- touching anything outside the project folder
- changing Windows settings
- closing other programs
- sending anything to the internet (`git push`, publishing)

When a command does several of these, the question names them all, and **Allow for this task** covers only those (since 0.15.0).

## Always asks, every time

Code that is hidden or put together while it runs can't be checked before it runs, so it is asked about every time, even after **Allow for this task** (since 0.15.0): encoded scripts (`powershell -enc …`), `Invoke-Expression`/`iex`, a command whose name is built from pieces, and programs or scripts downloaded from the internet.

## Always refuses

The agent refuses these and explains why:
- formatting disks
- deleting outside the project
- editing the registry
- turning off security software
- shutting down the PC
- downloading and running scripts unchecked

It sees through how a command is written: quotes, escape characters (`` ` `` and `^`), aliases, line breaks, typographic dashes and encoded scripts (since 0.15.0).

## The question itself

The question starts on **Don't allow**, and its buttons wait a moment before they work, so a key you press while typing can never approve anything. **Esc** or closing the question means no.

## Built-in guards

- **Path guard:** file tools only work inside the project folder. `..`, absolute paths elsewhere, and links that lead out are rejected. Files inside `.git` folders can't be written, under any name (including Windows short names like `GIT~1`).
- **Commands** run in PowerShell in the project folder, with a time limit (10 minutes by default; change it in **Settings → Show details**). If PowerShell finishes but a program it started keeps running and holding on to its output, that program is stopped after a few seconds and the agent is told to start it as a background command instead, so a command can't hang.
- **Page checks** open only local pages or the project's own HTML files, in a hidden, sandboxed window. Internet addresses, downloads, pop-ups and permission requests are blocked.
- **Extra tools:** a tool server's ordinary tools ask once per task (with **Allow for this task**), and tools the server marks as destructive ask every time. See [Extra Tools (MCP)](Coding-Agent-Extra-Tools-MCP).
