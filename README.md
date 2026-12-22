![tandem pack+ — two computers share a note over a bridge](assets/relay.webp)

**Give your AI chats a shared notebook.** Pick the apps you use. Paste one prompt into each. When you open a fresh chat, it can pick up the last unfinished task without asking you to explain the whole project again.

[Pick a team](#pick-a-team) · [Try a handoff](#try-a-handoff) · [Manage usage](protocol/USAGE.md) · [Troubleshooting](#troubleshooting)

## Why a bridge?

You ask one chat to check a draft. Another chat revises it. When you come back tomorrow, which version did the first chat actually check?

Tandem Pack+ keeps those answers in plain Markdown. Each chat owns a short log. One Manager keeps the shared task list current. You choose what crosses between providers. You can try it with one chat and a notes app.

## Start in 60 seconds

Reviewing a ZIP? [Check the export](QA.md) first. A draft link must include its branch or commit. A root link opens the default branch.

**Using Claude, ChatGPT and Gemini for the first time?** [Start with the three-chat walkthrough](presets/claude+chatgpt+gemini.md#first-run). Claude becomes Manager. You need no existing manager, connectors or paid tools.

Copy this repository's address. Paste it into a chat with the message below. Swap in your apps.

> Set up tandem-pack-plus for Claude, ChatGPT and Gemini. Use README and SETUP as reference. Ask only for missing choices. Return the base prompts, an empty bridge and one log per agent. Start in paste mode. Keep the files private.

If your chat can't open links, use the table. Copy the blocks under **Startup prompts** in the matching file. Stop at **Add-ons** unless you want a helper.

## Pick a team

| Your base apps | Open this preset | Sole bridge owner |
|---|---|---|
| Claude | [solo-claude](presets/solo-claude.md) | Claude |
| ChatGPT | [solo-chatgpt](presets/solo-chatgpt.md) | ChatGPT |
| Gemini | [solo-gemini](presets/solo-gemini.md) | Gemini |
| Claude + ChatGPT | [claude+chatgpt](presets/claude+chatgpt.md) | Claude |
| Claude + Gemini | [claude+gemini](presets/claude+gemini.md) | Claude |
| ChatGPT + Gemini | [chatgpt+gemini](presets/chatgpt+gemini.md) | ChatGPT |
| Claude + ChatGPT + Gemini | [claude+chatgpt+gemini](presets/claude+chatgpt+gemini.md) | Claude |

## Manual setup

For ChatGPT + Gemini, open [this preset](presets/chatgpt+gemini.md). ChatGPT gets Manager_CONTINUITY_LOG.md. Gemini gets Researcher_CONTINUITY_LOG.md. Both use BRIDGE.md. Start two chats, not three. If another chat handled setup, leave that setup chat idle.

1. Pick one row. Ignore add-ons until the base team works. For each app use the role name printed above its prompt as its stable agent name.
2. Create a **private** folder. Save [BRIDGE.md](templates/BRIDGE.md) once. Set Owner to the first agent's name, Manager. Copy [the log](templates/AGENT_CONTINUITY_LOG.md) once per name as NAME_CONTINUITY_LOG.md. Replace NAME with the exact name. Start each at v0.
3. Paste each prompt with that agent's log and the bridge. Start with Manager. In the other chats use the latest bridge. If a chat cannot read files, paste their text. Save each returned v1 log before continuing. Verify the name and version in the saved file. Keep long-lived rules in the prompt.
4. Ask Manager to produce one request, e.g. “Compare two generic note formats.” In solo mode switch hats. Otherwise carry the saved bridge to the assigned chat. Carry its reply lines back to Manager. Only Manager composes bridge updates.
5. Save each returned log over its own prior copy after checking the version. Verify the latest bridge and Manager v1 log are saved. Retire the old Manager chat. Paste the full Manager prompt, saved log and latest bridge in a fresh chat. Expect Manager v2 and the same task ID with its actual status. Stop the test before any real action.

For guided setup see [SETUP](SETUP.md). See the [worked day](examples/claude+chatgpt-day.md) for a full round trip.

## Try a handoff

For the ChatGPT + Gemini preset, give Manager this test. “Compare the two notes below. Which fact changed? Ask Researcher for evidence.”

- Note A — The box contains four notebooks.
- Note B — The box contains six notebooks.

![Manager saves the request. Researcher reads it and returns the evidence to Manager.](assets/handoff.svg)

For other teams, use the name assigned Researcher duties (Builder for Claude + ChatGPT). In a solo chat, switch roles and record a self-check. Otherwise pass the latest bridge and both notes to the assigned chat, then carry its proposed line back. Use the actual names, versions, task ID and next unused counter.

    Researcher.v1.1 | T1 | Researcher > Manager | READY | count changed from four to six | check both notes

Manager checks both lines and records DONE. Paste the same reply again. The revision should stay put. [See a complete worked day](examples/claude+chatgpt-day.md).

## When a limit interrupts you

Say **“Use Lean for this task.”** One chat takes one bounded pass. It saves the next step before stopping at a cap. The [usage guide](protocol/USAGE.md) covers recovery and the [capability register](models/CAPABILITIES.md) lists the limits providers actually document. The exchange meter tells you when to start a fresh chat. It cannot tell you how much allowance remains.

## Troubleshooting

| Symptom | First check |
|---|---|
| Both chats claim the same job | Pause the second chat. Check the latest owner for that task ID. |
| A chat can open the file but cannot save it | Request the complete SAVE block. Compare revisions before pasting. |
| A fresh chat asks for the whole history | Give it the prompt, log header, rules, role, active items, latest note and relevant bridge entries. |
| A second copy appears | Stop writes. Compare event IDs with the human before choosing the live copy. |
| One chat reports a quota warning | Switch to Lean. Check for shared limits before opening another tool. |

## Skills on demand

Paste the relevant playbook after a startup prompt when you need more structure. Skip the others.

| When | Playbook |
|---|---|
| Split a request and define acceptance | [Manager](skills/manager.md) |
| Verify a claim or compare sources | [Researcher](skills/researcher.md) |
| Create a draft and test it | [Builder](skills/builder.md) |
| Find defects and rank their impact | [Reviewer](skills/reviewer.md) |
| Triage or audit recurring work | [Assistant](skills/assistant.md) |
| Restart without losing work | [Handoff](skills/handoff.md) |

For format questions see [bridge](protocol/BRIDGE_SPEC.md), [log](protocol/LOG_SPEC.md), [paste mode](protocol/PASTE_MODE.md), [meter](protocol/SESSION_METER.md) and [handoff](protocol/HANDOFF.md).

## FAQ

**Do chats talk automatically?** No. File access moves data only when someone reads or writes. In paste mode you carry updates. A morning routine means “when opened.”

**Can I change the assignments?** Say “Move Writer to Researcher for this task.” Use a name present in your team. Keep Manager as the sole bridge editor. Record the override before switching.

**Where should I keep real data?** Outside this public project. Use private Drive, a private repository or a local folder. Share only the minimum needed. Never include credentials.

**What if I only have a phone?** Copy the same small text blocks between a notes app and chat. A mobile add-on needs a separate log. With Claude, add Duet for intake if available. With any base team, add Hermes as Scout for bounded observations. Use the optional prompts at the end of your preset.

**Is this a ranking?** No. Assignments are editorial defaults. See [evidence](models/CAPABILITIES.md), [roles](roles/ROLES.md), [shared rules](protocol/SHARED_RULES.md), [roadmap](ROADMAP.md) and [contributing](CONTRIBUTING.md).
