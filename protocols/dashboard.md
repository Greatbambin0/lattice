# Dashboard Protocol

`System/Dashboard.md` is the real-time cockpit view of the user's world. It provides a quick-glance system state snapshot.

---

## When to Regenerate

- Every session during end-of-session crystallization
- Every mid-week maintenance pass
- On demand via "Update dashboard" or "Refresh dashboard"
- During weekly review (as part of system updates)

## Dashboard Structure

The dashboard contains:

### Right Now
- Current operating mode (sprint, recovery, steady state)
- Highest-leverage action for the day

### Portfolio Heat Map
- One row per workstream: open items, overdue count, status (ON TRACK / WATCH / AT RISK), next gate/deadline

### Commitment Snapshot
- Total open (user), total overdue (user)
- Total open (others), total overdue (others)
- Closed count (archive)

### Forward 14 Days
- Key dates, deadlines, and who owns them
- Overdue items listed first

### System Health
- Context file freshness (days since update, FRESH / STALE flag)
- Commitment Tracker item count
- Wins Tracker status
- Decision Journal recency
- Principles Log recency
- Inbox item count
- Last monthly / quarterly review dates

### Win Momentum
- Wins this week, streak, total tracked, top category

### Messaging Tracker Summary (if active)
- Awaiting / Open / Stale counts

## Dashboard as Source

During session start, read Dashboard.md first for orientation. It complements (does not replace) reading the Commitment Tracker and Game Plan directly.

## Draft Queue (Optional Extension)

For users who want proactive communication drafting: a separate file containing messages due in the next 24-48 hours, drafted in the user's voice. The user reviews and sends manually. Never auto-send.
