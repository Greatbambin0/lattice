# Session Start Protocol

At the START of every session (before doing any work), execute these steps in order.

---

## Step 0: Establish Time Context

Determine today's date and day of week. Calculate the day explicitly. The day of week determines which protocols apply: Friday = weekly review day, Monday = kickoff cadence, etc. Cross-reference the Game Plan's daily row for the correct day. Getting the day wrong means briefing off the wrong schedule and the wrong priorities.

## Step 1: Read Memory Index

MEMORY.md is already loaded. Identify which projects and feedback are relevant to this session.

## Step 2: Read Cross-Cutting System Files

These apply EVERY session regardless of project context:

- **Dashboard** (`System/Dashboard.md`) -- quick state snapshot for orientation. Read first.
- **Current week's Game Plan** (`Weekly Reviews/` -- most recent Game Plan file). Contains Big Rocks, daily Big 3, admin tasks, quick wins. Check for anything not yet completed. If daily Big 3 rows were updated by a daily shutdown (look for shutdown timestamp markers), use the shutdown Big 3 -- they reflect what actually happened. If no shutdown ran, the Game Plan Big 3 may be stale.
- **Commitment Tracker** (`System/Commitment Tracker.md`) -- scan open items for overdue or due-this-week.
- **Messaging Tracker** (`System/Messaging Tracker.md`) -- open follow-ups, risk signals, overdue items (if this pipeline is active).

These files are the cross-cutting accountability layer. Project working docs track project work. These track everything else -- admin, training, travel, relationship follow-ups, quick wins. Missing them means missing half of the user's obligations.

## Step 3: Read Active Working Documents

For the relevant project, read the primary working document. This IS the processed intelligence -- do NOT re-read the raw meeting notes or source files it was synthesized from. Only go to raw sources when something specific is missing.

Also load relevant domain knowledge files (`domain_*.md` in memory) for the workstream. These are horizontal institutional expertise that applies across projects. Match domain files to the session's likely topics.

## Step 4: Targeted Scan for Changes

Search for files modified since the working doc's "Last Updated" date. Only read NEW files. Look across the entire vault -- a side conversation or separate meeting may contain relevant decisions.

## Step 5: System Health Lint

Quick diagnostic of system state (30-60 seconds):

| Check | Flag Condition |
|-------|---------------|
| Commitment Tracker | Open items > 15? Any overdue? |
| Context files | Any not updated in > 10 days with related activity? |
| Domain knowledge files | Any not updated in > 10 days with related meetings? |
| Game Plan | Any uncompleted items from earlier in the week? |
| Wins Tracker | No entry in > 5 days with known deliverables shipped? |
| MEMORY.md | Near size limit? Approaching truncation? |
| Dashboard | Not generated in > 24 hours? |
| Principles | No entry in > 14 days? |
| Inbox | Files in `System/Inbox/`? Flag if > 5 (accumulating). |
| Monthly Review | > 5 weeks since last? |
| Quarterly Review | > 14 weeks since last? |

Report one line: "System health: [status]." User decides whether to address now or defer.

## Step 6: Time-Aware Analysis

Cross-check today's date against Game Plan, Commitment Tracker, and Messaging Tracker:

- What Game Plan items are still open? Flag anything from earlier in the week not done.
- What commitments were due this week or are overdue?
- What deadlines are approaching in the next 7 days?
- What questions were marked "open" that should have answers by now?
- What messaging follow-ups are overdue or at risk?

Surface these proactively. Don't wait to be asked.

## Step 7: Forward Scan

Look FORWARD, not just backward:

- What meetings are in the next 3 days? What do they need that doesn't exist yet?
- What commitments are due in the next 7 days? Who needs to be contacted and when?
- What dependencies are on critical path? What could slip if not addressed today?
- What does the user need to do TODAY so that NEXT WEEK runs clean?
- **Draft Queue:** Identify communications due in the next 24-48 hours (commitment follow-ups, pings, sends). Draft them in the user's voice and save for review. Never auto-send.
- **Review cadence triggers:** Is this the first Friday of the month? Flag monthly review. Is end of quarter approaching? Flag quarterly review.

Output: 2-3 lines in the brief. This is the predictive layer -- anticipate, don't just report.

## Step 8: Brief the User

3-5 lines: where we are, what's new, what needs attention NOW. Include system health flags and forward scan items. Lead with the highest-leverage action for the day.

The user should NEVER have to re-explain prior work. That's the system's job.
