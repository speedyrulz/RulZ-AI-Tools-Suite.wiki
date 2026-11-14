# Phone Access

With [RulZ Coding Agent for Android](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/tree/main/apps/rulz-coding-agent-android), you can watch and control your projects from your phone: give it tasks, answer approvals, follow the steps and changed files, run your app, and undo. Since 0.3.0 it can also switch models and change [Model Settings](Coding-Agent-Model-Settings), since 0.3.1 pick the draft model, and since 0.4.0 show the model's thinking and the Drafts readout. Everything still runs on the computer.

## Setup

0. Install the app on the phone: on the RulZ AI Tools Suite launcher's home page (1.11.0 or later), or in the **Phone app** card on the RulZ Coding Agent page there, scan the QR code with the phone's camera, open the link to download the APK, then open the APK to install it (allow installing from that source when Android asks). The code always points at the newest release; **Copy link** copies the same download link. The APKs are also on the suite's [Releases](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/releases) page, tagged `coding-agent-android-v<version>` (versions before 0.5.0 are in the archived [old repository](https://github.com/speedyrulz/rulz-coding-agent-android/releases)).
1. Install [Tailscale](https://tailscale.com) on the computer and the phone, signed in to the same account.
2. In **Settings → Phone access**, turn on **Let my phone connect**. The first time, Windows may ask whether RulZ Coding Agent may use your networks. Allow it, or the phone can't connect.
3. Scan the QR code with the phone's camera. Or, in the app, tap **Add computer** and type the address, port and pairing code shown next to the QR code (the eye button shows the code).

If Tailscale isn't connected on the computer, Settings says so instead of showing the QR code, and keeps checking until it is.

Settings lists the phones connected now. This window follows what the phone opens, closes or undoes.

## On the phone

Since RulZ Coding Agent for Android [0.4.0](https://github.com/speedyrulz/rulz-coding-agent-android/releases/tag/v0.4.0):

- **Thinking**: the model's thoughts show live in a **Thinking…** box above its reply, as [on the computer](Coding-Agent-Projects-and-Tasks#thinking), and fold away into **Thought process** when it answers. Tap to open or close. When thinking is off or its budget is 0, the status says "Working… (thinking is off in Model settings)". Needs RulZ Coding Agent 0.10.0 on the computer.
- **Keep thinking open after the answer** (phone **Settings**): the same setting as on the computer, so changing it on either side changes both. Needs RulZ Coding Agent 0.11.0.
- **Model settings** warns that a thinking budget of 0 skips thinking, so no thoughts will show.
- **Reverse engineering** (since [0.5.0](https://github.com/speedyrulz/RulZ-AI-Tools-Suite/releases/tag/coding-agent-android-v0.5.0)), in the **⋮** menu and on a card on a new project's first screen: the same **Start**, **Practice** and **Done** tabs as [on the computer](Coding-Agent-Extra-Tools-MCP#reverse-engineering-tasks). Type the target's path or browse the computer's folders. Needs RulZ Coding Agent 0.18.0 and RulZ LLM Suite 0.15.0.
- **Drafts** on the **Steps** tab: when a task used a draft model (MTP), the share of drafted tokens the model accepted and about how much time that saved, as in the [Drafts](Coding-Agent-Projects-and-Tasks#drafts) readout. Tap it for the counts. Needs RulZ Coding Agent 0.10.0.

## Security

- The app listens only on this computer's Tailscale address (port 7420), so only your own devices can reach it.
- Each connection needs the pairing code. After 10 wrong codes, that device is locked out for 10 minutes. Since 0.19.0 codes tried side by side, over several connections at once, count too.
- Since 0.19.0 web pages from other sites can't connect (only the phone app and programs without a web page), and one device can't hold more than 8 connections waiting for the code, so it can't keep your phone out.
- The phone app (since 0.6.0) doesn't try again by itself after a wrong code, since every try counts towards that limit: press **Try again** on its banner once the code is right. Its data, including the pairing code, is left out of Android backups.
- **Make a new code** disconnects every phone using the old one.
- The phone can do what this window does, except change phone access, the RulZ LLM Suite address and API key, or open dialogs, the browser or Explorer on the computer. Before 0.18.2 the computer still accepted an address sent from the phone (the Android app never offered it), so update if you use phone access.
