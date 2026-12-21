# Capability register

Last verified for every source row: **2026-12-21 (Monday)**. Verification means reviewing first-party documentation. No paid accounts, operating systems or integrations were tested. These are product surfaces, not benchmark scores for underlying models. Named plans, prices and quotas are intentionally omitted unless essential to access. Keep future capability, pricing and limit changes here only.

## Role fit (opinion)

Primary means a useful default. Backup means try it with a small task. A dash means this pack does not assign the job by default. It does not mean the product cannot do it.

| Surface | Manager | Builder | Researcher | Reviewer | Assistant | Writer | Evidence |
|---|---|---|---|---|---|---|---|
| Claude chat | Primary | Backup | Backup | Primary | Backup | Primary | C1–C2 |
| Claude Duet | — | — | — | — | Primary | Backup | D1 |
| ChatGPT | Primary | Primary | Primary | Primary | Backup | Backup | O1–O5 |
| Gemini | Primary | Backup | Primary | Primary | Backup | Primary | G1–G2 |
| Hermes Agent | — | Backup | Backup | — | Backup | — | H1–H2 |

## Evidence and boundaries

| ID | Documented capability and relevant limit | Official documentation |
|---|---|---|
| C1 | Projects group reference material and project instructions. Access to one project does not establish shared external storage. | [Anthropic Projects](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects) |
| C2 | Google Workspace connectors can search content and save files subject to granted permissions. Test raw Markdown replacement separately. | [Anthropic Workspace](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors) |
| D1 | Duet is a messaging and connected-app research preview. Access rolls out in waves. It shares plan usage. Availability, proactive delivery and access to a given file must be checked separately. | [Anthropic Duet](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet) |
| O1 | Projects organize instructions, files and chats. Project context is distinct from live folder permissions. | [OpenAI Projects](https://help.openai.com/en/articles/10169521-projects-in-chatgpt) |
| O2 | Deep research compares selected sources and produces cited reports. App access depends on workspace permissions. | [OpenAI Deep research](https://help.openai.com/en/articles/10500283-deep-research) |
| O3 | Codex Cloud can work on connected repositories and prepare pull requests. Check repository authorization and review the changes. | [OpenAI Codex Cloud](https://developers.openai.com/codex/cloud/) |
| O4 | ChatGPT supports multi-step tool work. The current agentic tools article does not establish a universal separate “agent mode” switch. Use the controls actually present. | [OpenAI agentic tools](https://help.openai.com/en/articles/11752874-chatgpt-agent) |
| O5 | Standard GitHub chat access is documented for reading. Never infer push rights from a successful search. | [OpenAI GitHub connection](https://help.openai.com/en/articles/11145903-connecting-github-to-chatgpt) |
| G1 | Gems reuse custom instructions. An instruction is not a live copy of team state. | [Google Gems](https://support.google.com/gemini/answer/15236405?hl=en) |
| G2 | Deep Research can use Google Search and selected sources such as Drive when available. Source selection does not prove write access. | [Google Deep Research](https://support.google.com/gemini/answer/15719111?hl=en) |
| H1 | The open-source agent supports local operation and gateway scheduling. A working host, permissions and configuration are separate requirements. Local execution alone does not guarantee local inference. | [Official source repository](https://github.com/NousResearch/hermes-agent) and [Nous Research Hermes](https://hermes-agent.nousresearch.com/) |
| H2 | SOUL.md and system prompt settings affect behavior. Neither grants file permissions. | [Hermes personality guide](https://hermes-agent.nousresearch.com/docs/user-guide/features/personality) |

## How to make a choice

Give two candidates the same tiny, non-sensitive assignment. Check accuracy, source quality, number of corrections and time to a usable answer. Record the choice as a local preference. If evidence conflicts with a screen, use the narrower verified scope. If a source disappears mark the claim unverified and use paste mode until checked. No ranking here establishes unattended execution or guaranteed delivery.
