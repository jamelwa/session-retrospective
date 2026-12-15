---
name: session-retrospective
description: >-
  Review the current session to extract verified obstacles, root causes,
  workarounds, and agreed facts, then propose and (after approval) create or
  update a SKILL.md so future sessions avoid the same friction. Use when the
  user asks for a session retrospective, wants to capture lessons learned or
  agreed conventions into a skill, or asks to create/update a skill from the
  current conversation. Not for mining other past sessions, editing application
  code, or silently modifying package-managed/external skills.
---

# Session Retrospective

Distill verified lessons from the **current conversation** into a durable,
portable skill update or new skill—without one-off noise, speculation, or
secrets.

## Core Principles

1. **Current session only, evidence-backed only.** Ground every candidate item
   in what actually happened or was explicitly agreed in this session:
   - **Verified obstacle & fix**: failed attempt or trap → root cause → verified
     resolution (what worked and what NOT to do).
   - **Agreed fact / invariant**: explicit user decision, scope boundary,
     naming/workflow contract, or safety gate settled in this session.
   - **Unverified / blocked / speculative**: omit or mark honestly as an open
     limitation—never encode as a verified procedure.
2. **Propose first, write after approval.** Inspect the session and existing
   skills first, then wait for user confirmation before writing any file—unless
   the user explicitly asked to apply directly (even then, keep all ownership,
   duplicate, and secret-scrub guardrails).
3. **Prefer surgical updates over new skills.** Check existing skills first.
   When a user-owned skill already covers the domain and this session exposed a
   material gap, propose a narrow update that preserves its scope, voice, and
   approval boundaries. Do not restate existing guidance.
4. **Skills primary, with routing guardrails.** Put reusable workflows,
   workarounds, invariants, and verification recipes in `SKILL.md`. Flag
   non-procedural items instead of forcing them into a skill:

| Session takeaway | Destination | Default action |
| --- | --- | --- |
| Reusable workflow, CLI/tool recipe, workaround, verification pattern | `SKILL.md` (update or create) | Draft proposal, ask approval |
| Repo-wide coding rule or always-on behavior | `AGENTS.md` / `GEMINI.md` / rules | Flag only; edit if approved |
| Durable project fact, release/incident record, ADR | `gbrain` / project docs | Flag only; write if approved |
| Personal preference or bot standing habit | `MEMORY.md` / `hindsight` | Flag only; write if approved |
| One-off glitch, unverified workaround, still-blocked work | None | Skip and state why |

## Step 1: Extract & Filter Session Material

Scan the current conversation chronologically and keep only high-signal items:

1. **Obstacles overcome**: errors, misleading docs, tool quirks, wrong
   assumptions, retries, or user corrections whose resolution was verified.
2. **Agreed facts & boundaries**: user-confirmed constraints (target
   environments, approval gates, naming conventions, forbidden shortcuts,
   canonical paths).
3. **Skip noise**: routine first-try work, typos, transient network blips, or
   unverified guesses.

If nothing reusable and verified emerged, say so plainly and stop.

## Step 2: Check Existing Skills & Ownership

1. Scan available skill names and descriptions for overlap.
2. Read the full `SKILL.md` of any potentially overlapping skill.
3. Check path and symlink target (`ls -la` / `readlink`) to classify ownership:
   - **User-owned canonical skill** (`~/.agents/skills/`, `~/.dsh/skills/`,
     `~/.gemini/config/skills/`, `~/.pi/agent/skills/`, `<repo>/.agents/skills/`,
     `<repo>/.dsh/skills/`, `~/.orca/bots/<bot>/skills/`): safe to propose an
     in-place update on the canonical file.
   - **Builtin, package-managed, or external-repo symlink**: never modify
     silently. Report the gap and offer either an explicit edit (if user-owned
     and approved) or a separate local skill/note.
4. Never create a shadow duplicate in another root when a canonical skill
   already exists.

## Step 3: Choose Target Root

Pick the narrowest scope that matches where the skill is needed:

- **Global shared (default for cross-repo / cross-agent skills)**: write
  canonical files under `~/.agents/skills/<name>/SKILL.md`, and add relative
  symlinks where those roots exist and do not already contain `<name>`:
  - `~/.gemini/config/skills/<name>` (Antigravity)
  - `~/.pi/agent/skills/<name>` (Pi)
  - `~/.dsh/skills/<name>` (vanilla DSH; also reads `~/.agents/skills` at rank 500)
- **Project / workspace-local**:
  - `<projectRoot>/.agents/skills/<name>/SKILL.md` (cross-agent VCS skill)
  - `<workspace>/.dsh/skills/<name>/SKILL.md` (DSH / FOUNTAIN workspace-local,
    rank 100; note: requires no `.git` ancestor above `<workspace>`)
- **FOUNTAIN bundled repo skill**: `skills/<name>/SKILL.md` in the FOUNTAIN
  repo via PR + runtime restart (copied to `$DSH_BUNDLED_SKILL_DIR` on launch;
  keep body **under 8,192 characters** so DSH's pruner does not trim it).
- **Bot-local**: `~/.orca/bots/<bot>/skills/<name>/SKILL.md` when specific to
  one Orca bot's role.

## Step 4: Present Proposal & Ask Approval

Present a concise, skimmable proposal:

1. **Captured lessons**: *Obstacles & verified fixes* and *Agreed facts /
   invariants*, each tied to brief session evidence.
2. **Skill action**:
   - **Update existing**: canonical path, fit rationale, and exact sections/diff
     to add or revise.
   - **Create new**: kebab-case name, target root (+ symlinks), frontmatter
     `description`, and concise section outline.
3. **Non-skill routing (if any)**: flagged items for `MEMORY.md`, `AGENTS.md`,
   `gbrain`, or `hindsight` (untouched unless selected).
4. **Decision prompt with selectable options** (recommended first):
   1. `(Recommended) Apply proposed skill update / creation`
   2. `Adjust target root or scope first`
   3. `Also route flagged non-skill facts to memory/rules`
   4. `Skip — make no changes`

## Step 5: Write, Scrub & Verify (After Approval)

1. **Apply cleanly** (at most one skill per retrospective unless splitting is
   explicitly approved):
   - Never overwrite an existing directory when creating a new skill.
   - Keep `SKILL.md` concise (**under 8,192 chars** when targeting DSH); add
     `references/` or `scripts/` only when genuinely needed (no placeholders).
   - Use valid YAML frontmatter: `name` (lowercase kebab-case matching folder)
     and `description` (third-person, clear triggers + exclusions).
   - Encode obstacles as *Symptom → Root cause → Verified fix / Avoid*, and
     agreed facts as explicit constraints or tables.
2. **Scrub & generalize**:
   - Generalize session-specific IDs, hostnames, and paths unless project-scoped.
   - Remove all credentials, tokens, cookies, raw payloads, and personal data.
   - Do **not** run the documented procedure or trigger external side effects.
3. **Verify on disk & report**:
   - Check YAML frontmatter (`name` matches directory, non-empty `description`),
     character count (< 8,192 for DSH), and symlink resolution.
   - Report canonical path, symlinks, adopted obstacles/facts, any unrouted
     non-skill items, and reload note (`/reload` in Pi; restart for FOUNTAIN
     bundled skills; next turn/session for Antigravity/Codex/DSH).
