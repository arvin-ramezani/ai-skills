# Software delivery — canonical specifications

Status: DRAFT FOR INDEPENDENT REVIEW AND OWNER APPROVAL. Not an active skill, permission grant, or replacement policy. Roadmap: [#14](https://github.com/arvin-ramezani/ai-skills/issues/14). Phase 1: [discovery](../../improvements/software-delivery/README.md), independently reviewed at [11b7ed47bbbb82ad031a5e14c53d977687c557ec](https://github.com/arvin-ramezani/ai-skills/commit/11b7ed47bbbb82ad031a5e14c53d977687c557ec), [PR #15](https://github.com/arvin-ramezani/ai-skills/pull/15). Parent PR remains unmerged at authoring; reconcile ancestry and accepted content before final acceptance. Provisional PRs #12/#13 must likewise be reconciled before modifying their skill contracts.

## Purpose and scope

Specify a reusable, documentation-driven workflow for native AI agents and manual handoffs. No new executable, service, database, API integration, plugin dependency or runtime skill in Phase 2. Existing Conductor v0.3 and checked-in Codex conventions remain governing on their respective tasks until explicit migration; never use these drafts to relax a current gate. Preserve specialist skills as domain authorities.

## Canonical owners

| Contract | Read when |
| --- | --- |
| [Authority and routing](authority.md) | Intake, modes, exclusions, approval and policy decisions |
| [Workflow and integration](workflow.md) | Stage transitions, eligibility, corrections, parallel work |
| [Role contracts](roles.md) | Assigning and accepting workers, independence and permissions |
| [Verification and review](verification.md) | Test and review gates, findings and revision evidence |
| [UI/UX contract](ui-ux.md) | Material interface work, measurable and qualitative acceptance |
| [State and reporting](state.md) | Task artifacts, evidence, recovery and final delivery |
| [Platform adapters and migration](adapters.md) | Actual capabilities, portable packaging and version changes |
| [Decision register](decisions.md) | Owner disposition of proposed changes before implementation |
| [Acceptance and evaluation](acceptance.md) | Traceability, negative cases and release gates |

These documents are proposed contracts with explicit policy alternatives. "Must" denotes a proposed invariant or an existing preserved safeguard, not a claim of approval of the shared framework. Where a decision ID is open, the existing applicable policy controls current work; Phase 3 must not encode the proposed resolution as a default until approved. For sources and dated platform evidence, use [Phase 1 research](../../improvements/software-delivery/research.md).

## Phase 2 exit gate

Independent review of the complete specification set against REQ-01–14, P01–13, D01–11 and actual governing sources; resolution of required findings and explicit owner approval of the reviewed revision and material policy choices. Recheck parent and upstream changes, preserve existing policies, and stop before runtime skill implementation. This PR alone does not certify native orchestration or package compatibility.
