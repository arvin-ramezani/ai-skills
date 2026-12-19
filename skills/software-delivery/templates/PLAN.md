# Implementation plan — <task ID> — <version>

Fill this artifact from the inspected repository and approved requirements. Replace every placeholder with task-specific content. Mark genuinely inapplicable sections N/A with a reason. Keep the approved plan separate from review findings and owner decisions. Do not edit canonical project documents to store review findings.

## 1. Scope and authority

- Outcome and observable user/system behavior:
- Repository, branch/PR, full baseline SHA and dependencies:
- Authoritative requirements and decisions, with links/sections:
- In scope, exclusions, behavior to preserve:
- Risk route, material constraints and unresolved decisions:

## 2. Verified current behavior

Trace the actual entry point through relevant calls, persistence and responses. Distinguish observed source behavior from assumptions.

| Source path and symbol at baseline | Current responsibility and behavior | Gap against requirement |
| --- | --- | --- |
| <verified location> | <what happens now> | <requirement and gap> |

Record relevant existing tests, architecture patterns and version-matched documentation. Link source evidence and explain any unavailable evidence or contradictions.

## 3. Decisions and technical contract

- Chosen approach and rationale, including reused patterns:
- Interfaces, inputs/outputs, validation, authorization and error behavior:
- Data/schema changes, defaults, migration/backfill and compatibility:
- State transitions, concurrency/ordering, failure and recovery invariants:
- Rollout and rollback constraints:
- Open material decisions and owner needed to resolve them:

Describe applicable contracts precisely enough that a fresh implementation worker need not invent product, security or architecture decisions. Use a state/decision table where outcomes differ.

## 4. Implementation map

| Existing or proposed path / symbol | Required change and reason | Requirement / criterion IDs |
| --- | --- | --- |
| <verified existing location or proposed new path> | <specific change> | <IDs> |

## 5. Ordered implementation checkpoints

For each checkpoint record its dependencies, coherent end-to-end change, affected paths, constraints, completion criteria and permitted checks. State what can safely be decided during implementation and what requires escalation.

### Checkpoint <ID> — <outcome>

- Depends on:
- Changes and boundaries:
- Completion criteria:
- Permitted checks and expected result:
- Failure / rollback handling:

## 6. Acceptance and verification

| Criterion ID / source | Observable result and negative cases | Verification method and expected evidence | Responsible role / limits |
| --- | --- | --- | --- |
| <ID> | <specific outcome> | <command or inspection, expected result> | <role, authorized or deferred> |

Cover relevant boundaries, concurrency, failures, compatibility and regressions. For quantitative behavior specify units, endpoints and boundary conditions. Distinguish planned checks from executed evidence. Record test authoring and execution authorization separately; deferred behavioral tests remain NOT RUN.

## 7. Delivery boundaries

- Required workers, order, independence and exclusive write scopes:
- Approval gates, stop/escalation conditions and candidate invalidation:
- Authorized commands/environments and prohibited actions:
- UI changes if applicable: initial viewport, states, rendered assessment, visual acceptance and separately authorized later scope:
- Web changes if applicable: semantic HTML, indexing intent, SEO/accessibility criteria and justified exclusions:
- Completion handoff: exact candidate, diff, criterion evidence, deviations and blockers:

## 8. Review and approval references

- Complete plan artifact/version and accessible location:
- Independent plan review verdict and evidence reference:
- Owner approval status and reference for this exact version:

The coordinator records review and approval separately. Unreviewed plans and unresolved material decisions do not authorize implementation.
