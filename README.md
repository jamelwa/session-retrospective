# session-retrospective

An agent skill for reviewing the **current conversation** to extract verified obstacles (failed attempts, root causes, workarounds) and agreed facts/invariants, then proposing and—after approval—creating or updating a `SKILL.md` so future sessions avoid the same friction.

## Highlights

- **Evidence-backed only**: Separates verified resolutions and explicitly agreed constraints from guesses, one-off glitches, and still-blocked work.
- **Propose first, write after approval**: Shows captured lessons, target path, and exact diff/outline with selectable options before touching any file.
- **Surgical updates over duplication**: Checks existing skills and symlink ownership first; prefers targeted updates to user-owned skills and never silently edits builtin or package-managed skills.
- **Routing guardrails**: Keeps reusable procedures and troubleshooting recipes in `SKILL.md`, while flagging rules/preferences/facts that belong in `AGENTS.md`, `MEMORY.md`, `gbrain`, or `hindsight`.
- **DSH / FOUNTAIN compatible**: Body stays under DSH's 8,192-character result-pruner limit and documents `.dsh/skills`, `~/.dsh/skills`, and bundled `skills/<name>/SKILL.md` roots.

## Install

Using the [skills.sh](https://skills.sh/) CLI:

```sh
npx skills add jamelwa/session-retrospective
```

Or place/symlink the folder into your agent's skills directory:

- **Shared / Codex / Vanilla DSH:** `~/.agents/skills/session-retrospective/` (and optionally `~/.dsh/skills/session-retrospective/`)
- **Antigravity / Gemini:** `~/.gemini/config/skills/session-retrospective/` (or `<repo>/.agents/skills/session-retrospective/`)
- **Claude Code:** `~/.claude/skills/session-retrospective/`
- **Pi:** `~/.pi/agent/skills/session-retrospective/` (then run `/reload`)
- **FOUNTAIN (managed DSH):** `<workspace>/.dsh/skills/session-retrospective/` for one workspace, or `skills/session-retrospective/SKILL.md` in the FOUNTAIN repo for all workspaces (requires runtime restart).

## Files

- `SKILL.md`: core retrospective workflow, routing table, target-root selection, secret-scrub rules, and verification checklist.
