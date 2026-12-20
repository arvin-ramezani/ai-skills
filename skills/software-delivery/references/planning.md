# Implementation-ready planning

Apply when the [workflow](workflow.md) requires planning. Scale depth to complexity and risk.

## Investigation and synthesis

The coordinator establishes the authorized outcome, source pin, baseline, risk and capabilities and assigns a distinct planner. Dispatch independent research only for material questions that benefit from it. Route findings and questions through the coordinator; workers do not delegate further.

Explore before asking. Inspect applicable repository instructions, approved decisions, relevant code and tests, schemas, entry points and [version-matched documentation](technical-documentation.md). Trace the relevant data flow, state and failures; identify existing patterns and verified locations. Distinguish facts, assumptions and proposed changes. Ask only about material uncertainty not resolved by reasonable read-only investigation. An obvious owner-intent contradiction may warrant early clarification. Resolve routine engineering choices within authority; obtain material owner decisions before finalization. Missing facts or authority block dependent work, not assumed approval.

The planner may inspect source and existing tests read-only, but does not implement or run implementation checks. The assignment ends at the plan handoff or plan correction.

## Output contract

Deliver a single complete, versioned implementation contract usable by a fresh production worker without the planning conversation. Use the [compact default](../templates/PLAN.md): Summary, Implementation changes, Verification and acceptance, and Assumptions and constraints. Add sections, diagrams, tables or ordered checkpoints only when they help communicate material complexity. Do not invent inapplicable content or require a fixed section count.

- Identify the exact task, baseline and relevant dependency state, intended outcome, authoritative requirements, verified gap and preserved scope.
- Group changes by functionality and state material approach, dependencies and ordering. Use verified paths or symbols where necessary to prevent ambiguity and label proposed locations. Avoid exhaustive inventories, repeated requirements and routine syntax prescriptions.
- For relevant complex work, specify interfaces and data flow, state transitions and authorization, validation and invariants, failure and partial recovery, migration and compatibility across rollout or rollback. For material races name the competing operations, shared state, lock order or serialization rule, and permitted outcomes in each ordering.
- Map requirements to observable acceptance and appropriate evidence, including relevant negative and regression paths, methods, expected results and responsible roles. Include commands or environment constraints when needed to reproduce a material check; planned checks do not grant permission or constitute evidence. Record deferred and prohibited checks and any material recovery or escalation boundaries.

Resolve material decisions in the plan; leave routine local choices within the agreed constraints to the author. A vague instruction to preserve concurrency is not an ordering contract.

Place the readable Markdown in an authorized task artifact location, outside canonical project documents unless requested. Return the exact reference, version and baseline. If file output is unavailable, deliver the full text in the worker response. A summary or completion notice is insufficient. Use [task state](state.md) for progress, discoveries, evidence, approval status and decision history. When revising, issue one complete replacement artifact, retaining unaffected decisions and tracking earlier versions and verdicts in task state. Apply [change control](authority.md#approval-and-change-control); routine implementation corrections stay with the responsible author without reopening an unchanged approved plan.

## Independent readiness review

The coordinator inspects the full artifact and routes that exact version and source evidence to a distinct reviewer. The reviewer opens it, verifies version and baseline, independently checks material sources and assesses completeness by substance, not headings. Challenge relevant race orderings, partial failures, compatibility and evidence. Cite the applicable plan content and source for findings.

Return APPROVED only when a fresh worker can implement without inventing a material decision; CHANGES REQUIRED with actionable findings for a correctable deficiency; BLOCKED when necessary evidence, authority or the complete artifact is unavailable. The coordinator returns findings to the planner, reuses the reviewer where possible and rejects a mismatch between the reviewed and deliverable artifact. Deliver the complete reviewed plan or readable full artifact with the verdict before requesting applicable [owner approval](authority.md#approval-and-change-control). Do not dispatch dependent authoring before applicable gates close. Do not substitute plan review for implementation review.

## Guidance and policy

[Codex Plan Mode](https://github.com/openai/codex/blob/b758c4ec54e544cf0ed758b32181f1650f68b75b/codex-rs/collaboration-mode-templates/templates/plan.md) informs evidence-first exploration, decision completeness, concise grouped changes and complete replacements. [Codex best practices](https://learn.chatgpt.com/guides/best-practices) recommends planning difficult tasks, and the [GPT-6.2 prompting guide](https://learn.chatgpt.com/guides/prompting-gpt-6-2-astra) emphasizes clear completion criteria and proportionate effort. [Rethinking skills and prompts](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra) favors contextual, nonredundant guidance. The portable four-heading default and the worker, approval, testing and security gates are Software Delivery policy, not OpenAI mandates. Codex-specific mode syntax and permissions do not transfer to other routes.

## Evaluation scenarios (not runtime evidence)

- Ordinary localized work yields a compact, actionable plan with no invented complexity.
- Complex security-sensitive work missing authority, ordering, recovery or compatibility is CHANGES REQUIRED; review the complete replacement with those decisions restored.
- A missing artifact or worker blocks its dependent stage where no authorized exception applies. A planner never substitutes for the author; verification and review remain independent.
- In-scope production corrections use existing approval; material changes go through renewed review and approval. Record evidence and outcomes separately from the approved plan.
