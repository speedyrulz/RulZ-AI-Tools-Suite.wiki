# Run and Share

## Run my app

![Run my app panel](https://raw.githubusercontent.com/speedyrulz/RulZ-AI-Tools-Suite/main/apps/rulz-coding-agent/docs/screenshots/run-my-app.png)

**Run my app** starts the project and shows its output in a panel:
- Node projects run `npm start` or `npm run dev`.
- Python projects run `main.py`.
- Websites open `index.html`.

Web servers get an **Open in browser** button. If the app can't tell how to run the project, it asks the agent and remembers the answer.

## Fix this

When the running app crashes or prints an error, **Fix this** stops it and hands the error to the agent to find and fix.

## Share my app

**Share my app** packages the project into one file you can give to other people:

| Project | Result |
| --- | --- |
| Electron app | a single portable `.exe` (electron-builder) |
| Python app | a single `.exe` (PyInstaller, one file) |
| Website | a `.zip` |

When it's done, the conversation names the file and shows a **Show in folder** button. Packaging runs commands, so it asks first at your approval level, as usual.
