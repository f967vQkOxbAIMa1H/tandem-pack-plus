# One bridge, one editor

Start from [BRIDGE.md](../templates/BRIDGE.md). Manager is a stable identity. Its chat number changes. No other chat writes the bridge. In paste mode the human acts as Manager's hands. Never keep two active Manager chats.

## Record format

Require six nonempty fields separated by five vertical bars. Check the sender, recipient and state against the active team and section. Reject unknown identities, unauthorized transitions and malformed events before changing state. Never copy secrets into a record.

Use one line per event, newest first within its section. Route requests by the recipient field. Manager alone assigns or reassigns work. Teammates propose only WORKING, BLOCKED or READY for their own assignments. Put questions in a BLOCKED next step. For new work ask Manager in plain text. Manager records requests and decisions. Record the named owner and an agreed check point in the next-step field for longer tasks. If that point passes, confirm the old owner stopped before reassignment. Use a unique task ID across its life. Event ID is sender, version and counter. A retry keeps its event ID. Avoid vertical bars inside fields.

    event ID | task ID | from > to | state | fact or deliverable | next step

Requests record assignments or questions issued by Manager. Status log records progress and receipts. Decisions record a human choice or a pending question. A request starts OPEN. Use WORKING for progress and BLOCKED only for an obstacle. A short task can go directly to READY. Manager records DONE after acceptance. A decision is PENDING or RECORDED. Read Status log for the latest state of each request. DONE closes the task even if the original OPEN is still visible. Use a new task ID to reopen work. Decisions cannot change task state by themselves. Older requests are history. Never infer acceptance from silence.

## Round trip

    # BRIDGE
    Owner: Manager
    Revision: 3

    ## Status log
    Manager.v1.2 | T1 | Manager > Builder | DONE | sample checked | none
    Builder.v1.1 | T1 | Builder > Manager | READY | two headings drafted | verify order

    ## Requests
    Manager.v1.1 | T1 | Manager > Builder | OPEN | draft two headings | return text

    ## Decisions

## Commit procedure

1. The human designates one active Manager session. Other agents send proposed lines to it. If unavailable, queue lines privately. No substitute writer.
2. Manager checks task ID, sender, destination and evidence. Reject conflicting reuse of an event ID. Ignore exact repeats. Keep corrections as new events.
3. Fetch current revision immediately before a write. If different, reconcile new lines first. Preserve all unrelated content. Increment revision once per nonempty batch. Use a conditional write where available. Otherwise serialize through a single human pasting into a single open copy.
4. Verify revision and event IDs after save. If unsure, label pending. On conflict freeze writes, compare both copies with the human, replay missing events once and resume with one writer. Never rely on simultaneous append being safe.

Read only recent status (three days if dated, otherwise latest relevant events), active requests and applicable decisions. For a full replacement obtain the complete current text first. Never reconstruct missing history from a slice.
