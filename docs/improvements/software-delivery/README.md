# Software delivery — Phase 1 discovery

Status: audit and requirements proposal for [roadmap #14](https://github.com/arvin-ramezani/ai-skills/issues/14); not a governing policy or implementation specification. Reviewed source baseline: [`6b9141248ee8d1426c2c87c2b88cdabebf20313b`](https://github.com/arvin-ramezani/ai-skills/tree/6b9141248ee8d1426c2c87c2b88cdabebf20313b). Research accessed 2026-12-10.

## Read in order

- [Inventory and ownership](inventory.md): existing skills, policy, packaging and concurrent changes.
- [Research and capabilities](research.md): dated official sources, observed capabilities, unverified routes.
- [Preservation and decision register](decisions.md): rule-level migration constraints, conflicts and recommendations awaiting approval.
- [Requirements and risks](requirements.md): goals, exclusions, boundary conditions and proposed acceptance scenarios for specification.

## Phase 1 disposition

The owner requested a documentation-driven first version: no new Python, Node.js, application, database or API service dependency. Existing optional installation/packaging tools are not removed.

The audit compares the actual owner-supplied Conductor v0.3 proposal and checked-in Codex conventions, not assumed parity. Neither a proposed policy nor this audit overrides active task approvals. Public documents contain generalized findings only; private execution evidence and the original owner policy are not republished here.

Phase 2 should resolve the decision register and write independently reviewed canonical specifications. Recheck current main and provisional PRs before migration. This phase does not create a runtime skill, install anything, change existing skill instructions, or close the parent roadmap.

Verification scope: source inventory, document review, dated official research and structural checks of the proposed files. Native cross-client orchestration, independent review, package installation and evaluation runs are not established by this discovery; obtain independent review of this PR before accepting it.
