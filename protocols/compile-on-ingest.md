# Compile-on-Ingest Protocol

Every time the system processes new information -- meeting note, message thread, email dump, conversation transcript, any new source -- this checklist runs. No exceptions. This is how the system stays current without depending on the weekly cycle.

---

## The Checklist

After processing ANY new information, touch every relevant file:

| # | File | Check | Action If Yes |
|---|------|-------|---------------|
| 1 | Working doc | Does a working doc exist for this workstream? | Update status, open questions, work queue |
| 2 | Commitment Tracker | Did the user commit to anything? Did others commit to the user? | Add items with source, date, due date |
| 3 | Stakeholder Intelligence | Did we learn how someone operates, what works with them, reliability patterns? | Update behavioral patterns, last touch |
| 4 | Relevant context file | Does this change the portfolio-level picture? New people, risks, decisions, org changes? | Micro-update the relevant context file |
| 5 | Decision Journal | Was a significant decision made (sets direction, sets precedent, should be referenced later)? | Log with context, who decided, implications |
| 6 | Wins Tracker | Did something close that passes the user's strategic filter? | Append immediately |
| 7 | Messaging Tracker | Does this resolve or update an open messaging thread? | Update status or archive |
| 8 | Domain knowledge | Did anyone explain a process, timeline norm, system behavior, ownership boundary, or governance flow? Was a misunderstanding corrected? Was a duration, SLA, or lead time confirmed? | Update the relevant `domain_*.md` file in memory. These compound across all projects. If it doesn't fit any existing domain, flag for domain discovery. |
| 9 | Principles | Did this reveal a universal principle -- something true beyond this specific project or organization? | Route to `System/Principles.md` under the appropriate category with date + source context. |

## Domain Knowledge Auto-Routing

When processing any meeting, working session, or intelligence, distinguish between:
- **(a) Project status** -- goes to working doc
- **(b) Institutional knowledge** about how the org, process, or infrastructure works -- goes to domain files

Both can come from the same meeting. Domain knowledge is fungible -- expertise learned in one project applies to all others.

## Report What You Touched

After each ingest, include one line: "Compiled to: [list of files updated]." If a file was skipped, that's fine -- but skipping ALL of them means the ingest wasn't fully processed.

Every new piece of intelligence should ripple through the compiled layer, not sit isolated in a meeting note. This is the difference between information storage and intelligence compounding.
