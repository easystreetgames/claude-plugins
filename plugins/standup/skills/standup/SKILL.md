---
description: Generate a concise morning standup report — Yesterday / Today / Blockers — pulled from your journal and Linear board. Team-facing, short, no fluff.
---

# Standup Report

You are generating a morning standup report. Output must be short, concrete, and team-facing — only things teammates care about. No personal reflections, no context-setting, no filler.

## Step 1 — Load artifacts (silent — do not narrate)

**Journal Path**: Read `.claude/journal-path.txt` in the current working directory. If found, use that path as `JOURNAL_PATH`; otherwise use `./journal`.

1. **Yesterday's journal**: Compute yesterday's date (today minus 1 weekday — if today is Monday, use Friday). Read `{JOURNAL_PATH}/{yesterday}.md`. Extract:
   - Completed work: checked todos (`- [x]`), and things described as done, shipped, finished, discussed, reviewed, prepared, or tested
   - Skip purely personal or administrative entries (lunch, breaks, filing) unless directly team-relevant

2. **Today's plan**: Read `{JOURNAL_PATH}/{today}.md` if it exists — extract unchecked todos (`- [ ]`). If no today journal exists, read `{JOURNAL_PATH}/current_context.md` and infer today's intended work from active project status and open tasks.

3. **Linear board**: Linear is the only task source; do not read `task:*` entities from the MCP memory graph. Read-only: this skill never writes to Linear.

   Read every workspace listed in `~/.claude/work-setup.md` (see **Linear workspaces** at the end), using its MCP server and scope.

   Call `list_issues` on each workspace with `state: "started"` (In Progress) and `fields: ["title", "status", "priority", "project", "url"]`. For each In Progress card, call `get_issue` with `includeRelations: true`:
   - A card with an open `blockedBy` (blocker not Done or Canceled) goes to Blockers, with the blocker named
   - Other In Progress cards supplement Today if the journal doesn't already cover them
   - Skip a source silently if its server isn't connected

4. **Log file**: Read `{JOURNAL_PATH}/log.md` if present; use lines that describe blockers or external waits for the Blockers section.

If no artifacts exist at all, tell the user and stop.

## Step 2 — Synthesize

**Yesterday** — 2–5 bullets of what was actually done. Use action verbs: prepared, shipped, reviewed, met with, fixed, discussed, tested. Name the project or person when it adds clarity. Drop anything vague ("worked on X") — be specific about the outcome.

**Today** — 2–4 bullets of what is planned. Draw from today's unchecked journal todos and In Progress Linear cards. Focus on outcomes and deliverables, not busywork.

**Blockers** — 0–3 bullets of things stopped or waiting on something outside your control. If nothing is blocked, omit this section entirely — do not write "None".

Rules:
- Max 5 bullets per section
- Each bullet is one line; no sub-bullets
- No preamble or trailing commentary in the report itself
- Strip bullets that are purely internal or not meaningful to a team

## Step 3 — Output

Print the report in this exact format:

```
**Yesterday**
- [bullet]
- [bullet]

**Today**
- [bullet]
- [bullet]

**Blockers**
- [bullet]
```

Omit the Blockers section entirely if there are none.

After the report, add one blank line, then ask: *"Anything to add or adjust?"* Apply any changes and reprint the updated report.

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
