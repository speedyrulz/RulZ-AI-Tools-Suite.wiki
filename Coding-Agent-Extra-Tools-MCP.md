# Extra Tools (MCP)

Tool servers you set up in RulZ LLM Suite (on its **MCP** page, saved in `%APPDATA%\RulZ LLM Suite\mcp.json`) work in the Coding Agent too, with nothing to set up twice. An example is [REA](https://www.npmjs.com/package/rea-agents) for reverse engineering.

**Settings → Extra tools** lists them and shows whether each is running. **Start now** starts them. Otherwise they start the first time the agent needs one.

Ask for them by name: "use REA to study the app in C:\Apps\Viewer".

## Recording tasks for reverse-engineering training

**Settings → Record tasks for reverse-engineering training** (off by default) has RulZ LLM Suite record each task exactly as the model saw it, for fine-tuning the model to get better at reverse engineering. The tasks show on the Suite's [Reverse Engineering](LLM-Suite-Reverse-Engineering#sessions-from-other-apps) page, labelled *RulZ Coding Agent*. Grade them there and export the good ones as `train.jsonl`.

- Each model turn carries an `x-rulz-re-session: agent-<task id>` header. The task's title, project folder and request are sent once.
- The agent's note-tidying summaries are not recorded.
- Needs RulZ LLM Suite 0.13.0 or later; older versions ignore it. Leave it off for normal coding.
- The Suite's built-in **calc** tool and RE instructions are only in the Suite's own Reverse Engineering mode. To give the agent calc, add it to `mcp.json`.

## How tools are offered

Some servers have hundreds of tools (REA alone has 207, about 240K tokens of descriptions), so none are sent up front. Instead, the model gets two tools:
- `find_tools` searches the available tools by keyword.
- `load_tools` loads the ones it needs, which are offered from the next step.

Loaded tools may use 15% of the context. When they'd go over that, the oldest are unloaded first. The servers' own advice to the model is added to the system prompt.

## Approvals

- A server's ordinary tools ask **once per task**, with an **Allow for this task** option.
- Tools the server marks as **destructive** (running or instrumenting programs, installing to a phone, and so on) ask separately, every time.
- **Hands-off** skips the question only for ordinary tools.
