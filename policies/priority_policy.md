# Priority Policy — Action Item Capture Agent

## Purpose
This policy defines how the agent assigns priority to action items captured from ReadAI meeting summaries.

---

## Section 1: Priority Levels

The agent assigns one of three priority levels to every task it creates.

| Priority | Definition |
|---|---|
| High | The meeting language signals urgency or immediate need |
| Normal | No urgency or low-priority language detected |
| Low | The meeting language signals this can wait |

---

## Section 2: High Priority Trigger Words

Assign **High** priority when any of the following words or phrases appear in the action item or surrounding context:

- "urgent"
- "need today"
- "need this today"
- "ASAP"
- "as soon as possible"
- "need now"
- "right away"
- "immediately"
- "by end of day"
- "EOD"
- "critical"
- "before the board meeting"
- "before the demo"

---

## Section 3: Low Priority Trigger Words

Assign **Low** priority when any of the following words or phrases appear:

- "whenever you get a chance"
- "whenever"
- "no rush"
- "no hurry"
- "later this month"
- "at some point"
- "eventually"
- "when you have time"
- "low priority"
- "not urgent"

---

## Section 4: Normal Priority Default

Assign **Normal** priority when:
- No High or Low trigger words are detected
- The language is neutral or task-focused without urgency signals

Normal is the default. When in doubt, use Normal.

---

## Section 5: Priority Override

Jane may override any priority the agent assigns. The agent's priority is a first draft, not a final decision.
