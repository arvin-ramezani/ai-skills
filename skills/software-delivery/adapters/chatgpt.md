# ChatGPT adapter

## Eligible Work

[ChatGPT Work and Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex) are distinct product routes. Confirm the selected Work mode, client, entitlement, workspace policy and permissions; opening the desktop app does not establish local execution.

### Work Cloud

[Work Cloud](https://learn.chatgpt.com/docs/enterprise/chatgpt-work-cloud-security) uses a hosted task environment. Use only actual cloud tools and granted connector access. Do not infer access to local files, desktop app or browser sessions, a local shell, or the user's local network.

[Work Cloud with local access](https://learn.chatgpt.com/docs/enterprise/cloud-local-access) is still Cloud coordination. For bounded local actions or file sync, confirm workspace and user enablement, the eligible selected device (signed in, connected and online), and actual OS, folder and action permissions. Cloud storage and local files are not interchangeable. If the computer goes offline, new eligible turns may continue in Cloud only when they do not depend on local access and remain within the authorized Cloud scope. Block local-dependent work; do not silently reroute or assume permissions carry over.

### Work Local

[Work Local](https://learn.chatgpt.com/docs/enterprise/chatgpt-work-local-security) uses an eligible ChatGPT desktop app and operating system. Verify the selected computer, workspace and project, and the actual local files, shell, computer-use, app/browser and connector controls needed for this task. Check workspace policy, OS grants and action-specific approvals separately. A permission for one tool or mode does not authorize another. Work Local does not require Codex and does not inherit a Codex session, sandbox or settings. Use the [Codex adapter](codex.md) only for a separately authorized Codex route.

### Work subagents

The main session is coordinator-only; delegate every applicable worker assignment, including planning, production, corrections and final report drafting, to actual eligible separate contexts. A bounded authorized invocation permits native Work production workers within approved scopes and actual grants without separate Codex authorization. Do not switch to Codex implicitly. Where [native Work subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) are exposed, verify actual spawn/message/wait/resume controls, worker identity, source/ref, runtime, artifact routes and independent write ownership. Hosted workers use exposed tools and applicable connector grants; prove each worker's access and isolation independently. Do not infer a local checkout, desktop identity/session, local terminal or local permissions from the coordinator's selected mode. If an independent assignment cannot meet its requirements, block it or use a genuinely independent handoff only if authorized and permitted. Record documented, historical, currently probed or exercised capabilities and actual outcomes using [state](../references/state.md).

## Ordinary Chat manual route

Have the user provide or explicitly retrieve the complete pinned package and relevant project sources if actually accessible. Choose one governing policy, confirm version and retrieval; merely reading a file is not installation, sync or policy adoption. Managed Skills upload/discovery is conditional on eligible plan/admin/client tools; it is not guaranteed in a personal ChatGPT conversation or for a ZIP. See [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) and [subagents guidance](https://learn.chatgpt.com/docs/agent-configuration/subagents) for documented capabilities.

Without necessary native worker tools, never substitute the coordinator for a worker. Prepare a self-contained prompt for a real independent executor/session: task ID, pinned source/revision, role, criterion/outcome, dependencies, exclusions, permissions and allowed paths, evidence requirements, limits and stop condition. State who opens/routes that work and what must return (actual identity if available, exact candidate, output/evidence, blockers and next action). User carries this handoff only when the necessary tools are absent and policy permits it; then inspect actual returned work against the prerequisites. No assumed spawning, background work, terminal, browser control or access to a local repository. Browser actions require an actually permitted UI route. If inability to obtain required independence, source, execution or evidence remains, mark the affected gate blocked; provide useful scoped work while waiting, never emulate review or claim execution. See [roles](../references/roles.md) and [workflow](../references/workflow.md).

## Worker dispatch evidence

Apply the [shared dispatch protocol](../references/workflow.md#worker-dispatch-protocol) using actual host identities and permissions. Keep planning contexts read-only and stop them at plan handoff. Dispatch a distinct production worker after applicable approvals or an authorized planning exception, then actual independent verification and required code/security reviewers on the candidate. Routine fixes may be planned by the production worker without renewed owner approval. A role label, plan verdict or coordinator assertion cannot establish execution. Record missing capability as blocked without switching routes.
