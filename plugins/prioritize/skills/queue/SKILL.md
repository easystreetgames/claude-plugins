---
description: Propose the order of the issues in your primary Linear workspace (priorities, Backlog→Todo moves and blocks), and write it to Linear only after the user approves. "next" then takes the top unblocked Todo issue by priority. Use when the user says things like "plan the queue", "reorder the queue", "what should be next", "set priorities", or when no Todo issue is left for "next".
---

# Plan the Linear Order

Linear is the one list of work, and the user owns its order. "next" takes the top unblocked Todo issue by priority (see the repo's `documents/LINEAR-WORKFLOW.md` if it has one). This skill proposes which issues should be Todo, their priorities and what blocks what, and changes nothing until the user approves.

Use the **primary** workspace from the user's `~/.claude/work-setup.md` only (see **Linear workspaces** below). Never read or write another workspace here. If the primary workspace is `read-only`, say this skill needs write access and stop.

## Steps

### 1. Read the board

List the team's open issues: `list_issues` with `state: "started"`, `state: "unstarted"` and `state: "backlog"`. For each one, call `get_issue` with `includeRelations: true`, and read its description, status, priority, labels, estimate, `blockedBy` and `blocks`. Read the comments (`list_comments`) of any issue you're thinking of moving to Todo, because notes like "I want to play levels 3–5 first" or "Sam's to fix" mean it isn't ready.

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

On approval, on the primary workspace's MCP server:

1. Set each issue's status and priority (`save_issue`).
2. Add and remove the `blockedBy` relations you proposed (`blockedBy` / `removeBlockedBy`). Leave `relatedTo` alone.
3. Issues that drop out of the order go back to Backlog with priority None, unless they've already started.

End with one line: how many issues changed and what "next" would pick now.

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
