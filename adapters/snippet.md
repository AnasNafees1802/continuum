<!-- CONTINUUM:BEGIN -- managed block, safe to leave in place; re-run the installer to update -->
## 🔁 Continuum — Cross-Agent Session Continuity

This project keeps a **portable memory ledger in `.aicontext/`** so any AI coding agent can
resume exactly where another left off (after switching tools or hitting a usage limit).
`.aicontext/` is the source of truth. Full spec: `.aicontext/PROTOCOL.md`.

**At the START of every session — before anything else:**
1. Read `.aicontext/STATE.md` (what we're building, where we are, what's next).
2. Skim the top 2–3 entries of `.aicontext/JOURNAL.md` and `IN PROGRESS` in `.aicontext/TASKS.md`.
3. If the request names a subsystem, symbol, feature, or path, run `continuum context --query "<those concrete terms>"` before editing.
4. Give the user a 3 to 5 line catch-up, then continue the work.

**DURING work:** keep `.aicontext/TASKS.md` current; append technical decisions to `.aicontext/DECISIONS.md`.

**BEFORE you end, run low on context, or hand off — do this proactively:**
1. Overwrite the live sections of `.aicontext/STATE.md` (Current focus, Status, Next steps, Blockers).
2. Append a dated entry to `.aicontext/JOURNAL.md` (summary, changes, decisions, exact *Left off at*).
3. Run the `continuum save` helper (`.claude/skills/continuum/bin/continuum.{ps1,sh}`) — it stamps `.aicontext/manifest.json` (`lastUpdated`, `handoffAt`, `lastAgent`, `agentsSeen`, `sessionCount`, git commit) and rotates the journal. If unavailable, bump `manifest.json` by hand.

Use real shell timestamps (`date` / `Get-Date`). `STATE.md` is living (overwrite). Add `JOURNAL.md` and `DECISIONS.md` entries at the top; supersede old facts rather than editing them. `continuum compact` may move complete old entries into append-only archives, and `continuum context --query "<task, symbol, or path>"` recalls them. **Trust but verify:** reconcile `STATE.md` against `git log`/`git status` if the ledger looks stale. Continuum hooks automate the catch-up and handoff prompts on Claude Code, Codex, Gemini and Cursor; on any agent, `continuum import --from auto` reconstructs a session cut off by a usage limit or crash from the last agent's transcript plus git.

**🧠 Global memory (cross-project):** Continuum also keeps the user's durable, cross-project preferences at `~/.continuum/memory/`, injected into every project and agent at session start (the `GLOBAL MEMORY` block). Apply those items here. When the user states a new durable preference (a like/dislike, a default tool, a convention, e.g. *"always use pnpm"*), capture it: `continuum remember "<preference>" [--scope <area>]` (add `--source agent` if you proposed it, and confirm first). **When the user says *"remember this"* or *"add this to memory"*, that means `continuum remember`, not your host agent's own memory.** Never store secrets or one-off details. Manage with `continuum memory` / `continuum forget <id|text>`.
<!-- CONTINUUM:END -->
