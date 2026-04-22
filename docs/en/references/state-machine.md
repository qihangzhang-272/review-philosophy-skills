# State Machine Reference

## Transition Table

| State | Entry Condition | Exit Condition | Exits To |
|---|---|---|---|
| `UNSELECTED` | Initial state | A critical chain has been selected | `SELECTED` |
| `SELECTED` | Chain selected but nodes not mapped | Node list and boundaries are defined | `MAPPED` |
| `MAPPED` | Nodes are mapped | At least one investigation task is added to `QUEUE.md` | `TASK_QUEUED` |
| `TASK_QUEUED` | Queue has pending tasks | An agent starts a task | `INVESTIGATING` |
| `INVESTIGATING` | Task in progress | Evidence found, blocked, or task completed with no issue | `EVIDENCE_FOUND`, `BLOCKED`, or `TASK_QUEUED` |
| `EVIDENCE_FOUND` | Real code evidence found | Evidence written and queue updated | `FIX_PENDING` or `TASK_QUEUED` |
| `BLOCKED` | External information is required | Blocker is resolved | `INVESTIGATING` |
| `FIX_PENDING` | Confirmed issue awaits fix | Fix completed | `VERIFY_PENDING` |
| `VERIFY_PENDING` | Fix awaits review | Verification passes or fails | `TASK_QUEUED` or `FIX_PENDING` |
| `STABLE` | All tasks complete and no pending fix/review remains | Choose next chain | `ARCHIVED` |
| `ARCHIVED` | Chain is stable or paused | Choose a new chain | `UNSELECTED` |

## Hard Conditions for `STABLE`

All must be true:

- No active or pending investigation tasks in `QUEUE.md`.
- No pending review tasks in `QUEUE.md`.
- Every `EVIDENCE_FOUND` issue has either moved into `FIX_PENDING` or has already been fixed and verified.

## Hard Conditions for `BLOCKED`

Any one is enough:

- Code must be executed to verify runtime behavior.
- An external system response is required.
- A code path exists but the execution result cannot be determined statically.

