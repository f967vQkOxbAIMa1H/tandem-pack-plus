---
name: handoff
description: Use when asked to retire a chat, at Red or when context is unreliable.
---

# Handoff

Use when asked to retire a chat, at Red or when context is unreliable. Use only after the human has adopted the playbook. Follow [shared rules](../protocol/SHARED_RULES.md). The startup prompt remains in force.

## Freeze

Stop taking new tasks. Identify the last verified step and the smallest safe next step. Separate pending actions from completed actions. If you lost context, use the last verified log and ask for missing decisions. Never reconstruct approvals.

## Save in order

1. Compare the log header with your active version. Preserve rules and role overrides. Carry unresolved task IDs, owners, evidence, attempted approaches and reasons for rejecting them.
2. Prepend three to six lines. Keep the current version in the saved header. If possible, verify the saved file opens, has all four sections and includes the newest note. If not, mark the handoff pending paste.
3. Preserve the prior copy until verification. For oversized logs propose a private archive and short index. Never delete or silently discard history.
4. Compare proposed event IDs with the current bridge. Send only missing events. Manager reconciles before saving. If the bridge is unreachable, keep pending lines in your log.
5. Compute the next version once. Supply the next opener, full startup block, overrides and one concrete action. Identify the files to paste if links cannot be opened.

## Validation checklist

- Header matches the retiring chat. The opener is exactly one greater.
- Rules, access limits, task owners and unverified work survived.
- No completed external action is about to be retried.
- Old and new chats cannot both write. The old chat stops after transfer.

## Example

> You are Researcher v4. Read Researcher_CONTINUITY_LOG.md first. Expect v3. Check T8 against the newest bridge. The comparison is drafted. Verify the second source before returning READY.

Append the active preset prompt to that opener. Include the prior log or its private location. If the target number already appears in the log, stop and check whether another successor started. See [handoff format](../protocol/HANDOFF.md).

## Usage check

Record the last verified step and pending events. Preserve the current usage mode without inventing a reset time. Follow [usage modes](../protocol/USAGE.md).

## Close the loop

Update only your own open items and newest note. For a material change route one event through [the bridge](../protocol/BRIDGE_SPEC.md). Use [paste mode](../protocol/PASTE_MODE.md) when needed. Distinguish proposed, saved and verified. Keep long evidence in a separate private document. End with the [session meter](../protocol/SESSION_METER.md).
