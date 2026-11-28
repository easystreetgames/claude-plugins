# EAS-366: Make the plugins usable by anyone

Linear: [EAS-366](https://linear.app/easystreetgames/issue/EAS-366/clean-up-plugins-make-them-less-customized-for-me)
Status: implemented on branch `esgames/eas-366-clean-up-plugins-make-them-less-customized` (not committed)

## TL;DR

Most of the personal content is **configuration, not plugin logic**. Four plugins hardcode your two Linear workspaces. If that moves into a per-user config file, those plugins become generic and can stay. Only **spirograph** is truly personal; it should move out. The rest is cleanup: examples, evals, and old design docs that contain your names, paths, and projects.

## Plugin by plugin

| Plugin | Verdict | What's personal |
| ------ | ------- | --------------- |
| research | Generic as is | None |
| ideate | Generic as is | One README example mentions "daily solitaire game" (harmless) |
| firefly | Generic as is | None |
| usability-report | Generic as is | None |
| journal | Generic, small edits | Examples: "waiting on Jeremy" and `C:\Users\Rob\...` in `path`. `path` tells users to point `MEMORY_FILE_PATH` at `priority_graph.json`, which is left over from the old prioritize design |
| one-on-one | Generic, small edits | Examples use `eric`, `jack`, `jeremy`, `tripeaks-timeline`. Depends on an MCP memory server, and the README should say so clearly |
| prioritize | **Needs config** | `now`: `linear-esg` + `linear`, team EasyStreetGames, Intusic read-only, `EAS-*` examples, "Ready" status. `queue`: the description and body name EasyStreetGames and `linear-esg` |
| standup | **Needs config** | Linear workspace table. `standup` and `sanitize` are both missing a README |
| context-snapshot | **Needs config** | Same Linear workspace table, and the README names `linear-esg` / `linear` |
| introspection | **Needs config** | Same Linear workspace table. `evals/evals.json` is built from your real context (Yahoo, TriPeaks, Eric, Kim, `EAS-301`) |
| spirograph | **Move out** | Generates scripts for your ESG framework. It fetches docs from your portfolio repo, so it's useless without ESG |

## Proposed changes

### 1. Move Linear setup into a per-user config file

The same table appears in prioritize, standup, context-snapshot and introspection:

| Workspace | MCP server | Scope | Access |
| --------- | ---------- | ----- | ------ |
| EasyStreetGames (EAS) | `linear-esg` | team EasyStreetGames | read, write with consent |
| Intusic (INT) | `linear` | assigned to me | read-only |

Replace it with a file each user owns, for example `~/.claude/work-setup.md`:

```markdown
## Linear workspaces
- EasyStreetGames | mcp: linear-esg | team: EasyStreetGames | access: write-with-consent | primary
- Intusic | mcp: linear | scope: assigned-to-me | access: read-only

```

The skills read this file. If it's missing, they ask once (which Linear MCP server, which team, read-only or not) and write it. This works like `/journal:path` does now. You could add one shared setup skill for it, or give each plugin a short "setup" step.

- `prioritize:queue` works on the workspace marked `primary` and keeps its rule of never touching other workspaces.
- Status names are **not** in the config: the skills already query by Linear state type (`started`, `unstarted`), so they work with any team's workflow.
- Your setup stays the same, written once in your own file. Nothing about you remains in the repo.

### 2. Move spirograph out

Recommended: move it to `esgReact2025/.claude/skills/` as project skills (`spirograph-design`, `spirograph-variation`). It only makes sense inside that codebase. The ESG script reference is local there, so it no longer has to fetch from your portfolio repo. This follows your rule that project-specific skills belong in that repo's `.claude/skills/`.

Alternative: a private second marketplace (for example a private repo `esgames-personal-plugins`). This only pays off if more personal plugins come along that aren't tied to one repo. Right now it would hold just spirograph.

Then remove spirograph from `marketplace.json` and the README.

### 3. Replace personal examples

- Swap the real names and projects in examples for neutral ones (`alex`, `sam`, `checkout-redesign`, `PROJ-123`).
  - Files: journal `journal`/`path`, one-on-one `add`/`debrief`, prioritize `now`.
- Rewrite `introspection/evals/evals.json` around a made-up persona. Keep the same test structure (specific observation, recurring person pattern, no-data fallback).

### 4. Repo hygiene

| Item | Suggestion |
| ---- | ---------- |
| `docs/superpowers/` (3 files) | Delete, or move to your private notes. They describe the old memory-graph prioritize, are out of date, and contain your paths and Solitaire/Intusic/Andrew/Kat |
| `PLUGIN_IDEAS.md` | Keep if you want public contributors to see the roadmap. Otherwise move to private notes |
| `prompts/refactor-prompt.md` | Unrelated to the marketplace. Move it out |
| `.claude/settings.local.json` | Untracked already. No action |
| `marketplace.json` owner | Uses your personal email in a public repo. Decide whether to keep it or switch to a generic contact |
| `README.md` | Remove spirograph. Add a "Setup" section for the config file. Add standup and firefly/ideate, which are missing from the table |

### 5. Versions

The pre-commit hook enforces version bumps. Plugins whose skill text changes get a bump (minor for config, patch for examples only). Prioritize, standup, context-snapshot and introspection get a minor bump. Journal and one-on-one get a patch bump.

## Decisions (2026-11-28)

1. **Where spirograph goes:** esgReact2025 project skills.
2. **Config format and location:** one shared `~/.claude/work-setup.md`, with a **Primary** column.
3. **`docs/superpowers/`:** deleted.
4. **Owner email** in `marketplace.json`: kept.

## Suggested order

1. Linear config file + update the 4 plugins (most of the work)
2. Move spirograph
3. Replace examples and evals
4. Hygiene + README
