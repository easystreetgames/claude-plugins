---
description: Propose the order of the EasyStreetGames Linear issues (priorities, Backlog→Todo moves and blocks), and write it to Linear only after the user approves. "next" then takes the top unblocked Todo issue by priority. Use when the user says things like "plan the queue", "reorder the queue", "what should be next", "set priorities", or when no Todo issue is left for "next".
---

# Plan the Linear Order

Linear is the one list of work, and the user owns its order. "next" takes the top unblocked Todo issue by priority (see the repo's `documents/LINEAR-WORKFLOW.md` if it has one). This skill proposes which issues should be Todo, their priorities and what blocks what, and changes nothing until the user approves.

Use the `linear-esg` MCP only (team **EasyStreetGames**). Never read or write another workspace here.

## Steps

### 1. Read the board

List the team's open issues: `list_issues` with `state: "started"`, `state: "unstarted"` and `state: "backlog"`. For each one, call `get_issue` with `includeRelations: true`, and read its description, status, priority, labels, estimate, `blockedBy` and `blocks`. Read the comments (`list_comments`) of any issue you're thinking of moving to Todo, because notes like "Rob plays levels 3–5 first" or "Eric's to fix" mean it isn't ready.

If the repo has `documents/LINEAR-WORKFLOW.md`, read its Handoff section too.

### 2. Propose an order

Propose the order of the Todo issues as a table in chat, top first. Show the issues that are already Todo and up to five Backlog issues worth moving up:

| # | Issue | Now | Proposed | Why here |
|---|---|---|---|---|

- **Now** and **Proposed** show status and priority, e.g. `Backlog · None` → `Todo · High`.
- Put blockers first, then unblocked work that unblocks others, then work that continues something just finished.
- Use Urgent, High, Medium and Low for a split that's as even as possible, front to back. If there are fewer than four issues, use the top of the scale only. A blocker's priority is at least as high as the priority of the issue it blocks.
- List any `blockedBy` relations to add or remove.
- Give each row a one-sentence reason for its place.

Below the table, list what you left out and why: waiting on someone, `awaiting approval`, too vague to start, or superseded. Leave In Progress issues and `awaiting approval` issues where they are, unless the user asks.

### 3. Wait for approval

Ask the user to approve the proposal or change it. Write nothing before that. Revise and propose again as often as they ask.

### 4. Write it

On approval, on `linear-esg`:

1. Set each issue's status and priority (`save_issue`).
2. Add and remove the `blockedBy` relations you proposed (`blockedBy` / `removeBlockedBy`). Leave `relatedTo` alone.
3. Issues that drop out of the order go back to Backlog with priority None, unless they've already started.

End with one line: how many issues changed and what "next" would pick now.
