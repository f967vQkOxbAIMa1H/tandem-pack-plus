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

## What actually uses the allowance

Checked **2026-12-21 (Monday)** against the official pages below. Limits vary by account and rollout. Use the signed-in account's notice for remaining usage and reset times. A context window is the material that can fit into a single working conversation. A plan allowance governs how much work is available over time. A token count, a count of turns and a billing estimate are different measurements.

| Surface | What the vendor documents | Common mistake (opinion) | Team default (opinion) |
|---|---|---|---|
| [Claude chat](https://support.claude.com/en/articles/9797557-usage-limit-best-practices) | Message and history length, attachments, tools, model, effort and artifact work affect usage. Reused project content can benefit from caching. | Reattaching a complete archive for one edit. | Keep stable references in one project when available. Send a section and the requested change. |
| [Claude Duet](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet) | Shares plan limits. Proactive briefs and check-ins count toward the weekly allowance but not the five-hour session limit. Other work can have different credit behavior. | Treating a quiet phone as proof of zero usage. | One owner per routine. Combine low-priority changes. Recommend pausing duplicates, never change a routine without approval. |
| [ChatGPT and Codex](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits) | Shared usage applies on Pro, eligible Business seats and Plus accounts with shared usage. Counted text includes tokens processed and generated. Model and task complexity matter. | Assuming another coding surface provides a fresh allowance. | Check whether the pool is shared. Give one bounded task, relevant paths and a failing check. Return the diff summary. |
| [ChatGPT research](https://help.openai.com/en/articles/10500283-deep-research) and [Codex pricing](https://developers.openai.com/codex/pricing/) | Research can use a restricted source set. Codex describes included usage separately from paid extensions. No universal conversion from one research job to coding turns is assumed here. | Launching long research, agentic work and a coding task for the same lookup. | Use a short lookup first. Reserve deeper work for unresolved comparisons. Never buy extra capacity automatically. |
| [Gemini Apps](https://support.google.com/gemini/answer/16275805?hl=en) | Prompt, conversation and feature availability can be capped over time. Uploaded material uses context space. These limits can change. | Equating a large document window with unlimited research runs. | Select the relevant pages and ask for a source locator. Check feature availability before assigning another pass. |
| [Hermes Agent](https://hermes-agent.nousresearch.com/docs/user-guide/cli) | The CLI shows used versus available context. A tilde marks estimates. The usage breakdown distinguishes input and output. Cost may be estimated or unavailable. Compression can occur. | Treating unavailable cost as free, or a summary as an exact record. | Confirm the provider and scope. Keep exact decisions outside chat. Use one bounded observation, then stop. |

## Refresh policy

Recheck a row when a provider changes its plan, the account contradicts this register or a user requests an exact cap. Record the date, account type, unit, window and official link here. Do not hard-code a reset countdown into prompts. A missing counter means unknown. Use [the usage playbook](../protocol/USAGE.md) for routing decisions.
