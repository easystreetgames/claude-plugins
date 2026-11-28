---
description: Pick what to work on next by energy, from your Linear board. Shows what "next" would pick plus In Progress and Ready cards (unranked), asks how much energy you have, and suggests cards that match. To set the order, use prioritize:queue. Use when the user says things like "what should I work on", "help me plan my day", "I need to prioritize", "what can I pull", or "triage my tasks".
---

# Pull by Energy

Work is pulled kanban-style by current energy, not ranked. The board is never ordered by priority and the skill never outputs a "Top 3". It shows what is in flight and what is ready, asks how much energy the user has right now, and suggests cards that fit.

The one ordered thing is "next": the top unblocked Todo issue in the primary workspace, by priority, which the user sets in Linear. This skill shows it and never changes priorities; `prioritize:queue` proposes the order.

Linear is the only task source. Do not read or write `task:*` entities in the MCP memory graph, and do not read journal todo lists as tasks.

## Sources

Linear workspaces come from the user's `~/.claude/work-setup.md` (see **Linear workspaces** below). Read each listed workspace with its MCP server, scope and access. The **primary** workspace is the one "next" picks from and the only one this skill may write to, and only if its access is `write with consent` (see step 5).

If a listed server is not connected, say so in one line and continue with the others. If none is, say that the skill needs a Linear MCP server and stop.

**Next.** If the current repo has `documents/LINEAR-WORKFLOW.md`, its "Picking the next issue" section says how "next" picks an issue, and its Handoff section can name an issue to finish first. This skill only reads it.

## Steps

### 1. Load the board

Call `list_issues` on each source, once per state type, asking only for the fields you need (`title`, `status`, `statusType`, `estimate`, `labels`, `project`, `url`):

- **In Progress**: `state: "started"`
- **Ready**: `state: "unstarted"` (Linear calls it Todo by default)

Use state *types*, not names, so every workspace works. Leave out Backlog, Done, Canceled and Duplicate.

For each Ready card, check whether it is blocked: call `get_issue` with `includeRelations: true` and look at `blockedBy`. A card whose blocker is not Done or Canceled moves to **Waiting On** with the blocker named. Skip this check for In Progress cards.

A Ready card in the primary workspace labeled `awaiting approval` moves to **Awaiting Approval**: the next move is the user's review.

Work out what "next" would pick: an issue Handoff names as still in progress, otherwise the primary workspace's Ready card with the highest priority (Urgent, High, Medium, Low, then None) that isn't Waiting On, `awaiting approval` or `waiting`. Ties go to Linear's board order. Mark it `▶` wherever it appears.

### 2. Show the board

Present the board grouped by column. Every column is unranked; only the `▶` card is singled out. Within a column, group by workspace (primary first, then the rest in config order). Do not number cards or sort them by priority.

```
## Board

### In Progress
- ACM-16 Rework the onboarding flow
- SID-42 Settings page

### Ready
- ▶ ACM-201 Fix clipped button labels
- ACM-213 Copy pass on empty states

### Awaiting Approval
- ACM-215 Pricing page design

### Waiting On
- ACM-210 Deploy step — waiting on ACM-209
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

- **ACM-201 Fix clipped button labels** — a known-cause layout fix with a clear check at the end.
- **SID-42 Settings page** — already in progress; the next step is small.
```

Keep the reasons specific to the card. No generic productivity advice.

### 5. Pull (optional)

Ask: *"Want to pull one?"* If the user picks a **Ready card in the primary workspace** and its access is `write with consent`, offer to set it to In Progress with `save_issue` (`state: "In Progress"`) on its MCP server, and do it only on a yes. Never change estimates or relations, or anything in a `read-only` workspace. Change a priority only when the user asks.

If the user reports something mid-day (finished a card, hit a blocker, new work came in), tell them what to change in Linear in one line each. For cards in a `write with consent` workspace, offer to make the change; for `read-only` workspaces, the user makes it.

### 6. Plan the order

If no Ready card in the primary workspace qualifies for "next", or only one does, suggest `/prioritize:queue` in one line. Don't plan the order here.

## Linear workspaces

The user's Linear setup lives in `~/.claude/work-setup.md` (their home directory), in a **Linear workspaces** table:

```markdown
## Linear workspaces

| Workspace | Key | MCP server | Scope | Access | Primary |
|-----------|-----|------------|-------|--------|---------|
| Acme | ACM | linear | team Acme | write with consent | yes |
| Side project | SID | linear-side | assigned to me | read-only | |
```

- **Scope**: `team <name>` lists that team's issues (pass `team`). `assigned to me` lists only issues assigned to the user (pass `assignee: "me"`).
- **Access**: `read-only` means never write to that workspace. `write with consent` means write only after the user says yes to that specific change.
- **Primary**: at most one row. It's the workspace "next" picks from and `prioritize:queue` plans.

Call each workspace's tools on its MCP server (for example `mcp__linear__list_issues`).

**If the file or the table is missing**, set it up once, then continue: find the connected Linear MCP servers (tools named `mcp__<server>__list_issues`; `list_teams` on each shows its teams). Ask the user, in one message, which workspaces to include, the scope and access for each, and which one is primary. Write the table to `~/.claude/work-setup.md` (create the file, or add the section and leave the rest of the file alone) and say in one line where it is. If no Linear MCP server is connected, skip setup.
