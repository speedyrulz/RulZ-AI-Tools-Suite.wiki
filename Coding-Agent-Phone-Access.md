# Phone Access

With [RulZ Coding Agent for Android](https://github.com/speedyrulz/rulz-coding-agent-android), you can watch and control your projects from your phone: give it tasks, answer approvals, follow the steps and changed files, run your app, and undo. Since 0.3.0 it can also switch models and change [Model Settings](Coding-Agent-Model-Settings), and since 0.3.1 pick the draft model. Everything still runs on the computer.

## Setup

1. Install [Tailscale](https://tailscale.com) on the computer and the phone, signed in to the same account.
2. In **Settings → Phone access**, turn on **Let my phone connect**. The first time, Windows may ask whether RulZ Coding Agent may use your networks. Allow it, or the phone can't connect.
3. Scan the QR code with the phone's camera. Or, in the app, tap **Add computer** and type the address, port and pairing code.

Settings lists the phones connected now. This window follows what the phone opens, closes or undoes.

## Security

- The app listens only on this computer's Tailscale address (port 7420), so only your own devices can reach it.
- Each connection needs the pairing code. After 10 wrong codes, that device is locked out for 10 minutes.
- **Make a new code** disconnects every phone using the old one.
- The phone can do what this window does, except change phone access, the RulZ LLM Suite address and API key, or open dialogs, the browser or Explorer on the computer.
