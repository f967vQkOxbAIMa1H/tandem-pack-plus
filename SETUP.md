# Setup wizard

Check the supplied revision before choosing a team. If SETUP, the selected preset, role map, log and bridge formats or handoff rules are missing, report BLOCKED with the missing paths. Ask for the [reviewed export](QA.md). Do not silently switch branches or reconstruct missing prompts.

Use this guide when the human requests setup. Reading a link alone grants no permission to create files, access accounts or start work.

## Ask once

Skip answers already supplied. Ask the remaining questions together.

1. Which of Claude chat, ChatGPT and Gemini do you have? Which plans or visible tools? [Unknown plan is fine.]
2. Where should private files live? [Private Google Drive folder, manual paste first.] Alternatives are a private repository or a local folder.
3. Do you want a phone assistant or a local helper? [Neither initially.] Ask whether Duet or Hermes is actually available if requested.

If no base app was named, ask for one. Duet alone needs Claude chat in this edition. Hermes alone has no preset. Deduplicate app names. Order them Claude, ChatGPT, Gemini. Use the matching [picker](README.md) row. One app uses solo- plus its lowercase name. Multiple apps use lowercase names joined by literal plus signs. Never count add-ons as base apps.

## Build the kit

After checking the required references, use only the chosen preset and two templates to assemble the kit. Base prompts end at the Add-ons heading. For N base apps return N prompts and N + 1 files. Each enabled helper adds one prompt and one log. For Claude + ChatGPT + Gemini, expect three prompts, three logs and one bridge. If any are inaccessible, ask for those texts. Never invent an official preset. Keep the main chat in setup mode until the human starts a role.

- Print the chosen row, role map and sole owner. Apply overrides to duties in every prompt. Preserve stable names, owner and boundaries. Example override: “Move Researcher duties to Builder.” The former Researcher can retain other duties.
- Output a separate full startup block for every selected chat, including enabled add-ons. Use the preset's exact instructions. Label the destination and specify the chosen storage. Do not leave unresolved placeholders.
- Return a complete [bridge](templates/BRIDGE.md) with Owner set to Manager and a complete [log](templates/AGENT_CONTINUITY_LOG.md) per chat. Substitute the name in heading and filename. Use v0 only for first setup. Never overwrite an existing team. For a returning team reconcile versions first.
- Name the files explicitly. For Drive use a restricted folder with Markdown files. For Git use one private branch and verify the latest revision before edits. For local use one folder accessible to the human. Never put live logs in this public project.
- Separate read and write permissions per agent and per file. With approval, ask each chat to read a harmless marker, then save a different marker to a separate test note and verify it by reopening. If only reading works, return paste blocks. Skip probes if the human prefers paste mode. No deletion during tests.

## First-day checklist

- [ ] Each new identity reports its name, v1, duties and actual access. Save and reopen each v1 log before starting work. No claimed background work.
- [ ] Manager posts one harmless task. The receiving hat or chat returns a result with the same ID.
- [ ] Manager records the outcome once. Replaying the result adds nothing.
- [ ] Each chat saves its own log. The human can recover from a fresh chat without copying full history.
- [ ] If a file is stale or missing, stop writes and use [paste mode](protocol/PASTE_MODE.md). Confirm the newest version before resuming.

## Keep the first run small

Default to Normal. Offer Lean if the human is conserving usage. Never ask for a screenshot of billing information. Ask only whether a relevant warning is visible. If so, follow [the budget rules](protocol/USAGE.md). Include just the selected prompts. Skip the catalog, unused add-ons and reference material.

## Check the relay

Use a harmless fact change first. In any multi-chat team each receiving chat returns a proposed line, never a second bridge. For a solo team have Manager replay its own event. Paste the line twice. The second copy must leave the revision unchanged. If a quota interrupts the test, verify the saved event before resuming.
