# Session Handoff

- Story / Session: `TM-DEMO-001` / `sdlc-TM-DEMO-001`
- Resume command: `claude --resume sdlc-TM-DEMO-001`
- Last verified state: Dry-run initialized; no SDLC phase has completed.
- Approval state: `Pending`
- Next action: Verify repository reconstruction and stop before Phase 1 delegation.
- Artifact map:
  - Phase 1 requirements: `docs/TM-DEMO-001/requirements.md` (not created)
  - Phase 2 architecture: `docs/TM-DEMO-001/architecture.md` (not created)
  - Phase 3 design review: `docs/TM-DEMO-001/design-review.md` (not created)
  - Phase 4 implementation plan: `docs/TM-DEMO-001/impl-plan.md` (not created)
  - Phase 5 implementation: (not created)
  - Phase 6 code review: `docs/TM-DEMO-001/code-review.md` (not created)
  - Phase 7 release notes: `docs/TM-DEMO-001/release-notes.md` (not created)
  - Phase 8 pull request: (not created)
- Branch / PR: `Not assigned` / PR not created
- Resume caveats: No MCP or launch flag was required for the read-only reconstruction check.

## Dry-Run Session Evidence

- Initial Codemie Claude session ID: `f21284e9-8550-4b48-ad6c-9d86ce320fe1` (verified resume result used the same session ID)
- Initial invocation: `codemie-claude --task "<read-only reconstruction prompt>" --agent sdlc-pipeline-orchestrator --name sdlc-TM-DEMO-001 --output-format json`
- Initial result: Session name `sdlc-TM-DEMO-001`, approval `Pending`, no completed phase, next action Phase 1 pending approval.
- Separate-instance resume: `codemie-claude --resume f21284e9-8550-4b48-ad6c-9d86ce320fe1 --task "<read-only reconstruction prompt>" --agent sdlc-pipeline-orchestrator --output-format json`
- Resumed result: Same session ID, same approval state and next action; only `docs/TM-DEMO-001/session-handoff.md` existed on disk.
- Modification check: No SDLC phase artifact or application file was created or changed during the dry run.
- Transcript caveat: Claude could remember the prior reconstruction in transcript context, but the on-disk handoff and glob were independently rechecked.

## Generated User Story

- ID: `TM-DEMO-001`
- Title: Filter tasks by completion status
- Priority: Medium
- Epic: Task list productivity
- As a: Task manager user
- I want: Filter the task list to show all, active, or completed tasks
- So that: I can focus on the task state that matters and leave existing task data unchanged

## Business Rules

- Supported filter values are `all`, `active`, and `completed`.
- `active` maps to tasks whose status is not `done`.
- `completed` maps to tasks whose status is `done`.
- Switching filters must not change task records or call a delete operation.
- Existing title search, add, delete, and inline-edit behavior remain available.
- Invalid or omitted filter values use `all`.

## BDD Acceptance Criteria

```gherkin
Feature: Filter tasks by completion status

  Scenario: Show all tasks by default
    Given tasks exist with both active and completed statuses
    When I open the task manager
    Then the task list contains active tasks
    And the task list contains completed tasks

  Scenario: Show only active tasks
    Given tasks exist with both active and completed statuses
    When I select the "Active" task filter
    Then the task list contains only tasks that are not completed

  Scenario: Show only completed tasks
    Given tasks exist with both active and completed statuses
    When I select the "Completed" task filter
    Then the task list contains only tasks whose status is "done"

  Scenario: Restore the complete task list
    Given the task filter is "Active" or "Completed"
    When I select the "All" task filter
    Then the task list contains every existing task

  Scenario: Combine status filtering with title search
    Given tasks exist with matching titles across active and completed statuses
    And the "Active" task filter is selected
    When I enter a matching title in search
    Then only matching active tasks are shown

  Scenario: Handle an invalid filter without changing data
    Given a caller supplies an unknown status filter
    When the task list applies the filter
    Then the task list behaves as if "All" was selected
    And no task is created, updated, or deleted
```
