# User conventions

Initial edition: 2026-11-13.

## Established from this request

- Use the name codex-orchestration.
- Prefer Codex in the desktop app; also support web/cloud and CLI.
- Use one coordinator and minimal shared state. Explicit invocation for implementation starts the default delivery roles. For other work, use the fewest useful agents.
- Support ChatGPT Plus and native Codex/ChatGPT capabilities without assuming API access.
- Make the knowledge portable enough to provide to a fresh normal ChatGPT chat.
- Cover starting sessions, waiting, subagents, separate conversations, communication, and shared working context.
- Help the receiving agent construct task-specific orchestration prompts and coordinate only when actual tools and authorization allow it.
- Keep reusable rules separate from changing platform facts.
- Allow gradual improvement as the user establishes conventions and needs.

## Software delivery

Planning → production code and test writing → verification → code review → security review → final report. Use distinct native agents by default where authorized and supported. Plan first unless excluded. Run code and test writing in parallel only with stable interfaces and separate ownership. Verify the combined candidate before review. Each gate applies to the exact candidate. Schedule stages within the available concurrency.

## Stage prerequisites and worker invalidation

The Command Center owns stage eligibility and accepts each worker deliverable. A worker finishing a turn only makes its output available for inspection. Accept it only after checking that it is in scope, identifies the current candidate, includes the required evidence, and resolves its assigned outcome. A failed, timed-out, cancelled, idle, or completed turn does not by itself satisfy a stage.

| Stage | Prerequisite to start or resume |
| --- | --- |
| Independent exploration | Task scope and source access are established. Independent explorations may run concurrently. |
| Planning | Planning applies and task scope is established. Accept its plan and criteria before dependent implementation or test writing. If planning is explicitly omitted, use supplied requirements and resolve gaps that block safe work. |
| Production and test writing | Planning is accepted or validly omitted, required approvals are satisfied, and contracts and acceptance criteria are stable. Run together only with isolated edit ownership. Otherwise serialize them. Test writers follow their test-engineering instructions and do not execute checks unless execution is separately assigned and authorized. |
| Verification | Applicable writers' outputs are accepted and integrated into a stable candidate. Run checks only when authorized. Concurrent checks require isolated resources and environments. |
| Code review | Applicable verification gates pass on the integrated candidate. Reviewer receives that candidate and relevant evidence and remains read-only. |
| Security review | Code review passes or is validly omitted under applicable policy. Reviewer receives the candidate after code-review corrections and relevant verification. |
| Final report | All applicable stages and mandatory gates finish, evidence matches the candidate, no actionable finding or correction/re-review remains, and no worker can still modify the candidate. A genuine terminal blocker can be reported only after affected writers are stopped or their outputs are isolated from the frozen candidate and evidence. |

Do not spawn a dependent worker early to wait. Use available concurrency only for eligible independent work. The Command Center alone owns shared staging, commits, and integration. Isolate or serialize operations that share files, databases, ports, containers, or generated artifacts.

When a worker becomes invalid, record the invalidated attempt and reject late output. Before replacement work starts, use supported controls to stop the old worker and confirm it and any processes it launched can no longer write to affected destinations, or verify its writes are confined to locations isolated from replacement and final artifacts. A stop request, timeout, idle state, role instruction, or distinct output path alone does not establish containment. If termination and isolation are unverified, keep dependent work blocked.

Have each Report attempt write a draft to its own location. Only the Command Center publishes the accepted report after rechecking candidate identity and confirming that obsolete attempts cannot write to the draft or final destination. If the candidate changes after report dispatch, invalidate the draft, apply worker invalidation, reopen affected gates, and dispatch replacement reporting only after the final-report prerequisites pass. For a terminal blocker, also establish that invalidated implementation workers cannot modify the frozen candidate, evidence, or report. If that cannot be established, leave report generation and publication pending and give a provisional status in chat.

On recovery, reconcile worker status and artifacts before resuming the smallest pending stage. Evidence may be reused only when it applies to the current candidate and policy permits it. A changed candidate reopens affected verification and review gates. After a confirmed correction, verify the integrated candidate and return it to the original reviewer for the affected review stage. A security correction reopens affected earlier gates, including code review. Preserve worker IDs or cursors and accepted gate evidence in the existing compact state note when continuity requires it.

- **Opt-outs.** Apply plain English exclusions before assigning work. “Don't do planning” skips the planning stage. Use the given requirements and acceptance criteria to coordinate, and surface any missing requirement that blocks delivery. “Test writing is deferred” skips authoring or correcting tests. Run authorized existing checks when their prerequisites are met. “Don't run security review” skips that review. If only delegation is excluded, the Command Center may handle the still-authorized work where policy permits. An unmet mandatory gate stays Pending and blocks dependent stages. A repository rule that reserves verification or review for another session still applies. Supply its handoff and report what remains open.
- **Verification failures.** The verifier returns the command, candidate identity, observed failure, and evidence for a production defect, test defect, environment or prerequisite issue, or unresolved cause. Route confirmed production defects to the code author and confirmed test defects to the test author. Test corrections must follow the authoritative contract and preserve valid assertions. Diagnose uncertain failures before assigning edits. Resolve environment issues through authorized changes. Have the verifier rerun affected checks and any required broader gates after each fix. Continue while each cycle makes concrete progress. Report the blocker and evidence when progress stops.
- **Review corrections.** Retain the verification agent and both reviewer IDs for follow-ups. Reviewers remain read-only. Give each reviewer the requirements, exact candidate, and relevant verification evidence. Route confirmed findings to the responsible writer, reverify, and follow up with the original reviewer for that stage. Rerun any earlier gates invalidated by a security fix, including code review, before returning to security review. If a reviewer cannot resume, report why. A replacement may perform a fresh review where permitted. A required same-reviewer outcome stays pending if it cannot be fulfilled.

## Apply only when present in the current task

Repository-specific AGENTS.md, review verdicts, test-execution limits, security requirements, and production access must be loaded from the current task/repository. Do not apply a previous task's NOT RUN restriction or deployment permission globally.

Do not treat the Gate example as standing permission to implement, open a task, post to GitHub, run tests, or access a VPS.

## Updating conventions

Record explicit durable user decisions here. Include conditions where they apply. Do not promote suggestions, worker opinions, or one-off exceptions into approved global rules.

For a requested update, identify the affected rule, preserve compatible behavior, check realistic routing/recovery cases, and save through the supported skill update mechanism.
