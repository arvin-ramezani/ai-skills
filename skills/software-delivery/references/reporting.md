# Reporting and delivery

## Freeze and publish

Coordinator owns publication and the accepted final destination. Use the [workflow eligibility rules](workflow.md#stage-eligibility): acceptance-ready reporting requires satisfied pre-acceptance gates; a terminal blocker can be reported with frozen evidence and explicit outstanding gates. When a reporter is assigned, supply frozen accepted scope, revision, criterion evidence, gate snapshot and pending actions; permit writes only to an attempt-specific draft. Before publication verify current live HEAD and content, confirm stale workers and spawned processes cannot alter candidate, evidence, draft or final output, and publish one accepted report. A candidate change invalidates affected draft/gates; repeat after [write containment](workflow.md#worker-lifecycle-and-corrections). If containment remains unknown, give provisional chat status, not a final artifact.

## Report contract

Use one canonical English [Markdown report](../templates/REPORT.md) and its evidence. Optional standalone HTML presents the same evidence, not a competing source of truth; inline styling, escape evidence text, readable offline and on a phone. Keep the existing separate legacy Codex and standalone Task Reporting HTML interfaces unchanged until compatible approved migration. Do not introduce any unapproved appearance default.

1. State outcome and exact candidate in one sentence, then repo/issue/PR, branch/base/HEAD, approved scope/exclusions, changes, roles and substitutions.
2. Count each criterion once, not tests or repeated observations. Include a small source-referenced behavior diagram with incomplete/unverified expected paths labeled. If blocked before implementation, diagram where work stopped. A compact text diagram is sufficient for Markdown/chat.
3. Link a readable detailed Evidence section (expandable in HTML). Record criterion outcomes and raw references, distinct gate/review/owner outcomes, limitations, and failed attempts/corrections/reruns in order. **Verified** requires relevant final-candidate evidence; **Failed** is a current failed check; **Not run** is explicitly unexecuted; **Unverified** is missing, partial or stale evidence; **Conflicting evidence** is unresolved incompatible current results, showing both references. Keep unmet required gates pending or blocked even if other checks pass.
4. Disclose outstanding findings, decisions, residual risk, required visuals and deferred coverage/acceptance implications. End with pending actions and owners, manual acceptance steps, plan/log/evidence links and whether merge or deployment occurred. Do not infer acceptance.

## Fallback and delivery

If the reporter is excluded, unavailable or unrecoverable, coordinator writes the same short visual report under the same evidence and freeze controls where governing policy permits. If file output is unavailable, provide the same essentials and compact text diagram in chat. Explicit report omission applies only when permitted by governing policy: document omission separately from delegation-only exclusion, keep required evidence, gates, handoff and mandatory artifacts. Nothing in omission unlocks a required gate.

Notify the owner proactively in the original conversation when presenting the complete independently reviewed plan for approval, and at material scope/dependency/risk changes, actionable blockers, verification/review verdicts, and final delivery.

At Conductor completion or blockage, deliver accessible `PLAN.md`, `REPORT.md` and append-only UTC `EXECUTION-LOG.md` as real Markdown artifacts outside tracked production source unless expressly authorized. Include required visual evidence and the exact candidate/PR when applicable, plus the specific decision or action needed. A reporter exclusion or generic report omission does not waive these Conductor artifacts. For other routes supply applicable plan, report, log and visual evidence under their governing requirements. Verify links and artifact readability where possible. If a generated file's recipient link or access fails or cannot be verified, disclose that separately from a generation failure and provide essential content in chat, rather than silently dropping it or claiming verified delivery. A chat fallback does not satisfy a missing mandatory artifact. Do not expose private evidence to the wrong audience.
