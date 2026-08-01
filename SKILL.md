---
name: sol-luna-delivery
description: Coordinate a two-phase software delivery workflow in which Sol analyzes and writes a durable implementation handoff, then Luna executes that approved plan and verifies acceptance criteria. Use when the user says “按 Sol-Luna 流程”, asks Sol to plan and Luna to execute, requests a plan-to-execution model handoff, or resumes an implementation with “继续执行” after a Sol handoff was created.
---

# Sol-Luna Delivery

Use one durable plan file to separate architectural judgment from implementation. Treat the main-task model picker and subagent model availability as different surfaces.

## Select the phase

1. Enter **planning** when the user requests the Sol-Luna workflow and no ready handoff exists for the task.
2. Enter **execution** when the user says to continue or execute and a matching handoff has status `ready-for-luna` or `in-progress`.
3. If several ready handoffs could match, ask which file to use. Do not guess.
4. Do not claim to know the selected main-task model unless the environment exposes it.

## Planning phase — Sol

Ask the user to select **5.6 Sol** at the start only when that selection has not already been established. Then:

1. Read the repository instructions and inspect the relevant code, contracts, tests, and current working-tree state.
2. State material assumptions and resolve risky ambiguity before fixing implementation details.
3. Do not modify product code. The only allowed write is the handoff document.
4. Create `docs/implementation/YYYY-MM-DD-<task-slug>.md` using the structure below.
5. Make every step independently checkable and keep the scope no larger than required.
6. Set the handoff status to `ready-for-luna` only when it is executable without rediscovering the architecture.
7. Stop after saving the handoff. Tell the user exactly: `规划已完成。请切换到 5.6 Luna，然后回复“继续执行”。`

Use this handoff structure:

```markdown
# <Task title>

- Status: ready-for-luna
- Updated: YYYY-MM-DD
- Branch/worktree: <current location>

## Objective
## Current state and evidence
## Assumptions and decisions
## Scope
## Out of scope
## Contracts and data changes
## Implementation steps
- [ ] Step with files and expected outcome
## Validation
- [ ] Command or observable check
## Acceptance criteria
- [ ] User-visible or contract-level result
## Risks and rollback
## Execution notes
```

## Model handoff boundary

The skill cannot switch the main-task model. Require one manual switch after planning.

Do not substitute a Sol or Terra subagent for Luna when the user explicitly requested Luna. Only dispatch a Luna subagent if the active collaboration interface explicitly lists Luna as an allowed model. Otherwise, execute through the main task after the user switches its model.

When the user replies `继续执行`, assume the requested switch was completed; do not add a redundant confirmation question.

## Execution phase — Luna

1. Read the repository instructions and the entire selected handoff before editing.
2. Check that the handoff status is `ready-for-luna` or `in-progress`; change it to `in-progress` when implementation begins.
3. Follow the decisions, scope, file boundaries, contracts, validation, and acceptance criteria in the handoff.
4. Do not redesign the solution or add speculative features. Small implementation choices are allowed only when they preserve the documented contract.
5. If repository evidence contradicts a material assumption or requires a scope/contract change, stop and report the conflict. Do not silently rewrite the plan.
6. Preserve unrelated user changes and follow repository-specific Git/worktree rules.
7. Mark checklist items only after the corresponding work or validation succeeds.
8. Run the specified tests. Add narrowly relevant checks only when needed to prove an acceptance criterion.
9. Do not commit, push, deploy, or open a pull request unless the user explicitly requests it.
10. Set the handoff status to `complete` only after all required acceptance criteria pass. Record commands, results, and any residual risk under `Execution notes`.

## Completion response

Lead with the delivered outcome. Link the handoff and important changed files, summarize verification, and identify only genuine remaining risks. If incomplete, keep the handoff `in-progress` and state exactly what remains.
