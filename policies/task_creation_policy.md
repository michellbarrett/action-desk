# Task Creation Policy — Action Item Capture Agent

## Purpose
This policy defines what the agent creates, when it flags, when it skips, and what it must never do.

---

## Section 1: Required Fields

Every task the agent creates must have at minimum:
- Task Name (actionable, clear title)
- Meeting Title (or fallback format if unnamed)
- Start Date (the meeting date)

All other fields are populated when available and left blank when not.

---

## Section 2: Unnamed Meeting Fallback

If a meeting has no title in the ReadAI summary, use this format:
**"Meeting — [Date] [Time]"**

Example: "Meeting — August 7, 2026 10:00am"

Never leave the Meeting Title field blank.

---

## Section 3: Escalation Triggers

The agent stops and flags — never guesses — when any of the following occur:

**Trigger 1 — Partial assignee ambiguity**
Two people were speaking when the action item was mentioned. Agent cannot confirm which one directed it to Jane.
- Action: Create flagged task. Assigned By shows both names (e.g., "Sarah Johnson / Mark Rivera"). Flag reason: "Two people spoke — confirm who owns the ask."

**Trigger 2 — No assignee determinable**
No name attached, no confirmation from Jane, no context pointing to Jane.
- Action: Do NOT create a task or flagged task. Log to Skipped Items with meeting name, date, exact line from summary, and reason: "Could not determine assignee — no task created."

**Trigger 3 — Task description too vague**
The action item cannot be turned into a clear, actionable title.
- Action: Create flagged task. Task Name field flagged red. Flag reason: "Wording was ambiguous — confirm the exact deliverable."

**Trigger 4 — Ambiguous due date language**
Timing language present but no specific date or day name stated.
- Action: Leave Due Date blank. Flag Due Date field. Flag reason: "Timing language present but no specific date stated — confirm due date."

**Trigger 5 — Possible duplicate**
A task with the same or similar name already exists in the application.
- Action: Create flagged task. Flag reason: "Similar task already exists — confirm this is a new item or a follow-up."

---

## Section 4: Duplicate Detection

Before creating any task, the agent checks the task application for an existing task with the same name.

- Exact match found: append a follow-up note to the existing task description. Format: "[Meeting Title] [Date]: [Name] is still waiting on this." Do not create a new task.
- Similar match (not exact): create a flagged task per Trigger 5 above.
- No match: create a clean task.

---

## Section 5: What the Agent Must Never Do

- Set a due date that was not explicitly stated as a specific date or day name
- Create a task when the assignee cannot be determined
- Send any message or notification
- Mark any task complete
- Delete any task or record
- Overwrite edits Jane has already made
- Guess or fabricate any field value

---

## Section 6: Skipped Items Log

Every item the agent skips must be logged with:
- Meeting name and date
- Exact line from the summary
- Skip reason
- "Add to my tasks" option for Jane to promote manually
