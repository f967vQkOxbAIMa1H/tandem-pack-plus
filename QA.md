# Check the export before setup

A filename is not proof of a release. Review the extracted files, not a second copy open in a browser. Use a commit permalink when sharing a draft. If the source revision is unknown, report it as unverified.

## Release gate

1. Record the intended tag or full commit, archive root and byte sizes. Compare every extracted file with that commit. Report any missing, extra or differing file. A title and a license alone are **BLOCKED**.
2. Confirm README and SETUP resolve all seven picker rows. Check each path under presets against the list in README. Startup blocks live inside the presets. No separate prompts, src or tests directories are required.
3. Require all six duties once per base team, one Manager, one bridge editor, a named review path, a reason tied to the role fit table, a complete prompt per identity and explicit add-on eligibility. A solo self-check is never independent review.
4. Check [bridge format](protocol/BRIDGE_SPEC.md), [log format](protocol/LOG_SPEC.md), [handoff](protocol/HANDOFF.md), [usage](protocol/USAGE.md), [evidence](models/CAPABILITIES.md) and both starter files. Run the cases below on the selected export.
5. Inspect all files, metadata and examples for secrets or personal data. Compare license notices with the source material. Never publish an unreviewed replacement attribution.
6. Report BLOCKED for any missing requirement. Report READY only for the named scope and tested revision. Record untested product behavior separately.

## Manual schema tests

| Input | Required outcome |
|---|---|
| Manager.v1.1, T1, Manager to Researcher, OPEN, brief, next step | Accept once when the recipient exists and the human authorized the task. |
| Same event twice | Keep one event and the same revision on replay. |
| Same ID but different payload | Stop and reconcile. |
| Missing field, unknown state or unassigned recipient | Reject before writing. |
| Specialist claims DONE or writes the bridge | Reject. Manager checks the result. |
| Header v2 and handoff target v4 | Reject. Expect v3. |
| Write times out and no receipt is available | Stop. Never retry blindly. |
| Secret in a pasted excerpt | Withhold the content. Ask for a redacted replacement. |

## Reproduce from a local clone

Use a fresh output name. Replace REVISION with the reviewed commit. This creates a local ZIP only.

    git archive --format=zip --prefix=pack/ --output=review.zip REVISION
    unzip -t review.zip
    unzip -l review.zip
    git ls-tree -rl REVISION
    git status --short --ignored

The ZIP integrity test checks storage, not content. Compare paths and byte sizes against the tree and perform the gate above. Local ignored and untracked files do not ship in Git archives.
