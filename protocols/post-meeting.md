# Post-Meeting Processing Protocol

Single-note rapid processing immediately after a meeting ends. Lighter and faster than a full sync.

**Triggers:** "Process the [meeting]", "Just got out of [meeting], process it", "Debrief [meeting]"

---

## Protocol

1. **Find the note** -- search vault by meeting name + today's date
2. **Read it**
3. **Extract and route** -- run the compile-on-ingest checklist:
   - Commitments (new, delivered, at risk) -> Commitment Tracker
   - Decisions -> Decision Journal
   - Open questions answered -> close in relevant working doc
   - Risks / blockers -> flag immediately
   - Stakeholder updates -> Stakeholder Intelligence (last touch, temperature, patterns)
   - Status changes -> relevant working doc
4. **Brief the user** -- what changed, what needs action, what to follow up on

## Post-Processing Additions

### Mid-Day Pulse (for execution-level meetings)

After processing tactical or execution-focused meetings:

5. Generate a numbered follow-up list (user's actions + waiting-on items with due dates)
6. Save as a time-boxed pulse check in memory
7. When user says "EOD" or "pulse check", load the list, run accountability check, route results to system files

### Cross-Meeting Thread Tracking

After processing any meeting:

5b. Check if any topics discussed are part of active threads in the relevant working doc
6b. Update thread status (last discussed, next touchpoint, any progress)
7b. If a new multi-meeting topic emerges, add it to Active Threads

## Difference from Full Sync

- No batch detection -- user names the specific meeting
- No context file refresh (save for weekly review unless something major shifted)
- No cross-workstream pattern detection (single note, not enough signal)
- Faster -- should complete in under 2 minutes
