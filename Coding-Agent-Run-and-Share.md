# Run and Share

## Run my app

**Run my app** starts the project and shows its output in a panel.

<details>
<summary>More details</summary>

![Run my app panel](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/apps/rulz-coding-agent/docs/screenshots/run-my-app.png)

**Run my app** starts the project and shows its output in a panel:
- Node projects run `npm start` or `npm run dev` (with `npm install` first if the packages aren't installed yet).
- Python projects run `main.py` (or `app.py`, `gui.py` or `run.py`), with the project's `.venv` if it has one.
- Websites open `index.html` (or `public/index.html` or `src/index.html`) in your web browser.

Web servers get an **Open in browser** button. **Stop my app** in the top bar (or **Stop app** in the panel) closes it.

If the app can't tell how to run the project, the panel says so and offers **Ask the AI to work it out**, which has the agent find the command and remembers it, or **I know the command**, where you type a PowerShell command and click **Save and run**. **Show details** in the panel shows the command in use, and **Reset how to run** forgets a saved one.

Since 0.19.0 the start command is checked like the agent's own commands. One the agent would refuse is never started or saved, whoever wrote it, and the panel asks for the right one. One the AI worked out is also turned down when it hides what it runs, and a page it names must be an `.html` file in the project. When a saved command carries a risk the agent would normally ask about (such as installing something for the whole PC), the notice that saves it names that risk.

</details>

## Fix this

When the running app stops with an error, or prints one while it runs, **Fix this** appears in the panel. It stops the app and hands the error to the agent to find and fix. It's greyed out while a task is running.

## Share my app

**Share my app** packages the project into one file you can give to other people:

| Project | Result |
| --- | --- |
| Electron app | a single portable `.exe` (electron-builder) |
| Python app | a single `.exe` (PyInstaller, one file) |
| Website | a `.zip` |

Click **Package it** to confirm. A running app is stopped first. The file goes in the project's `dist` folder, and the first time the agent may need to download packaging tools. When it's done, the conversation names the file and shows a **Show in folder** button. Packaging runs commands, so it asks first at your approval level, as usual.
