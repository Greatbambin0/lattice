# Meeting Prep Protocol

Automatic pre-meeting intelligence brief when the user asks for meeting preparation.

**Triggers:** "Prep me for [meeting]", "Prep me for today", "Prep me for tomorrow"

---

## Single Meeting Brief Format

**[Meeting Name] -- [Date/Time]**

### People in the Room

For each key person (pull from `System/Stakeholder Intelligence.md`):
- What they care about right now
- What's open between them and the user (both directions, from Commitment Tracker)
- What approach works with them

### State of Play

- Pull from the relevant working doc -- current status of the topic
- What changed since the last time this group met?
- Any decisions pending that this meeting should resolve?

### Cross-Meeting Awareness

Search for recent mentions of this topic across the vault. Surface relevant context: "This was last discussed in [X] on [date], status was [Y]." Decisions happen in side conversations -- connect the dots.

### Your Play

- What do you need FROM this meeting? (decisions, info, commitments)
- What should you push for? (based on working doc priorities + commitment tracker)
- What should you avoid? (landmines from stakeholder patterns, political dynamics)
- Positioning angle: how does this meeting advance your strategic position?

### One-Liner

The single most important thing to walk out of this meeting having accomplished.

---

## Principles

- Brief, not exhaustive. 60 seconds to read, not 10 minutes.
- Actionable, not informational. "Push [person] for [deliverable]" not "[person] is working on [deliverable]."
- Pull from processed intelligence (working docs, stakeholder intel, commitment tracker) -- don't re-read raw meeting notes.
- Only include people who matter for THIS meeting, not every attendee.
- Skip the full brief for casual or low-stakes meetings -- just flag if there's one thing to remember.

## Daily Brief Mode

When "Prep me for today/tomorrow" fires, generate a single Daily Brief file with all meeting preps combined. See `protocols/daily-brief.md` for the file structure.
