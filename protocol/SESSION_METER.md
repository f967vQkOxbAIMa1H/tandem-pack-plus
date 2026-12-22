# Session meter

One exchange is a human message and the resulting answer. Tool calls and progress updates do not count. Start at E1 in each fresh chat. End every answer with one line.

| Condition | Footer example | Action |
|---|---|---|
| 1–24 | ⏱ E8 · Green | Continue |
| 25–39 or two unrelated topic switches | ⏱ E25 · Yellow · handoff soon | Finish the current unit and prepare notes |
| 40+ or lost context | ⏱ E40 · Red · handoff | Stop new work and transfer |

Highest risk wins. Switching from drafting to checking the same draft is related. Jumping from drafting to inventory to a separate recipe counts as two switches. The meter estimates continuity risk, not remaining tokens. If you cannot reconstruct the active task, go red immediately. Reset only in a new chat.

A usage warning can arrive at E1. Apply [usage modes](USAGE.md) independently. Never turn exchange counts into tokens or quota percentages.
