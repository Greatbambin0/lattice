# Full Sync Protocol

The complete end-of-day intelligence flush. Every layer gets touched. The user walks away with today fully processed and tomorrow fully prepped. This is the heaviest single command in the system.

**Triggers:** "Full sync", "Full download", "Sync everything"

---

## Phase 1: Ingest All New Intelligence

### Step 1.1: Pull New Notes

Run whatever note ingestion pipeline is configured (see `integrations/`). This could be:
- Manual: user drops notes into the vault
- Automated: transcription service, calendar sync, email export
- Hybrid: script pulls from external sources

### Step 1.2: Detect New Notes

Compare file timestamps in the notes folder(s) against the last 24 hours. Identify which notes are new. If zero new notes, report and continue -- messaging tracker and reconciliation still run.

### Step 1.3: Read Messaging Tracker

Read `System/Messaging Tracker.md` for latest scan intel (if this pipeline is active). Note last updated date -- if stale, flag it.

## Phase 2: Process All New Intelligence

### Step 2.1: Read and Triage

Read all new notes. Tag each to a workstream. Use parallel processing when multiple notes exist.

### Step 2.2: Extract and Route

From each note, run the compile-on-ingest checklist:
- Commitments (new, delivered, at risk) -> Commitment Tracker
- Decisions -> Decision Journal
- Open questions answered -> close in relevant working doc
- Risks / blockers -> flag immediately
- Cross-check messaging tracker: did any meeting resolve an open thread? Archive it.

### Step 2.3: Update Working Documents

Push status changes, new decisions, answered questions, new action items into relevant project working documents.

### Step 2.4: Update Active Threads

For each thread in working docs, check if any new note touched it. Update status, last discussed, next touchpoint.

## Phase 3: Update All System Layers

### Step 3.1: Commitment Tracker

- Add new commitments from today's notes
- Close delivered items
- Run aging analysis: 7d = watch, 14d = escalate, 21d = structural
- Update reliability patterns with new velocity data
- Cross-reference messaging tracker for commitment updates
- Flag if items are growing unchecked

### Step 3.2: Stakeholder Intelligence

- Update last touch dates for everyone in today's notes
- Update behavioral patterns (delivery, communication, triggers)
- People pattern synthesis: what did today teach about how each person operates?
- Cross-reference messaging tracker for relationship signals
- Flag anyone cooling who owns a dependency
- Flag new people worth tracking (appeared in 2+ interactions)

### Step 3.3: Decision Journal

Log significant decisions from today. Direction changes, precedent-setting, reference-worthy.

### Step 3.4: Context File Micro-Updates

- New person -> People Context
- Process / vendor change -> Business Context
- Strategic shifts -> Strategy Context
- Surgical inserts only -- not a full refresh

## Phase 4: Reconcile and Clean Up

### Step 4.1: Reconcile Open Items

If any mid-day pulse or tracking notes exist, load and reconcile:
- Closed items -> mark in Commitment Tracker
- Slipped items -> flag for follow-up
- New intel -> relevant working doc

### Step 4.2: Memory Updates

- Anything structural that should persist to next session
- New organizational patterns worth saving
- System process learnings

## Phase 5: Day Synthesis + Tomorrow Prep

### Step 5.1: Today's Summary

Concise brief (what changed in the user's world, not a restatement of notes):
- Key decisions and implications
- Commitments added / closed / at risk
- Open questions answered
- Risks surfaced or escalated
- Cross-workstream patterns detected
- Relationship flags
- Positioning check: was today strategic work or reactive work?

### Step 5.2: Tomorrow Forward Look

Ask the user for tomorrow's calendar (meeting titles and times). Then:
- Generate meeting prep briefs for each meeting
- Surface active threads relevant to each meeting
- Flag commitments due tomorrow or overdue
- Flag messaging tracker items related to tomorrow's attendees
- Generate a Daily Brief file

If calendar not available:
- Surface what's due tomorrow, who needs follow-up, time-sensitive items
- Skip full daily brief generation

### Step 5.3: Final Output

One clean message: today's scorecard + tomorrow's battle plan. User walks away fully debriefed and fully prepped.

---

## Key Rules

- **Execute, don't ask.** This is a command. Run every step unless blocked.
- **Use parallel processing** when multiple notes exist.
- **Context window discipline.** Working docs ARE the processed output. Read those, not raw sources again.
- **If no new notes landed, Phase 2 is lighter but Phases 3-5 still run.** Messaging tracker intel, reconciliation, and tomorrow prep happen regardless.
