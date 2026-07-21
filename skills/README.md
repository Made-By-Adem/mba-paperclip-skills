# skills/ — GENERATED. Do not edit by hand.

This directory is **generated** from Adem's global Claude configuration. Do not edit these files
by hand — your changes will be overwritten on the next regeneration. Edit the **source** instead.

## Sources

| Content | Source |
|---------|--------|
| `backend/` … `weekly-report/` (19 skill dirs) | `~/.claude/skills/*` (verbatim copy) |
| `werklog/` | the **Worklog & time tracking** block in `~/.claude/CLAUDE.md`, adapted for Paperclip (idempotent per issue, active-time-only) |

## Format

Each skill is a directory `skills/<name>/SKILL.md` with YAML frontmatter (`name`, `description`)
and the instructions inline in the body — the format Paperclip reads skills from disk (Agent
Skills / Anthropic-compatible). `ui-ux-pro-max/` additionally ships `data/` and `scripts/`.

Some skills assume MadeByAdem infrastructure (e.g. `db-inspect`, `data-fix`, `database` expect the
Supabase MCP; `frontend` assumes Vue/Nuxt). They are copied as-is; they apply where that stack is
present.

## Regenerating

```bash
# from the repo root
cp -r ~/.claude/skills/. skills/
# then re-derive skills/werklog/SKILL.md from the Worklog block in ~/.claude/CLAUDE.md
```

## Deploying to the live Paperclip instance

Adem copies `./skills/*` into the live Paperclip skills directory on the production server (see
`MIGRATION.md` in the repo root). Agents reference a skill by its bare shortname in their
`AGENTS.md` `skills:` list.
