# prioritize

Pull-by-energy work picker for Claude Code. Reads your Linear board, shows what "next" would pick (the top unblocked EAS Todo issue by priority) plus In Progress and Ready cards unranked, asks how much energy you have, and suggests cards that match.

## Setup

Connect the Linear MCP servers the skill reads:

- `linear-esg`: the EasyStreetGames workspace (team **EasyStreetGames**). Read, and written only when you say yes.
- `linear`: the Intusic workspace. Read-only; only issues assigned to you.

Either one alone works; the skill says which is missing. The MCP memory graph is no longer used.

## Usage

```
/prioritize:now
```

1. Loads In Progress (`started`) and Ready (`unstarted`, EAS's Todo) cards. Ready cards with an open blocker move to **Waiting On**, and ones labeled `awaiting approval` move to **Awaiting Approval**. Marks the card "next" would pick with `▶` (the repo's `documents/LINEAR-WORKFLOW.md` Handoff, if it names one, comes first).
2. Shows the board grouped by column, never numbered or sorted by priority.
3. Asks: low, medium or high energy (or how long you've got).
4. Suggests one to three cards that fit, finishing In Progress work first, with a one-line reason each.
5. Offers to move a pulled EAS card to In Progress. INT is never written.
6. Points you to `/prioritize:queue` when one or no Ready card is left for "next".

```
/prioritize:queue
```

Proposes the order of the open EAS issues: which Backlog issues move to Todo, each Todo issue's priority, and the `blockedBy` relations, with a reason for each place. On your approval it writes them to Linear.

## Changes in 3.0.0

- No more `documents/WORK-QUEUE.md`. Linear is the one list of work: "next" takes the top unblocked Todo issue by priority.
- `now` drops the Queue column, marks the "next" card with `▶`, and adds an Awaiting Approval column.
- `queue` plans Linear priorities, Backlog→Todo moves and blocks instead of writing queue rows.

## Changes in 2.1.0

- Reads `documents/WORK-QUEUE.md`: a Queue column, the `▶` step suggested first when it fits, and Backlog issues the queue names.
- New `/prioritize:queue`: propose a prioritized queue refill, written only on approval.

## Changes in 2.0.0

- No ranking, no morning kickoff, no "Today's Top 3". Work is pulled by energy.
- Tasks come from Linear, not `task:*` entities in the memory graph or journal todos.
