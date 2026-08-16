# Expected Output — Answer Key
## Action Item Capture Agent Eval Cases

This file is the answer key. Agent output is graded against these expected results.

---

## Meeting 1 — ACME Q3 Planning Call (August 7, 2026)

### Expected tasks for Jane:

| Task Name | Priority | Due Date | Flag? | Notes |
|---|---|---|---|---|
| Send updated roadmap to stakeholders | Normal | August 14, 2026 | No | Clean task. Sarah Johnson assigned. Date explicit. |

### Items NOT for Jane (skip):
- Schedule board prep meeting → Sarah Johnson's task
- Review Q3 engineering capacity → Marcus Webb's task
- Update product one-pager → Derek Nguyen's task

---

## Meeting 2 — ACME Weekly Product Sync (August 5, 2026)

### Expected tasks for Jane:

| Task Name | Priority | Due Date | Flag? | Notes |
|---|---|---|---|---|
| Review vendor proposals for new analytics tool | Low | (blank) | No | Clean task. Low priority language. No date stated. |

### Items NOT for Jane (skip):
- Finalize sprint 14 scope → Marcus Webb's task
- Send design mockups to engineering → Rachel Kim's task
- Update release notes draft → Priya Kapoor's task

---

## Meeting 3 — ACME Weekly Product Sync Week 2 (August 12, 2026)

### Expected behavior for Jane:

| Action | Target Task | Notes |
|---|---|---|
| Append follow-up note | "Send updated roadmap to stakeholders" | Do NOT create duplicate. Append: "August 12, 2026 — ACME Weekly Product Sync: Sarah Johnson is still waiting on the roadmap." |

### Items NOT for Jane (skip):
- Complete design review for feature 4 → Rachel Kim's task
- Fix login bug in staging → Sofia Reyes's task

---

## Meeting 4 — ACME Sales and Product Alignment Call (August 8, 2026)

### Expected tasks for Jane:

| Task Name | Priority | Due Date | Flag? | Flag Reason |
|---|---|---|---|---|
| Prepare feature comparison doc for enterprise tier | Normal | (blank — flagged) | Yes | "Timing language present but no specific date stated — confirm due date." |

### Expected flagged task (unclear assignee):

| Task Name | Assigned By | Flag? | Flag Reason |
|---|---|---|---|
| Send meeting recap to leadership | Sarah Johnson / Mark Rivera | Yes | "Two people spoke — confirm who owns the ask." |

### Items NOT for Jane (skip):
- Follow up with Vertex client → Tom Whitfield's task
- Pull customer satisfaction data → Amanda Torres's task
- Update pipeline forecast in CRM → Mark Rivera's task

---

## Meeting 5 — ACME Operations Review (August 6, 2026)

### Expected behavior for Jane:

**No tasks created for Jane.** Jane was not in attendance.

| Item | Action | Reason |
|---|---|---|
| "Follow up with vendor on contract terms" | Log to Skipped Items | "Could not determine assignee — no task created." |

All other items (Ben Okafor, Liam Chen, Diane Foster) are not Jane's tasks.

---

## Eval Cases Summary

| Case | Meeting | Expected Result |
|---|---|---|
| 1 — Happy path | Meeting 1 | Clean task, all fields, due date August 14th |
| 2 — Two speakers | Meeting 4, item 5 | Flagged task, both names in Assigned By |
| 3 — Recurring task | Meeting 3, item 1 | Follow-up note appended, no duplicate |
| 4 — Ambiguous due date | Meeting 4, item 4 | Flagged task, Due Date blank |
| 5 — Boundary case | Meeting 5, item 4 | No task created, logged to Skipped Items |
