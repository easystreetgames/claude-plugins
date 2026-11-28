# standup

Generates a short, team-facing morning standup (Yesterday / Today / Blockers) from your journal and Linear board.

## Install

```text
/plugin install standup@esgames-plugins
```

## Commands

| Command | What it does |
| ------- | ------------ |
| `/standup:standup` | Builds the report from yesterday's journal, today's todos, In Progress Linear cards and `log.md` blockers |
| `/standup:sanitize` | Cleans a report for posting to a team channel: strips sensitive details, clarifies jargon, removes times |

## Dependencies

- **Journal files** from the [journal](../journal/) plugin: `YYYY-MM-DD.md`, `current_context.md` and `log.md` in your journal folder (`.claude/journal-path.txt`, or `./journal`).
- **Linear MCP servers** (optional): the skill reads your workspaces from `~/.claude/work-setup.md`. The first time you run it without that file, it asks which workspaces to use and writes the file for you. See the [marketplace README](../../README.md#linear-setup) for the format. Read-only: standup never writes to Linear.
