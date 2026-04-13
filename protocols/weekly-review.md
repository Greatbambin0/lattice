# Weekly Review Protocol (13 Steps)

The weekly cadence is the heartbeat of the entire system. It's not just a review -- it's when ALL intelligence gets processed, connected, and redistributed. This runs every Friday regardless of what project work happened that week.

---

## Friday Session Flow

### Step 0: External Source Ingestion

If the user has intelligence from outside the vault (messaging decisions, ad-hoc conversations, status changes, realizations), ingest it first. This ensures the review sees the full picture, not just what's in meeting notes.

### Step 1: Weekly Review

Search the ENTIRE vault for this week's notes and inputs -- all note folders, not just one location. Combine with any external source input. Synthesize into:

- Executive summary (3-5 lines)
- Key themes and decisions
- User's action items
- Others' commitments to track
- Risks and blockers
- Meetings-by-day table
- Patterns detected

Saved as permanent archive: `Weekly Reviews/YYYY-MM-DD Weekly Review (date range).md`

### Step 2: Weekly Briefing Pack

Extract from the review:

- Wins this week
- Work stream status (one line per active project)
- Suggested Big Rocks for next week
- Time allocation check
- Patterns to watch
- **Horizon Watch** (2-4 week forward scan: decisions coming due, dependencies going critical, commitments at risk, relationship flags)
- **Positioning Scorecard** (data-backed activity mix analysis: strategic vs reactive, by category, with trend direction and one recommendation)

Saved at `Weekly Reviews/YYYY-MM-DD Weekly Briefing Pack.md` (overwritten each week -- the weekly review IS the permanent archive)

### Step 3: Context Files + Domain Knowledge Refreshed

Update ALL context files with new intel from the week. Non-negotiable. Every person, process, risk, decision, or change surfaced this week gets integrated.

Also:
- Review all domain knowledge files: Did this week's meetings teach anything institutional not routed during auto-ingest? Are any getting too large (need splitting)?
- Run domain discovery: Did a new functional area emerge that needs its own domain? Propose to the user.
- **Principles check:** What universal principle did the week reveal? Route to `System/Principles.md`.
- **Inbox sweep:** Process all items in `System/Inbox/` -- route each to domain files, principles, context files, or working docs using compile-on-ingest logic. Clear processed items. Report: "Inbox processed: N items routed to [destinations]."

### Step 4: Working Documents Updated

For every active project with a working document: update milestone status, open question statuses, work queue reprioritization, new decisions logged.

### Step 5: Commitment Tracker Updated

New commitments from this week, closed items, overdue flags. Cross-check: did commitments due this week actually land?

**Lifecycle analysis:** Flag 7+ day overdue items for escalation, 14+ for pattern flag. Update velocity patterns -- who delivers on time, who consistently slips, what areas have structural delays. Feed reliability patterns into Stakeholder Intelligence.

If open items are growing unchecked, flag for pruning.

### Step 6: Messaging Tracker Reviewed (If Active)

Review the messaging tracker. Prune stale items (5+ days no activity = flag, 10+ = archive). Merge any formalized commitments into Commitment Tracker. Cross-reference strategic signals with context files.

### Step 7: Stakeholder Intelligence Updated

Full temperature check across all tracked stakeholders:

- Update last touch dates, patterns, relationship flags
- Flag anyone cooling who owns a dependency
- Flag partnership windows opening or closing
- Add new people who appeared in 2+ interactions this week
- **People pattern synthesis:** For every stakeholder touched this week: what did we learn about how they actually operate? Update behavioral patterns -- what triggers resistance, what framing works, delivery reliability, how they perform under pressure.

### Step 8: Decision Journal Updated

Significant decisions with context, who decided, user's role, implications. Not every small call -- decisions that change direction, set precedent, or should be referenced later.

### Step 9: Deliverable Drafts

Emails, proposals, meeting prep for next week based on what surfaced in the review.

### Step 10: Positioning Scorecard

Classify the week's activities against strategic vs reactive dimensions. Generate a data-backed positioning check: what shifted, trend direction, one recommendation.

### Step 11: Wins Tracker Updated

Sweep the week for high-impact wins:

- Closed commitments that pass the strategic filter
- Frameworks or tools shipped
- Decisions the user shaped
- Handoffs completed
- Relationships established or advanced

Append to `System/Wins Tracker.md` (permanent record) AND include in Briefing Pack (weekly view).

Ask the user: "Anything I missed?"

Also: did the user do something this week that the system should have proposed first? If yes, update the strategic understanding.

On the first Friday of each month, generate a monthly rollup in the Wins Tracker.

### Step 12: Role Scores + Metrics

User scores their life dimensions (defined during identity intake). Log scores, track trends, flag dips of 2+ points over 3 weeks. Calculate Big Rock completion rate. Estimate deep work hours. Feed into Briefing Pack.

### Step 13: Doctrine Audit

Run the user's operating principles (from Strategy Context / operating doctrine) as filters across the week:

- Where did the user get in the weeds?
- What low-value work should be eliminated next week?
- What recurring meetings hit minimum viable involvement threshold?
- What decisions sat too long?
- Calculate strategic vs reactive ratio
- One recommendation for next week's operating improvement

---

## Monthly Extension (Conditional)

If this is the first Friday of the month, the monthly review extends the session after Step 13 completes. Load and execute `protocols/review-cadences.md` monthly review protocol. The 13-step weekly review must be a complete artifact before the monthly layer runs.

---

## Also During Friday Flow

- Review memory index for stale or superseded entries. Archive completed projects. Update descriptions. This is the memory equivalent of commitment tracker pruning.
- Run domain knowledge maintenance (freshness, consolidation needs, gap detection, new domain proposals).

## Game Plan Generation (Sunday/Monday or Post-Friday)

After weekly review + role scoring, generate the Weekly Game Plan:

- Big Rocks for the week (3-5 major outcomes, not tasks)
- Daily Big 3 suggestions
- Protected time blocks
- Calendar mapping
- Overdue items to clear
- Horizon Watch items
- Weekly theme (one sentence: what makes this week a success)

Output: `Weekly Reviews/YYYY-MM-DD Weekly Game Plan (date range).md`
