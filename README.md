# tandem-pack-plus

Give each AI a job. Let the next chat see what actually happened. You can use this with one chat, two different providers or a team of three. The only state you need is a private folder of Markdown files.

<!-- visual later -->

## 60-second start

Copy the address of this repository. Paste it into one chat with this message. Change the AI names to match yours.

> Set up tandem-pack-plus with ChatGPT and Gemini. Use the linked README and SETUP as reference for this task. Ask only for missing setup choices. Give me the matching preset, every startup prompt, an empty bridge, one log per agent and a first-day check. Use paste mode unless access is proven. Do not publish anything.

If the chat cannot open links, pick a row below. Open the preset on GitHub, copy only the base blocks under Startup prompts (stop before Add-ons) into separate fresh chats and use the manual steps below. No download or account linking required for paste mode.

| Your base apps | Open this preset | Sole bridge owner |
|---|---|---|
| Claude | [solo-claude](presets/solo-claude.md) | Claude |
| ChatGPT | [solo-chatgpt](presets/solo-chatgpt.md) | ChatGPT |
| Gemini | [solo-gemini](presets/solo-gemini.md) | Gemini |
| Claude + ChatGPT | [claude+chatgpt](presets/claude+chatgpt.md) | Claude |
| Claude + Gemini | [claude+gemini](presets/claude+gemini.md) | Claude |
| ChatGPT + Gemini | [chatgpt+gemini](presets/chatgpt+gemini.md) | ChatGPT |
| Claude + ChatGPT + Gemini | [claude+chatgpt+gemini](presets/claude+chatgpt+gemini.md) | Claude |

## Manual setup in five steps

For ChatGPT + Gemini, open [this preset](presets/chatgpt+gemini.md). ChatGPT gets Manager_CONTINUITY_LOG.md. Gemini gets Researcher_CONTINUITY_LOG.md. Both use BRIDGE.md. Start two chats, not three. If another chat handled setup, leave that setup chat idle.

1. Pick one row. Ignore add-ons until the base team works. For each app use the role name printed above its prompt as its stable agent name.
2. Create a **private** folder. Save [BRIDGE.md](templates/BRIDGE.md) once. Set Owner to the first agent's name, Manager. Copy [the log](templates/AGENT_CONTINUITY_LOG.md) once per name as NAME_CONTINUITY_LOG.md. Replace NAME with the exact name. Start each at v0.
3. Paste each prompt with that agent's log and the bridge. Start with Manager. In the other chats use the latest bridge. If a chat cannot read files, paste their text. Keep long-lived rules in the prompt.
4. Ask Manager to produce one request, e.g. “Compare two generic note formats.” In solo mode switch hats. Otherwise carry the saved bridge to the assigned chat. Carry its reply lines back to Manager. Only Manager composes bridge updates.
5. Save each returned log over its own prior copy after checking the version. Ask a fresh Manager chat to identify the open task using the saved files. Expect v2 and the same task ID. Stop the test before any real action.

For guided setup see [SETUP](SETUP.md). See the [worked day](examples/claude+chatgpt-day.md) for a full round trip.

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
