# Codex adapter

Apply the same [authority](../references/authority.md), [workflow](../references/workflow.md), and [independence rules](../references/roles.md); this file maps capabilities, not approvals.

## Codex Local

For desktop, CLI or eligible IDE clients, verify actual client/version, sign-in and entitlement, the selected computer/project, repo/ref, worktree ownership, available runtime and artifacts, sandbox, approvals and controls for independent workers. A local checkout or a shared app does not establish independent write ownership. For ChatGPT Work Local, use the [Work Local route](chatgpt.md#work-local) instead; it is not Codex.

For CLI, check installed help and use supported interactive worker controls or separate authorized sessions via commands such as `exec` and `resume` when exposed. Inspect actual events, status, exit and output; do not assume flags. A queue submission (even exit zero) may warn that resumption failed, and isn't a result collector. Retain the identity and cursor for the actual attempt.

For separately authorized **Codex desktop tasks**, top-level task creation and messaging are not native child workers or universal APIs. Require explicit permission for creation and permitted messaging. Discover current controls/schema and actual host/project/worktree, approved model choice if relevant, ready IDs/cursors and output/evidence access. Verify real results, not just a queued or accepted request. Never assume an arbitrary existing chat can receive work.

## Codex Cloud

[Codex environments](https://learn.chatgpt.com/docs/environments/modes) distinguish local and cloud execution. Verify the eligible Cloud environment and setup (Current and Legacy are distinct), source/ref, sign-in/entitlement, runtime, action access and artifacts. Do not assume local projects, permissions or tooling are available there. An isolated cloud task environment does not establish per-worker filesystem isolation. Verify scoped paths, write ownership and shared resources before dispatch.

For either route, the main session is coordinator-only. Verify actual spawn/message/wait/resume controls before assigning native workers. Delegate every applicable worker assignment, including planning, production implementation, corrections and final report drafting, to an actual eligible separate context. Missing capability blocks affected work or requires an authorized genuine handoff; never silently execute it in the main session. Use real worker IDs and have the coordinator collect actual outcomes. For production plus test changes, dispatch a separate native test-author context (or a real authorized independent handoff) and record its distinct identity and write scope before any test edit. A production subagent, a resumed goal in the production context, or a retry in that context cannot double as test author. If independent authoring is unavailable, block that stage; do not use the production worker or coordinator as a substitute for required independent authoring. Apply the shared [authorship acceptance check](../references/roles.md#production-and-test-authorship) to actual diffs, not just worker claims.

Document route proof as **documented**, **historical**, **current probe**, or **exercised**; note actual limitations. A role label or model name proves neither containment nor privileges. If required controls fail, return exact blocker or an authorized real [manual handoff](chatgpt.md#ordinary-chat-manual-route); do not silently substitute production authoring. See the [Agent Skills docs](https://learn.chatgpt.com/docs/build-skills), [subagents docs](https://learn.chatgpt.com/docs/agent-configuration/subagents), [Cloud environment docs](https://learn.chatgpt.com/docs/environments/cloud-environments), and [CLI reference](https://learn.chatgpt.com/docs/cli/reference) for documented capabilities, not account guarantees.

## Worker dispatch evidence

Apply the [shared dispatch protocol](../references/workflow.md#worker-dispatch-protocol) using actual host identities and permissions. Keep planning contexts read-only and stop them at plan handoff. Dispatch a distinct production worker after applicable approvals or an authorized planning exception, then actual independent verification and required code/security reviewers on the candidate. Routine fixes may be planned by the production worker without renewed owner approval. A role label, plan verdict or coordinator assertion cannot establish execution. Record missing capability as blocked without switching routes.
