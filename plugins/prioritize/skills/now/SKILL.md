---
description: Pick what to work on next by energy, from your Linear board. Shows what "next" would pick plus In Progress and Ready cards (unranked), asks how much energy you have, and suggests cards that match. To set the order, use prioritize:queue. Use when the user says things like "what should I work on", "help me plan my day", "I need to prioritize", "what can I pull", or "triage my tasks".
---

# Pull by Energy

Work is pulled kanban-style by current energy, not ranked. The board is never ordered by priority and the skill never outputs a "Top 3". It shows what is in flight and what is ready, asks how much energy the user has right now, and suggests cards that fit.

The one ordered thing is "next": the top unblocked EAS Todo issue by priority, which the user sets in Linear. This skill shows it and never changes priorities; `prioritize:queue` proposes the order.

Linear is the only task source. Do not read or write `task:*` entities in the MCP memory graph, and do not read journal todo lists as tasks.

## Sources

| Workspace | MCP server | Scope | Access |
|-----------|-----------|-------|--------|
| EasyStreetGames (EAS) | `linear-esg` | team **EasyStreetGames** | read; write only with consent (see step 5) |
| Intusic (INT) | `linear` | issues assigned to `me` | **read-only**, never write |

If one server is not connected, say so in one line and continue with the other. If neither is, say that the skill needs a Linear MCP server and stop.

**Next.** If the current repo has `documents/LINEAR-WORKFLOW.md`, its "Picking the next issue" section says how "next" picks an EAS issue, and its Handoff section can name an issue to finish first. This skill only reads it.

## Steps

### 1. Load the board

Call `list_issues` on each source, once per state type, asking only for the fields you need (`title`, `status`, `statusType`, `estimate`, `labels`, `project`, `url`):

- **In Progress**: `state: "started"`
- **Ready**: `state: "unstarted"` (EAS calls it Todo)

Use state *types*, not names, so both workspaces work. Leave out Backlog, Done, Canceled and Duplicate.

For each Ready card, check whether it is blocked: call `get_issue` with `includeRelations: true` and look at `blockedBy`. A card whose blocker is not Done or Canceled moves to **Waiting On** with the blocker named. Skip this check for In Progress cards.

A Ready EAS card labeled `awaiting approval` moves to **Awaiting Approval**: the next move is the user's review.

Work out what "next" would pick: an issue Handoff names as still in progress, otherwise the EAS Ready card with the highest priority (Urgent, High, Medium, Low, then None) that isn't Waiting On, `awaiting approval` or `waiting`. Ties go to Linear's board order. Mark it `▶` wherever it appears.

### 2. Show the board

Present the board grouped by column. Every column is unranked; only the `▶` card is singled out. Within a column, group by workspace (EAS, then INT). Do not number cards or sort them by priority.

```
## Board

### In Progress
- EAS-16 Rethink prioritize so it reads Linear
- INT-42 Instrument representation

### Ready
- ▶ EAS-201 Town Day: canvas text at least 12px
- EAS-213 Town Day text pass

### Awaiting Approval
- EAS-215 Hot Fuse design

### Waiting On
- EAS-210 Deploy step — waiting on EAS-209
```

If no card qualifies for "next", say so in one line. Omit an empty column. If In Progress has more than three cards, say so in one line: finishing something may beat pulling something new.

### 3. Ask about energy

Ask one question and wait for the answer:

*"How much energy do you have right now: low, medium, or high? (Or tell me how long you've got.)"*

### 4. Suggest matching cards

Size each card from what Linear says about it: its `estimate` if set, otherwise its labels, title and (if needed) its description. Then match:

- **Low**: small, mechanical or well-specified work: a fix with a known cause, docs, a close-out, a review, finishing a nearly done In Progress card.
- **Medium**: a normal build step with a clear spec.
- **High**: design work, open-ended problems, anything new or hard to start.

Suggest one to three cards that fit. Order of preference when more than one fits: the `▶` card (say "next" works it), then In Progress cards (finishing beats starting), then the rest. Other Ready cards aren't workable through "next" until they reach `▶`, so if you suggest one, say so and offer to raise its priority. For each, give one sentence on why it matches the stated energy. If nothing fits, say so and name the closest card.

```
## Fits low energy

- **EAS-201 Town Day: canvas text at least 12px** — a known-cause layout fix with a clear check at the end.
- **INT-42 Instrument representation** — already in progress; the next step is small.
```

Keep the reasons specific to the card. No generic productivity advice.

### 5. Pull (optional)

Ask: *"Want to pull one?"* If the user picks a **Ready EAS card**, offer to set it to In Progress with `save_issue` (`state: "In Progress"`) on `linear-esg`, and do it only on a yes. Never change estimates or relations, or anything on INT. Change a priority only when the user asks.

If the user reports something mid-day (finished a card, hit a blocker, new work came in), tell them what to change in Linear in one line each. For EAS cards, offer to make the change; for INT, the user makes it.

### 6. Plan the order

If no EAS Ready card qualifies for "next", or only one does, suggest `/prioritize:queue` in one line. Don't plan the order here.
