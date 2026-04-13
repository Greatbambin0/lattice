# System Architecture Governance

Meta-protocol for system evolution. Run this checklist when adding ANY new feature, file, protocol, domain, or ritual to the system.

---

## 7 Core Principles

1. **3+ touchpoints or it dies.** A new artifact that's only created but never loaded, checked, or maintained will go stale and get ignored. Wire it into at least 3 structural locations.
2. **Single source of truth.** No "or" in output locations. One place, one format.
3. **Concrete triggers over behavioral instructions.** "When X happens, do Y" catches what "try to do Y" misses.
4. **Freshness tracking for anything that can go stale.** If it can go stale, system health lint must track it.
5. **Deconfliction when rituals overlap.** Define which protocol owns what output when two rituals run close together.
6. **Counts and references match reality.** When the system changes, update ALL references (not just the new file).
7. **Self-aware evolution.** Flag when consolidation or simplification is needed. Elegance beats completeness.

**Simplification rule:** If the system feels like bureaucracy instead of a machine, pause and consolidate. Fewer, richer, well-wired components beat many thin ones. Merge before creating.

---

## Integration Checklist (MANDATORY)

Run this for every new file, protocol, ritual, domain, or system artifact:

| # | Integration Point | Check | How to Wire |
|---|------------------|-------|-------------|
| 1 | Session Start | Should this be loaded or checked at startup? | Add to relevant step in `protocols/session-start.md` |
| 2 | System Health Lint | Can this go stale? Does freshness matter? | Add check to step 5 in `protocols/session-start.md` |
| 3 | Compile-on-Ingest | Does this receive data from meetings/processing? | Add row to `protocols/compile-on-ingest.md` |
| 4 | Task Pre-Flight | Should specific task types read this first? | Add to Task Pre-Flight table in CLAUDE.md |
| 5 | Friday Weekly Review | Does this need periodic maintenance or review? | Add to relevant step in `protocols/weekly-review.md` |
| 6 | Mid-Week Maintenance | Does this need a lightweight mid-week check? | Add to `protocols/mid-week-maintenance.md` |
| 7 | Daily Shutdown | Does this feed into or receive from EOD? | Wire into `protocols/daily-shutdown.md` |
| 8 | Session Crystallization | Should this be updated when sessions close? | Add to `protocols/session-crystallization.md` |
| 9 | Command Vocabulary | Does this have a trigger phrase? | Add to `commands/COMMANDS.md` |
| 10 | MEMORY.md Index | Is this a memory file that needs to be findable? | Add entry to MEMORY.md |
| 11 | Ownership List | Is this something the system is responsible for maintaining? | Add to ownership list in CLAUDE.md |
| 12 | Dashboard | Should this be visible in the cockpit view? | Add to `System/Dashboard.md` |
| 13 | CLAUDE.md Size Check | Does this push CLAUDE.md over capacity? | If yes, extract to protocol file. CLAUDE.md is a routing table, not an operational manual. |

**After wiring:** Read back the integration points touched and confirm they are internally consistent. No contradictions, no ambiguity, no stale counts.
