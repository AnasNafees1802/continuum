# 🧭 Decision Log

> Record technical/architectural decisions so a future agent (or human) never has to
> reverse-engineer *why* something is the way it is. Newest entries go on top. Never alter an old
> decision to change history; supersede it. `continuum compact` moves complete old entries into
> `.aicontext/archive/` when the active file grows large.

<!--
Template for each entry:

## YYYY-MM-DD — <short title>
- **Decision:** what was decided.
- **Why:** the reasoning / the problem it solves.
- **Alternatives considered:** what was rejected and why.
- **By:** which agent / who.
- **Supersedes:** (optional) link/title of an earlier decision this replaces.
-->

## {{DATE}} — Adopt Continuum for cross-agent continuity
- **Decision:** Keep a portable project memory in `.aicontext/` that every AI agent reads and writes.
- **Why:** Switching between agents (Codex → Claude → Antigravity …) or hitting usage limits loses all context. A repo-local ledger makes context survive the switch.
- **Alternatives considered:** Relying on each agent's native history (siloed, not portable); a cloud service (added dependency, privacy).
- **By:** installer
