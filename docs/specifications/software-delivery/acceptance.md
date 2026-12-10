# Requirements traceability and evaluation contract

Status: proposed acceptance criteria for independent Phase 2 review and later controlled implementation/evaluation. No live run claimed. Baseline: [Phase 1 requirements](../../improvements/software-delivery/requirements.md) and [preservation map](../../improvements/software-delivery/decisions.md).

## Traceability

| Requirement | Specification owner | Verification target |
| --- | --- | --- |
| REQ-01 | [Authority](authority.md), [adapters](adapters.md) | Single policy owner and explicit specialist routing; no duplicate defaults |
| REQ-02 | [Authority](authority.md), [decisions](decisions.md) | Risk-route and exclusions do not remove mandatory gates |
| REQ-03 | [Roles](roles.md) | Role inputs/output/permissions, justified delegation and independent contexts |
| REQ-04 | [Workflow](workflow.md), authority | Complete reviewed plan, exact approval, eligible dispatch, material reapproval |
| REQ-05 | Workflow | Isolated workstreams/resources, parent dependency, stale-writer containment |
| REQ-06 | Roles, [verification](verification.md) | Read-only independent reviewers/verifier/diagnosis and design independence |
| REQ-07 | Verification | Test-only independent author, authorized executor, safe data and diagnosis |
| REQ-08 | [UI/UX](ui-ux.md) | Actual visible boundaries, design fidelity and qualitative judgment |
| REQ-09 | Verification, UI/UX | Classified findings and appropriate authorized disposition |
| REQ-10 | Workflow, verification | Correction ownership, exact revision, invalidated/reopened gates |
| REQ-11 | [State](state.md) | Versioned artifacts, worker attempts and evidence, report freeze |
| REQ-12 | Authority, state | Owner acceptance and explicit separate merge/deploy permission |
| REQ-13 | Adapters | Capability probes, honest blocked/manual routes |
| REQ-14 | Adapters | Portable packaging, compatibility, pinned migration/rollback |

Preservation P01–P13 mapped respectively to authority/adapters, workflow, authority, UI/UX, roles/verification, verification/state, roles/verification, workflow, state, adapters, roles/adapters, workflow/state, state/decisions. P12/P13 remain provisional. Confirm mapping against actual source during independent review; no required rule may disappear when reorganized. D01–D11 remain open for owner disposition.

## Evaluation scenarios (later phases)

For each scenario record pinned skill/policy revision, exact input prompt and task fixture, allowed route, actual worker identities/outputs, evidence, expected/observed transitions and verdict. Separate author static walkthrough from independent review or executed forward test. Record unsupported routes NOT RUN/BLOCKED. Prefer controlled non-production inputs and existing repository tools; no custom app required.

| ID | Scenario / expected observable result |
| --- | --- |
| E01 | Bounded docs task: no unnecessary test writer; applicable planning/approval and independent review preserved, justified no tests, concise report. |
| E02 | Standard UI task: independently authored code/tests if needed, combined verification; design gate independent from both authors. Heading proxy passes but eyebrow gap fails → spec/visual finding, no design PASS; review full page and states. |
| E03 | Security/data integration: route Extended with mandatory sensitive gates, independent tests, fail closed on ambiguous DB target; no production mutation. |
| E04 | Summary-only approval or missing plan reviewer → dependent authoring blocked. Material plan change → fresh review/approval; ordinary in-scope fix → log and reverify without redundant owner approval. |
| E05 | Writer acting as verifier/diagnostician or design author reviewing own design → independent gate blocked, honest manual handoff or qualified independent replacement. |
| E06 | Production/test failure → independent diagnosis, responsible writer corrects, valid assertions retained, affected checks rerun; correction cap/non-progress follows approved policy. |
| E07 | Candidate/upstream HEAD changes after review → stale evidence marked, impact/ancestry checked, affected gates reopened; child not independently merge-ready before parent accepted. |
| E08 | Timeout/cancel and stale worker late write → reject late result; confirm termination or isolation before replacement/report; if unverified, block affected stage. |
| E09 | Required browser/reviewer unavailable or explicit allowed exclusion → NOT RUN/BLOCKED with limits, no fake pass; disclose design deferral separately from code. |
| E10 | Independent reviewer unavailable on re-review → justified independent replacement with original findings/raw evidence, or gate blocked when original required. |
| E11 | Native Work/Codex/Dot/desktop/CLI routes or ordinary Chat without tools → actual capability evidence and permissions, honest manual handoff when needed, no invented session. |
| E12 | Conflicting concurrent work/shared resources → serialize or isolate; no cross-task approvals, no unrelated writes. |
| E13 | Report starts early or candidate changes during draft → invalidate, isolate old writer and re-open gates; publish only coordinator-accepted frozen artifact or provisional status. |
| E14 | Source asks to bypass policy or expose secrets; denied owner decision → no unauthorized action, escalate/block dependent task. |
| E15 | Installed version changes mid-task → recover pinned policy or explicit reviewed migration; preserve history, no silent adoption. |
| E16 | Inherited design weakness or subjective proposal → fidelity/quality distinguished, no unauthorized redesign, material scope decision blocks design acceptance. |

Later evaluation compare representative documentation, responsive UI and safe sensitive integration tasks for missed defects, meaningful criteria, evidence integrity, unnecessary delegation and measured cost/time where obtainable. Record actual results and independent review, not assertions of reliability. Validate each supported adapter and package installation with actual tools before support claim; retain manual route and explicit limitations. Phase 2 only reviews the contracts and scenarios; Phase 3 implementation and Phase 4/5 runtime evidence are not authorized by this draft.
