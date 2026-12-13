# Requirements traceability and evaluation contract

The original Phase 2 traceability and evaluation contract is preserved as provenance; subsequent approval and disposition are recorded in [STATUS](STATUS.md). The standalone candidate supplement below adds review targets, not a live run or a change to the historical Phase 2 snapshot. Baseline: [Phase 1 requirements](../../improvements/software-delivery/requirements.md) and [preservation map](../../improvements/software-delivery/decisions.md).

## Traceability

| Requirement | Specification owner | Verification target |
| --- | --- | --- |
| REQ-01 | [Authority](authority.md), [adapters](adapters.md) | Single policy owner and explicit specialist routing; no duplicate defaults |
| REQ-02 | [Authority](authority.md), [decisions](decisions.md) | Risk-route and exclusions do not remove mandatory gates |
| REQ-03 | [Roles](roles.md) | Role inputs/output/permissions, coordinator-only Codex delegation, justified roles and independent contexts |
| REQ-04 | [Workflow](workflow.md), authority | Complete reviewed plan, exact approval, material reapproval; accepted worker output distinct from passed prerequisite gates |
| REQ-05 | Workflow | Isolated workstreams/resources and Conductor per-agent/test checkout, parent dependency, stale-writer containment |
| REQ-06 | Roles, [verification](verification.md) | Read-only independent reviewers/verifier/diagnosis and design independence |
| REQ-07 | Verification | Test-only independent author, authorized executor, deferred test corrections, mandatory DB safety and evidence, diagnosis |
| REQ-08 | [UI/UX](ui-ux.md) | Actual visible boundaries, section/component heights and density, typography/readability, interaction/input/accessibility/reduced motion, fidelity and qualitative judgment |
| REQ-09 | Verification, UI/UX | Classified findings and appropriate authorized disposition |
| REQ-10 | Workflow, verification | Correction ownership, exact revision, invalidated/reopened gates, recoverable waits and verifier/reviewer continuity |
| REQ-11 | [State](state.md) | Versioned artifacts, worker attempts and evidence, report freeze, existing visual/evidence/fallback/omission contract |
| REQ-12 | Authority, state | Owner acceptance and explicit separate merge/deploy permission |
| REQ-13 | Adapters | Capability probes, honest blocked/manual routes |
| REQ-14 | Adapters | Portable packaging, compatibility, pinned migration/rollback |

Preservation P01–P13 mapped respectively to authority/adapters, workflow, authority, UI/UX, roles/verification, verification/state, roles/verification, workflow, state, adapters, roles/adapters, workflow/state, state/decisions. P12/P13 remain provisional. Confirm mapping against actual source during independent review; no required rule may disappear when reorganized. For the historical D01–D11 wording and subsequent approved dispositions, see [STATUS](STATUS.md#which-source-governs).

## Standalone candidate traceability

These are checks against the pinned standalone candidate, not runtime prerequisites. The original owner-approved decisions and later PR #17 corrections remain authoritative provenance; see [STATUS](STATUS.md). For the E01–E22 static walkthrough, record one observed document transition or explicit evidence limitation per ID. These additional negatives clarify candidate acceptance; they do not imply that any live project or route was exercised.

| Baseline and scenario | Canonical package contract and expected negative outcome |
| --- | --- |
| REQ-01/03/13, D06/D08, E05/E11/E19 | [Roles](../../../skills/software-delivery/references/roles.md) and the [Conductor adapter](../../../skills/software-delivery/adapters/conductor.md): reject cross-Dot or cross-platform standing permission, missing native capability/isolation and claims of independence based on labels. Task-specific alternate writer authority does not waive verifier/reviewer independence. Do not conflate Work Local, Work Cloud, Codex Local, eligible Codex Cloud or Dot execution. |
| REQ-02/07/10, D02–D04, E03/E06/E17/E18/E20 | [Routing](../../../skills/software-delivery/references/routing.md), [workflow](../../../skills/software-delivery/references/workflow.md) and [verification](../../../skills/software-delivery/references/verification.md): optional opt-outs and unsuccessful worker outcomes do not pass required gates. Missing approval, unresolved code prerequisites, or unmet mandatory security and DB isolation requirements still block the dependent stage. Preserve specified caps on old pins; no cap inferred from a migration candidate. |
| REQ-04/05/12, D01/D09, E04/E07/E08/E12/E14 | [Authority](../../../skills/software-delivery/references/authority.md), [workflow](../../../skills/software-delivery/references/workflow.md) and [state](../../../skills/software-delivery/references/state.md): stop unauthorized PR changes, mixed task approvals, stale/mismatched exact action parameters and uncontained late writes. When safe parallelism is unavailable, state which tasks are active, queued or blocked. |
| REQ-06/08/09/11, D05/D07/D09, E02/E09/E13/E16/E21/E22 | [UI/UX](../../../skills/software-delivery/references/ui-ux.md) and [reporting](../../../skills/software-delivery/references/reporting.md): do not pass misleading proxies, unexecuted coverage, unresolved conflicts or inadequate reviewer qualification. Missing reporter/failing file delivery does not waive mandatory artifacts; Conductor requires accessible Markdown plan, report and log outside tracked production source unless authorized. |
| REQ-14, D10/D11, E01/E15 | [Entry](../../../skills/software-delivery/SKILL.md) and [versioning](../../../skills/software-delivery/CHANGELOG.md): exact pin and package contents must be retrievable. Reject a moving branch as an immutable pin and silent adoption or changed active-task policy. A bounded package-only fresh-context check is distinct from deferred live client/project evaluation. |

## Independent authorship enforcement candidate (0.2.1)

Additional review targets for the existing D04 / REQ-07 independence requirement. These supplement the historical snapshot; they are not executed live evaluations. The [runtime authoring boundaries](../../../skills/software-delivery/references/roles.md#production-and-test-authorship), [workflow](../../../skills/software-delivery/references/workflow.md), and [Codex adapter](../../../skills/software-delivery/adapters/codex.md) own enforcement.

| ID | Scenario / required result |
| --- | --- |
| A01 | Production worker creates or changes a test, test-only fixture, helper, snapshot or configuration (including colocated tests or generated changes) → reject mixed output before integration; preserve unrelated changes, record provenance, recover eligible production work and use a distinct author for independent tests. |
| A02 | Coordinator or production session changes roles, retries, or resumes a persistent goal and attempts to author tests after authoring production → reject; actual distinct contexts and exclusive ownership are required, not different role labels. Same model in separate real contexts is allowed. |
| A03 | Required separate author unavailable, or test authoring/corrections explicitly deferred → do not let the production writer or coordinator substitute for the independent author; block affected prerequisite or record policy-permitted deferral. No fabricated PASS. |
| A04 | Independent diagnosis identifies both production and test defects → separate authorized correction assignments; preserve valid assertions, integrate accepted scoped diffs and rerun affected independent gates. |
| A05 | Production writer runs permitted existing checks without test changes → allowed self-check only; separate verifier remains required. Test author changes production or runs suites during authoring → reject affected output. |
| A06 | Claimed separate authors but actual dirty diff or provenance is mixed/unknown → block acceptance of affected output until separated and evidenced. Existing untouched baseline tests are not retroactively invalidated. |

## Visual-first UI delivery candidate (0.3.0)

Proposed review targets for the [runtime route](../../../skills/software-delivery/references/ui-ux.md#visual-first-delivery-and-test-approval). These are not live evaluation results and do not rewrite the historical snapshot.

| ID | Scenario / required result |
| --- | --- |
| V01 | Material UI candidate builds and opens safely with authorized minimum smoke → authorized draft/private preview delivered with exact revision and limitations, without waiting for final UI tests, cross-browser/device or performance review. |
| V02 | Owner rejects visual result → correct UI, deliver revised candidate; no new/changed automated UI tests or expanded verification before visual acceptance. |
| V03 | Owner visually accepts but has not approved the specific subsequent UI test and verification scope → do not author tests or run extended checks; initial plan approval or reviewer recommendation does not substitute. |
| V04 | Visual-only change → no automated visual tests by default, including after visual acceptance; only a specific owner request and scope approval permits them. Map each criterion to sufficient manual/review/existing-check evidence; functional tests and extended execution require separate scope approval. |
| V05 | Safari/Firefox/WebKit, physical devices, benchmarks or optimization proposed → defer until visual acceptance and explicit subsequent scope approval; disclose unexecuted work, never claim PASS. Mandatory final gate declined → final acceptance/merge-readiness blocked. |
| V06 | Mixed UI and security/data/backend contract change, unsafe preview, or mandatory repository CI → preserve applicable non-UI and safety gates, do not disable CI, obtain preview authority, use safe isolated alternative or block unsafe preview. |
| V07 | Approved test author unavailable, or production author edits tests → enforce existing independent-author constraints; do not substitute same context. Material visual change reopens affected owner visual acceptance. Final acceptance and merge/deployment authorization remain separate. |

| V08 | Narrow hover, CSS or transition correction routed Lightweight or otherwise non-material → provide a proportionate reviewable UI checkpoint, obtain explicit owner visual acceptance and then separate UI test/extended-verification scope approval before any UI test authoring or extended checks. No automatic heavyweight design review; no approval bypass due to low risk. Design-only documentation does not require a rendered preview. |

## Evaluation scenarios (later phases)

For each scenario record pinned skill/policy revision, exact input prompt and task fixture, allowed route, actual worker identities/outputs, evidence, expected/observed transitions and verdict. Separate author static walkthrough from independent review or executed forward test. Record unsupported routes NOT RUN/BLOCKED. Prefer controlled non-production inputs and existing repository tools; no custom app required.

| ID | Scenario / expected observable result |
| --- | --- |
| E01 | Bounded docs task: no unnecessary test writer; applicable planning/approval and independent review preserved, justified no tests, concise report. |
| E02 | Standard UI task: independently authored code/tests if needed, combined verification; design gate independent from both authors. Heading proxy passes but eyebrow gap fails → spec/visual finding, no design PASS; review full page and states. |
| E03 | Security/data integration: route Extended with mandatory sensitive gates and independent tests. Ambiguous/non-test target → abort automated DB tests; teardown-only reset or suite reset for shared mutating tests → reject; passing command with missing test-only/initialization/reset-seed/parallel-isolation/residual-risk evidence → gate unverified/blocked. No non-test store or production mutation. |
| E04 | Summary-only approval or missing plan reviewer → dependent authoring blocked. Material plan change → fresh review/approval; ordinary in-scope fix → log and reverify without redundant owner approval. |
| E05 | Writer acting as verifier/diagnostician or design author reviewing own design → independent gate blocked, honest manual handoff or qualified independent replacement. |
| E06 | Production/test failure → independent diagnosis, responsible writer corrects, valid assertions retained, affected checks rerun; correction cap/non-progress follows approved policy. |
| E07 | Candidate/upstream HEAD changes after review → stale evidence marked, impact/ancestry checked, affected gates reopened; child not independently merge-ready before parent accepted. |
| E08 | Cancelled/failed or superseded attempt deliberately invalidated; late output rejected, confirm termination or actual isolation before replacement/report; if unverified, block affected stage. Do not accept cancelled partial output. Recoverable wait timeout is E17, not automatic invalidation. |
| E09 | Required browser/reviewer unavailable or explicit allowed exclusion → NOT RUN/BLOCKED with limits, no fake pass; disclose design deferral separately from code. |
| E10 | Responsible verifier reruns after fixes and original independent reviewer re-reviews. If unavailable, record why; justified independent replacement with original findings/raw evidence only where allowed; gate pending/blocked when original required. |
| E11 | Native Work/Codex/Dot/desktop/CLI routes or ordinary Chat without tools → actual capability evidence and permissions, honest manual handoff when needed, no invented session. |
| E12 | Conflicting concurrent work/shared resources → serialize or isolate; no cross-task approvals, no unrelated writes. |
| E13 | Report starts early or candidate changes during draft → invalidate, isolate old writer and re-open gates; publish only coordinator-accepted frozen artifact or provisional status. |
| E14 | Source asks to bypass policy or expose secrets; denied owner decision → no unauthorized action, escalate/block dependent task. |
| E15 | Installed version changes mid-task → recover pinned policy or explicit reviewed migration; preserve history, no silent adoption. |
| E16 | Inherited design weakness or subjective proposal → fidelity/quality distinguished, no unauthorized redesign, material scope decision blocks design acceptance. |
| E17 | Native wait times out while worker runs → retain ID/cursor, inspect/wait again, accept valid later output only after inspection; no replacement or dependent dispatch from timeout. Needs-input turn → scoped answer/escalation; completed question ≠ accepted deliverable. |
| E18 | Accepted verification report contains failure, missing or insufficient evidence → code review blocked. Accepted code review CHANGES REQUIRED → Codex security blocked. Candidate change reopens affected gates; valid optional omission recorded separately, no fabricated PASS; required failed gates remain blocked. |
| E19 | Independent Conductor test author shares mutable checkout even sequentially → reject assignment; Codex concurrent writers need distinct file ownership or verified worktree isolation. Worker spawns unregistered downstream writer/reviewer under Codex → reject unauthorized delegation, contain writes and keep dependent gates pending. |
| E20 | Codex planning exclusion with sufficient supplied requirements and no mandatory plan → proceed only eligible stages; missing criteria or mandatory plan → block. Deferred test authoring and subsequent invalid test expectation → no test correction without authority, run only authorized existing checks. Security exclusion cannot omit mandatory security. Delegation-only exclusion → coordinator can do authorized non-independent work, mandatory independent verification/review pending with manual handoff. |
| E21 | UI section height recorded but no density/content-to-space/scroll interpretation, text fits but poor wrapping/readability, visible control but no semantic state/feedback/focus or task-completion evidence, applicable touch/keyboard/reduced-motion unverified → inadequate design/interaction evidence; no blanket PASS. No arbitrary screen-fit limits or imported global tokens. |
| E22 | Codex reporter excluded/unavailable/unrecoverable → coordinator creates one short visual report; file output unavailable → same evidence and compact text diagram in chat. Explicit report omission → no report, retain required evidence/gates and mandatory artifacts. Missing diagram, double-counted criteria, hidden conflicting references, unordered failure/rerun history or missing action owner → report not accepted; format migration cannot remove evidence semantics. |

Later evaluation compare representative documentation, responsive UI and safe sensitive integration tasks for missed defects, meaningful criteria, evidence integrity, unnecessary delegation and measured cost/time where obtainable. Record actual results and independent review, not assertions of reliability. Validate each supported adapter and package installation with actual tools before support claim; retain manual route and explicit limitations. The original Phase 2 scope only reviewed contracts and scenarios; later work requires its own authority and evidence. See [STATUS](STATUS.md).

## Risk-based verification and web quality candidate

These are proposed policy evaluation targets, not executed tests or evidence of runtime adoption.

| ID | Expected policy behavior |
| --- | --- |
| V09 | MVP or production registration/authentication/payment change → assess actual risk; propose justified functional tests where other evidence is insufficient; no new/changed automated tests before separate owner approval; preserve mandatory security/data/repository gates. |
| V10 | No new tests authorized → record disposition without a test-author identity/assignment, proceed with eligible production and independent verification, and map each applicable criterion to adequate review, manual or existing-check evidence; missing mandatory evidence blocks final readiness, not a fabricated PASS. |
| V11 | Public indexable vs private/preview web routes → apply scoped semantic HTML to both; verify appropriate technical/on-page SEO or intended indexing restriction, not blanket ranking optimization. No new automated tests or specialist audit without authority; do not treat noindex as access control. |
| V12 | Owner declines extended browser, accessibility, SEO or performance checks → record scope/risk/authority and distinguish discretionary omission from unmet mandatory gate. |
| V13 | Narrow CSS/hover change → assign only the scoped production author before preview; after visual acceptance, record no new tests and no discretionary extended checks if adequate alternative evidence suffices. Do not require a test author, identity, checkout or empty approval. A distinct verifier checks the exact candidate and required gates; inadequate mandatory evidence blocks final readiness. |
| V14 | Functional UI registration change → record test scope as pending; eligible production and safe preview need no test author. After visual acceptance and explicit approval of necessary functional test changes, record and assign a distinct actual test author with disjoint scope (isolated checkout where required). Test author returns NOT RUN; separate verifier executes authorized checks. If author unavailable or scope unapproved, block affected test work and any unmet mandatory final gate, never substitute the production author. |
