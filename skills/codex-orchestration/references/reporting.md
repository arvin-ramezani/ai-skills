# Worker handoff and task report

## Worker handoff

Adapted from the supplied `worker-output-guide.md`.

The Command Center supplies the task, assigned criterion IDs and behavior, and the revision or working diff. Use this reply format for native agents and separately requested Codex chats:

- **Role and candidate** — What you worked on. Include the diff if the work was uncommitted.
- **Result and evidence** — One line per assigned criterion touched. State what you did or observed, the result, and a file, diff, named test, or check output reference. Report only what you did or inspected. Mark missing results or references as unknown.
- **Open action** — What is missing and who should act next, if anything.

| Role | Evidence to return |
| --- | --- |
| Planning | Proposed criteria and how each can be checked. |
| Code writer | Behavior changed and file or diff. |
| Test writer | Test file and case. Say whether it ran and cite output if it did. |
| Verifier | Exact command, result or exit status, and output reference. Name any failing case. |
| Code or security reviewer | Scope, candidate, verdict, and findings with location, evidence, and required fix. |

For a diagnosis or correction, identify the earlier failure, what the evidence showed, and the next check or fix owner.

## Report instructions

Adapted from the supplied `task-report-handoff.md`.

The Command Center supplies the outcome, final revision or diff, criteria, worker evidence, review verdicts, and open actions. Include source references for any behavior in the diagram. Preserve failed attempts and reruns in order. If the task stopped early, include the work reached and the blocker.

For both orchestrated and standalone reports, write standalone English HTML with inline CSS. Escape evidence text and keep the page readable offline and on a phone. Include the outcome, candidate, diagram, expandable evidence, and pending actions described below.

When assigned as the Report agent by codex-orchestration, write only the report draft to the attempt-specific location supplied by the Command Center. Include the candidate identity in the draft and return its path. Do not write, replace, or publish `task-report.html`. The Command Center checks the candidate and confirms obsolete workers cannot write to the draft or final destination before publishing one accepted report.

When this reporting skill is used independently, write one `task-report.html` in the task's designated artifact location, or in a fresh task-specific folder outside the checkout when no location is designated. Return its link or absolute path. The Command Center uses the same structure in chat if file output is unavailable.

1. Start with one sentence on the outcome and the candidate. Count each criterion once.
2. Draw a small diagram of the implemented behavior. Label any expected path whose implementation or verification is incomplete. For a blocked task with no implemented behavior, show where work stopped.
3. Put criterion results, evidence references, failure and rerun history, and separate review verdicts in an expandable Evidence section.
4. End with pending actions and owners, if any.

Mark a criterion **Verified** only when evidence for the final candidate covers its required behavior. A test pass requires recorded execution evidence. Use **Not run** when a required check was explicitly left unexecuted, **Unverified** for missing, stale, or partial evidence, **Failed** for a current failed check, and **Conflicting evidence** for incompatible current results that remain unresolved. Show both references in a conflict. An earlier failure can be resolved by an evidenced correction and rerun. Keep unmet mandatory gates **Pending** even if other checks pass.
