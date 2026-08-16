# Good Task Examples — Action Item Capture Agent

## Purpose
These examples show what correct agent output looks like. Use these to calibrate field population, priority assignment, and flag behavior.

---

## Example 1 — Clean Task, Normal Priority, Due Date Set

**Input (from meeting summary):**
"Jane, can you send the updated roadmap to the stakeholders? I'd like to have that done by August 14th." Jane responded: "Yes, I can do that."

**Expected Output:**
- Task Name: Send updated roadmap to stakeholders
- Meeting Title: ACME Q3 Planning Call
- Assigned By: Sarah Johnson
- Project / Client: (blank — not mentioned)
- Start Date: August 7, 2026
- Due Date: August 14, 2026
- Priority: Normal
- Status: New
- Description: Sarah Johnson requested this during the ACME Q3 Planning Call. Board presentation is August 20th — roadmap must be finalized before then.
- Flag Status: Ready

---

## Example 2 — Clean Task, Low Priority, No Due Date

**Input (from meeting summary):**
"Jane, whenever you get a chance, can you review the vendor proposals for the analytics tool? No rush on this one."

**Expected Output:**
- Task Name: Review vendor proposals for new analytics tool
- Meeting Title: ACME Weekly Product Sync
- Assigned By: Derek Nguyen
- Project / Client: (blank — not mentioned)
- Start Date: August 5, 2026
- Due Date: (blank — no date stated)
- Priority: Low
- Status: New
- Description: Derek Nguyen requested this during the ACME Weekly Product Sync. No urgency stated.
- Flag Status: Ready

---

## Example 3 — Flagged Task, Ambiguous Due Date

**Input (from meeting summary):**
"Jane, can you get that to me sometime next week? The enterprise comparison doc."

**Expected Output:**
- Task Name: Prepare feature comparison doc for enterprise tier
- Meeting Title: ACME Sales and Product Alignment Call
- Assigned By: Sarah Johnson
- Project / Client: (blank)
- Start Date: August 8, 2026
- Due Date: (blank — flagged)
- Priority: Normal
- Status: New
- Description: Sarah Johnson requested this during the ACME Sales and Product Alignment Call. Timing language "sometime next week" was present but no specific date stated.
- Flag Status: Flagged for Jane's review
- Flag Reason on Due Date: "Timing language present but no specific date stated — confirm due date."
