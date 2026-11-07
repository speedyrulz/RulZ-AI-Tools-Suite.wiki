# Settings and Troubleshooting

## Settings

Click **Settings** at the top.

| Section | What's there |
| --- | --- |
| Hugging Face access token | Paste a token and **Save & test**, **Test current token**, **Import** from `hf auth login` or `HF_TOKEN`, **Remove saved token**. Shows who you're signed in as, the token's permission and your organizations. |
| Downloads | The folder **Download to my download folder** saves into, with buttons to pick it and to open it. |
| Appearance & behaviour | **Look**: Dark or Light (same as the sun / moon button). Show hidden files (names starting with `.`). Show "last modified" for repo files (slower on big folders). Rows per page. |
| Server | The port (8765) and who can reach the app. Changes apply the next time you start it. |

**Keep "Listen on" at "This computer only".** "Whole network" lets anyone on your network use the app, and with it
your token.

## Where things are kept

| What | Where |
| --- | --- |
| Settings and token (Windows) | `%APPDATA%\RulZ-HF-Manager\settings.json` |
| Settings and token (WSL / Linux) | `~/.config/rulz-hf-manager/settings.json`, readable only by you |
| The program (launcher install) | `%LOCALAPPDATA%\Programs\RulZ AI Tools\RulZ Huggingface Manager` |

Windows and WSL keep separate settings, so add the token once in each. Downloads into the download folder include a
small `.cache\huggingface` folder that lets the next download skip unchanged files.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| "Your token was rejected (401)" | The token was deleted or mistyped. Make a new one and **Save & test**. |
| "Permission denied (403)" | The token is read-only, or has no access to that organization. Use a **Write** token. |
| Signed in, but it stopped working after a few weeks | You were using the temporary login from `hf auth login`. Save a regular access token in Settings. |
| "This repository is gated" | Accept the repo's terms on huggingface.co first. |
| "Rate limited by the Hub (429)" | Wait a minute and try again. |
| A private repo isn't in My Hub | Check **Namespace** (your account or the organization), and that the token can see it. |
| The browser didn't open | Open <http://localhost:8765> yourself. If port 8765 was busy, the console window shows the port it used instead. |
| Nothing happens in the page | The console window was closed, which stops the app. Launch it again. |
| A huge upload through the browser is slow or fails | Use **Upload ▸ Files or folders from this computer**: it reads from disk instead. |
| Under WSL, a Windows path isn't found | Paste it as is (`C:\Users\…`): it's converted to `/mnt/c/…` automatically. |

Still stuck? [Open an issue](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/issues) with what you did and the
message you got.
