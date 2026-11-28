# prioritize

Pull-by-energy work picker for Claude Code. Reads your Linear board, shows what "next" would pick (the top unblocked Todo issue in your primary workspace, by priority) plus In Progress and Ready cards unranked, asks how much energy you have, and suggests cards that match.

## Setup

Connect one or more Linear MCP servers. The skills read your Linear workspaces from `~/.claude/work-setup.md`. The first time you run it without that file, the skill asks which workspaces to use and writes the file for you. See the [marketplace README](../../README.md#linear-setup) for the format.

Each workspace has a scope (a team, or only issues assigned to you) and an access level (`read-only`, or `write with consent`). One workspace is **primary**: "next" picks from it and `/prioritize:queue` plans it.

## Usage

```
/prioritize:now
```

1. Loads In Progress (`started`) and Ready (`unstarted`, Linear's Todo) cards. Ready cards with an open blocker move to **Waiting On**, and ones labeled `awaiting approval` move to **Awaiting Approval**. Marks the card "next" would pick with `▶` (the repo's `documents/LINEAR-WORKFLOW.md` Handoff, if it names one, comes first).
2. Shows the board grouped by column, never numbered or sorted by priority.
3. Asks: low, medium or high energy (or how long you've got).
4. Suggests one to three cards that fit, finishing In Progress work first, with a one-line reason each.
5. Offers to move a pulled card in the primary workspace to In Progress. A `read-only` workspace is never written.
6. Points you to `/prioritize:queue` when one or no Ready card is left for "next".

```
/prioritize:queue
```

Proposes the order of the open issues in your primary workspace: which Backlog issues move to Todo, each Todo issue's priority, and the `blockedBy` relations, with a reason for each place. On your approval it writes them to Linear.

## Changes in 3.1.0

- Linear workspaces come from `~/.claude/work-setup.md` instead of being built in. The skill sets the file up on first run.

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
