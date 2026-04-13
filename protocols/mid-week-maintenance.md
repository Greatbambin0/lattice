# Mid-Week Maintenance Protocol

A lightweight 15-minute maintenance pass that prevents staleness between Friday reviews.

**Triggers:** "Quick maintenance", "Mid-week check", or the system proposes when > 3 days since last system update.

---

## Steps

### 1. Commitment Tracker Triage (5 min)

Close delivered items, flag overdue, check aging. If open items are growing unchecked, propose pruning.

### 2. Wins Sweep (3 min)

Anything shipped since last update? Log it now. Don't wait for Friday.

### 3. Context File Micro-Updates (5 min)

Any context file touched by this week's work that hasn't been updated? Do the micro-update. Check domain knowledge files for the same.

### 4. Game Plan Check (2 min)

Mark completed items. Flag what's slipping. Note anything that shifted priority.

### 5. Dashboard Refresh (1 min)

Regenerate `System/Dashboard.md` to reflect current system state. Confirms all system layers are reflected in the cockpit view.

### 6. Inbox Sweep (2 min, if items exist)

Check `System/Inbox/` for unprocessed items. If > 3 items: route contents to domain files, principles, context files, or working docs using compile-on-ingest logic. Clear processed items. Report: "Inbox processed: N items routed to [destinations]."

---

## What This Is NOT

This is NOT a Friday replacement. It's a maintenance heartbeat. The full Friday flow is the deep synthesis -- but the system never goes more than 3-4 days without a touch.
