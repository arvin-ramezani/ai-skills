# Official research and capability evidence

Access date: 2026-12-10. These sources inform Phase 2; they do not authorize new tools, changes, billing or account access.

## Official guidance

| ID | Source | Supported conclusion / implication |
| --- | --- | --- |
| R1 | [Agent Skills specification](https://agentskills.io/specification) | Directory with SKILL.md, name/description and optional resources; scripts are optional. Use focused references rather than requiring an executable. |
| R2 | [Rethinking skills and prompts](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra) | Concise triggers, avoid conflicting instructions, disclose detailed references progressively. Use a narrow router. |
| R3 | [Iterating development workflows with Codex](https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex) | AGENTS.md is recognized; other workflow files are optional conventions. Right-size, avoid skill overlap, validate changes and forward-test with authorization. |
| R4 | [Harness engineering](https://openai.com/index/harness-engineering/) | OpenAI describes iterative agent reviews, verification, feedback and repository legibility in a particular engineering experiment. Not a universal mandate for a specific role count or infinite retries. |
| R5 | [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) | Availability, triggering, thread controls and approvals: eligible ChatGPT Work chats and Codex support native subagent workflows; Work agents operate in the hosted environment using available tools. Explicit delegation is a portable trigger. Separate contexts do not imply filesystem isolation or broader permissions. Reopened 2026-12-10. |
| R6 | [Getting started with your dot](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot) | Dots have a cloud computer; connected local computer permits local skills and Work/Codex tasks; Codex cloud environments must be set up first. |
| R7 | [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) | Skill creation, upload, use and sharing for eligible accounts/workspaces; eligibility and syncing vary. Do not promise uploaded skill availability for personal plans. |
| R8 | [Plugins: skills](https://developers.openai.com/plugins/concepts/skills) and [Build skills](https://developers.openai.com/plugins/build/skills) | Skills can be grouped with other plugin resources; avoid conflicting instructions. Packaging as a plugin is optional later work. |
| R9 | [Codex as a platform](https://developers.openai.com/blog/codex-as-a-platform) | CLI, SDK and app-server are available integration approaches for custom products; not prerequisites for Markdown workflows. |
| R10 | [Multi-agent API](https://developers.openai.com/api/docs/guides/agents-api/multi-agent) | API-level subagent operations exist. Their documentation is not proof of equivalent native tools or entitlement in ChatGPT. Not required for this project. |
| R11 | [ChatGPT Work and Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex) | Distinct Chat, Work and Codex experiences; actual access depends on account/workspace. Reopened 2026-12-10. |
| R12 | [Developer commands](https://learn.chatgpt.com/docs/developer-commands.md), [CLI reference](https://learn.chatgpt.com/docs/cli/reference) | Interactive/noninteractive CLI, session selection, queue and resume. Queue resume may warn yet exit successfully; verify actual task status. CLI commands do not apply to ordinary web Chat. Reopened 2026-12-10. |

R4 was found in the current official search result; a tracking-parameter page open failed. Treat it as supporting context rather than a fully re-audited article. R8–R10 are scoped to the documented product, not proof of any local installation. Existing dated [Codex sources](../../../skills/codex-orchestration/references/sources.md) should be refreshed during adapter work rather than overwritten here.

## Capability matrix

| Environment / route | Evidence level | Required validation before support claim |
| --- | --- | --- |
| Ordinary ChatGPT + GitHub connector | Observed here: authenticated repository reads, scoped branch/PR tools available | Manual handoff when no independent session tools exposed; do not simulate reviewers |
| Eligible ChatGPT Work with native subagents | Documented R5/R11; no live subagent run in this audit | Verify account/tool availability, source/artifact access, authorized delegation, separate worker identities and result collection; hosted permissions are tool-specific |
| Codex desktop main session with native subagents | Documented R3/R5/R9; no live worker run in this audit | Actual spawn, follow-up, wait, resume, repository/runtime access and worktree/resource isolation |
| Desktop with separately authorized top-level task controls | Historically observed 2026-11-13 in existing [capability record](../../../skills/codex-orchestration/references/capabilities.md); not a universal public API or current runtime guarantee | Rediscover actual creation/read/message/wait schemas; require explicit human authorization for task creation and permitted messaging, resolve project/host/worktree, retain ready session IDs/cursors; verify outcomes and access; timeout is not completion |
| Local terminal with Codex CLI | Documented R5/R12; historical 0.157.0 help probe, not an execution test | Inspect local version and help, auth, workspace and approval policy; verify supported interactive/noninteractive route and session/worker controls, actual process output and candidate evidence; no assumption of a custom runner |
| Codex cloud | Documented route; availability conditional | Eligible account, configured environment, source/runtime access, delegation and evidence transfer |
| Conductor connected computer | Documented R6 | Actual owner-enabled computer online, local skill visibility, scoped task creation and result collection |
| Conductor cloud-only | Documented cloud computer; prior owner-provided reports describe specialist work and a failed Codex initialization | Independently exercise a bounded task; verify actual native worker isolation, resumption and access to versioned artifacts |
| ChatGPT uploaded skill / plugin | Documented R7/R8 for eligible surfaces | Account availability, package compatibility, discovery/invocation and update behavior |
| Manual pinned Markdown via repository or copy | Supported by repository design; connector reads observed | Exact version, complete reference retrieval and authorized handoffs |
| API/custom runner | Documented R9/R10, not exercised | Out of scope; no API key, separate service or automation dependency |

The prior CLI probe exposed agents, queue, resume, fork and exec, but not the documented queue --resume option. Recheck local help and actual session state; do not assume a newer example works on an older client. The prior desktop observation establishes exposed controls only, not successful worker execution. For permission and lifecycle details consult [existing session lifecycle](../../../skills/codex-orchestration/references/session-lifecycle.md). A browser-only Chat route remains a manual handoff unless UI operation is explicitly authorized and supported.

Historical observations are not current runtime tests. No live Work/Codex/Dot worker creation, separately authorized desktop task execution, local CLI orchestration, skill installation or cross-client execution was performed in Phase 1. No universal requirement for a manually opened fresh chat, fixed retry count, mandatory security agent for every task or exact role catalog was established by these sources; those are owner policy decisions.

## Research conclusions

Prefer one compact Markdown entry point with versioned supporting instructions. Keep role responsibility separate from domain expertise; use separate reviewer context and actual evidence where independent review is required. Treat permission boundaries, branch protections and required checks as enforcement mechanisms, not promises made by Markdown. Evaluate on representative positive and failure scenarios before claiming reliable behavior.
