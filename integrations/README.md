# Integrations

Lattice gets smarter when it's fed automatically. These integrations connect your existing tools to the intelligence layer so you don't have to copy-paste your life into markdown.

---

## Architecture

Every integration follows the same pattern:

```
External Tool → Integration Script → Markdown in Vault → Lattice Processes
```

Lattice doesn't care where the data comes from. It cares that markdown files land in the right folder, in the right format. As long as the output matches the spec, you can wire up any tool you want.

---

## The Three Pipelines

### 1. Meeting Notes Pipeline
**What:** Get meeting notes into your vault automatically.
**Why:** Meeting notes are the #1 intelligence source. Every commitment, decision, and relationship signal starts here.
**Output:** Markdown files in `vault/Notes/` with date, title, attendees, and content.

[Setup Guide →](meeting-notes/README.md)

### 2. Calendar Pipeline
**What:** Export your calendar into a format Lattice can use for daily briefs and weekly planning.
**Why:** The daily brief needs to know what meetings you have. The weekly game plan needs to see the full week. Without calendar data, you're prepping manually.
**Output:** Structured meeting list that Lattice reads during daily brief and game plan generation.

[Setup Guide →](calendar/README.md)

### 3. Messaging Pipeline
**What:** Daily digest of your DMs and key channels.
**Why:** Decisions happen in Slack/Teams/Discord. Commitments get made. Follow-ups get promised. Without this pipeline, that intelligence never enters the system.
**Output:** Daily digest file that feeds the Commitment Tracker and Stakeholder Intelligence.

[Setup Guide →](messaging/README.md)

---

## Automation

Once pipelines are set up, you can wire them to run automatically:
- **Scheduled tasks** (cron, Windows Task Scheduler, launchd)
- **Claude Code hooks** (trigger processing when new files land)
- **Manual triggers** (run a command when you're ready)

[Automation Guide →](automation/README.md)

---

## The Minimum Viable Setup

You don't need all three pipelines on day one. Start here:

1. **Week 1:** Drop meeting notes into the vault manually. Just markdown files with bullet points. Lattice will process them during your weekly review.
2. **Week 2:** Set up the calendar pipeline. Now daily briefs are automatic.
3. **Week 3:** Set up the meeting notes pipeline. Now ingestion is hands-free.
4. **Week 4+:** Add the messaging pipeline when you're ready for full intelligence capture.

The system works without any automation. Automation just removes friction.
