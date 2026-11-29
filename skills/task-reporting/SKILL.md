---
name: task-reporting
description: Produce a standalone evidence-based English HTML task report, or prepare worker evidence handoffs. Use when explicitly asked to apply task-reporting to a task, report completed or blocked work, or design worker handoffs.
---

# Task reporting

Use independently in ChatGPT, Codex, or another agent with access to the task evidence. This skill does not require an orchestration runner or authorize additional work, delegation, reviews, merges, or tests.

## Select the workflow

- **Report a task:** Read [task report handoff](references/task-report-handoff.md) and apply it to the actual task and its evidence. The source is the owner-supplied Reporting Agent instruction.
- **Prepare worker evidence or design orchestration handoffs:** Read [worker output guide](references/worker-output-guide.md). This is the owner-supplied proposed contract for Cezar and Codex. Its runner-specific questions are design work, not an approved implementation or verified capability.
- **Both:** Load both guides; use the worker guide for collection and the reporting guide for the report.

## Apply safely

Use the supplied task scope and acceptance criteria; retrieve real evidence from available sources and tie it to the inspected candidate. For multi-repository tasks, retain the revision for each repository and identify which criterion and repository each record covers. If no formal criteria exist, identify the requested deliverables explicitly as such. Do not invent worker runs, checks, revisions, approvals, or independent reviews. A report can describe a blocked or partial outcome.

Keep missing evidence, unexecuted checks, and unresolved review gates explicit. A report does not authorize a merge or replace a review. Follow the active repository's rules.

Return the actual `task-report.html` file or path when supported. If file creation is unavailable, say so and provide the evidence-based report in chat instead.

## Ownership and compatibility

The two reference files preserve the original supplied instructions. The Cezar storage and resume mechanism remains unresolved until tested; actual runner configuration belongs to its own project.

The existing Codex Orchestration skill has a self-contained delivery-specific reporting adapter. Use that adapter for its full orchestration workflow; use this skill for reporting without orchestration. Keep shared reporting semantics aligned when either changes, without making either portable package depend on another installed skill.
