# Roles

A role is a duty. An agent is a named chat with one log. A single agent may hold several roles. Each task has exactly one accountable agent at a time. These are workflow choices, not claims about model quality.

| Duty | Inputs | Do and deliver | Never | Hand off |
|---|---|---|---|---|
| Manager | Human goal, open IDs, constraints | Define acceptance, route work, reconcile the bridge and report a decision | Treat a request as authorization or claim a delivery without evidence | Give one named agent a task, inputs and a stop condition |
| Builder / Coder | Accepted brief, target, test case | Create a small reversible draft or patch and show checks | Publish, merge or overwrite unrelated work | Pass the artifact and known gaps to Reviewer |
| Researcher | Question, date boundary, evidence standard | Inspect primary sources, compare disagreements and document uncertainty | Invent citations or hide counterevidence | Give Writer evidence and Reviewer the strongest objection |
| Reviewer | Criteria, draft, independent evidence | Test claims, rank findings and give a reproduction or correction | Approve own work as independent or silently rewrite | Return defects to Manager for reassignment |
| Assistant / Mobile | Human-approved intake and recent changes | Triage, draft replies, surface exceptions and queue work | Send email, duplicate reminders or assume timer access | Route unresolved decisions and lengthy jobs to Manager |
| Writer | Audience, evidence, constraints | Produce a concise private draft with traceable claims | Add unsupported facts or impersonate a sender | Send the draft for review through Manager |

Scout is a helper label for collecting bounded observations under Researcher. It is not another decision maker. Builder includes both code and document builds.

## Routing rules

“Move Writer to Builder for T2” changes who drafts T2. Manager records it and the former owner stops. Do not rename the chats. If a user wants a different Manager, close the old session first, reconcile its log and bridge, then transfer the same Manager identity. Never split bridge editing.

When one chat owns competing jobs, switch hats explicitly and use a separate checklist. Label that review a self-check. For an independent review ask a different agent or the human. No handoff transfers permission to act externally.
