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

## Check my app

*New in 0.28.0.* **Check my app** makes the agent run your app, try it out and tell you in plain words what works and what is broken. It changes no files: the agent isn't even given the tools that write or delete files.

<details>
<summary>More details</summary>

- For websites it opens the pages and tries the main features: add something, click, fill in a form, reload to see what was saved.
- For apps with their own window it starts them and reads their output for errors. It can't click buttons in those windows.
- Commands ask first, as usual.
- When it finds problems, the conversation shows **Fix these**. That starts a normal task that fixes them.
- If something did change while it ran (a command can do that), a warning names the files, and **Undo last task** puts them back. Changes in folders the restore point skips (such as `dist/`, caches and very large files) are not seen or undone. Without Git for Windows (a copy restore point), changes made by commands are not seen at all, and the check says so.
- Commands it started in the background are stopped when it ends.

</details>

## Trying out pages

*New in 0.28.0.* The agent's page check can now try a page out, not only look at it. It can click, type, pick an option, press a key, wait and reload, then read the page again. It does this in a hidden, sandboxed window, and the page can't send anything to the internet while it does.

<details>
<summary>More details</summary>

- One check can have up to 20 steps. The agent names buttons and fields by the labels the report lists.
- The report says what each step did, stops at the first step that fails (a hidden, disabled or covered button), lists errors after each step, and shows which text appeared or went away.
- Pop-ups (`alert`, `confirm`, `prompt`) are answered without showing anything. Links and windows that would leave the app are reported, not followed.
- A page may send data only to its own server or other servers on this computer. Requests that send data to the internet (fetch, forms, beacons, WebSockets) are blocked. Pictures, styles and scripts from the web still load.
- A whole check, steps included, takes at most 60 seconds.
- At the **careful** level the agent asks before clicking and typing in the page (see [Approvals and Safety](Coding-Agent-Approvals-and-Safety#saved-checks)). Afterwards the task's changed files are checked again, because a local server may save what a click sends it.

</details>

### Page screenshots

*New in 0.29.0.* When the model can see images, the page check can also take a screenshot. The option is not offered to a model that can't see images.

- The picture is taken after the page's steps, scaled to at most 1,280 pixels, and given to the model together with the step results.
- Only the newest screenshot of a task goes to the model. Older ones are deleted from disk and become text.
- **Check my app** and saved checks take no screenshots.
- See also [Pictures](Coding-Agent-Projects-and-Tasks#pictures) for pictures you attach yourself.

## Saved checks

*New in 0.28.0.* Once the agent gets a feature of a web app working, it can save a short check for it. After later tasks, the app runs these checks again by itself, so a feature that worked keeps working.

<details>
<summary>More details</summary>

- A check is a page (a local address or an HTML file in the project), a few steps (type, click, ...) and texts that must then be on the page, with no errors. It is saved only if it passes right away.
- After every later coding task that changes files, the app runs the project's checks, one at a time, two minutes at most each. It then posts one notice, such as "3 of 4 saved checks still work.", with a line for each broken check and for each one that could not run (the app could not start, or time ran out).
- **Fix these** starts a task that fixes the broken checks.
- **This changed on purpose** retires the checks that failed because you asked for that change.
- **Checks** in the top bar lists the checks with their last result. There you can use **Run now**, **Run all now** and **Delete**. Not while a task is running, and not from the phone.
- For pages of a server, the app uses **Run my app** when it is running (and leaves it running). Otherwise it starts the app with the Run my app command and stops it again afterwards.
- **Undo** of a task also undoes the checks that task saved or retired.
- A project keeps at most 20 checks. They are kept in the app's data, not in the project.

</details>

## Share my app

**Share my app** packages the project into one file you can give to other people:

| Project | Result |
| --- | --- |
| Electron app | a single portable `.exe` (electron-builder) |
| Python app | a single `.exe` (PyInstaller, one file) |
| Website | a `.zip` |

Click **Package it** to confirm. A running app is stopped first. The file goes in the project's `dist` folder, and the first time the agent may need to download packaging tools. When it's done, the conversation names the file and shows a **Show in folder** button. Packaging runs commands, so it asks first at your approval level, as usual.
