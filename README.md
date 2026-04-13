# Lattice

### A full-stack intelligence OS for your life, powered by Claude.

---

## What if AI wasn't your assistant, but your chief of staff?

Most people use AI like a search bar with personality. Ask a question, get an answer, forget everything, start over tomorrow.

Lattice is different. It's an intelligence operating system that runs on top of your life and gets smarter every single week.

- **Remembers everything** -- every commitment you've made, every decision, every relationship, every pattern about how your world actually works
- **Compounds weekly** -- a structured 13-step intelligence cycle that synthesizes your entire week into actionable context for the next one
- **Runs proactively** -- preps you before meetings, flags overdue commitments, surfaces risks you forgot about, and proposes strategic moves before you think of them
- **Scores your life** -- weekly scoring across every dimension that matters to you with Big Rocks that move the needle and trends that catch silent decline
- **Learns your patterns** -- how you communicate, how your org works, who delivers and who doesn't, what strategies land and which ones miss
- **Builds institutional knowledge** -- horizontal domain expertise that compounds across all your projects, not trapped in any single workstream
- **Scales from daily to annual** -- daily shutdowns, weekly reviews, monthly synthesis, quarterly recalibration, annual retrospective. Each cadence feeds the next.

This isn't a prompt library. It's not a template pack. It's an operating system that turns Claude into a strategic partner who knows your world as well as you do.

**Week 1, it's useful. Week 8, it's indispensable. Week 20, it knows your world better than your closest colleague.**

---

## The Intelligence Stack

Lattice is built in layers. Each layer feeds the others. That's why it compounds.

```
Layer 8: Operating Doctrine     Your principles applied as a FILTER on every
                                recommendation. Not a document -- a lens.

Layer 7: Strategic Lens         Your decision-making framework. The system learns
                                how YOU evaluate problems and what's worth your time.

Layer 6: Life Scoring           Rate every role weekly. Set Big Rocks. Track trends.
                                Stop letting important dimensions silently decay.

Layer 5: Weekly Intelligence    The compounding engine. 13-step Friday review feeds
         Cycle                  Sunday game plan feeds Monday execution. Monthly,
                                quarterly, annual cadences aggregate upward.

Layer 4: Stakeholder            How to work with every person in your orbit.
         Intelligence           Communication styles, reliability, temperature.
                                Walk into every room prepared.

Layer 3: Commitment             What you owe. What others owe you. Aging analysis.
         Tracking               Priority tiers. Velocity patterns. Nothing falls
                                through the cracks.

Layer 2: Living Context +       Documents that reflect your CURRENT reality plus
         Domain Knowledge       horizontal institutional expertise that compounds
                                across all projects.

Layer 1: Memory                 AI that remembers you. Preferences, feedback,
                                projects, references, domains. Never re-explain.
```

---

## What Makes This Different

| Most AI setups | Lattice |
|---|---|
| One-shot conversations | Persistent, compounding intelligence |
| You remember to prompt it | It proactively surfaces what you need |
| Generic responses | Calibrated to your context, your people, your patterns |
| Notes and summaries | Commitments, decisions, stakeholder dynamics, risk signals |
| Weekly review is a chore | Weekly review is automated 13-step intelligence processing |
| AI forgets everything | AI builds a sharper model of your world every week |
| You manage the AI | The AI manages your operating rhythm |
| Knowledge trapped in projects | Domain knowledge compounds across all projects |
| Weekly cadence only | Daily shutdown through annual review -- nested cadences |
| Static system | Self-evolving with architecture governance |

---

## Who This Is For

Anyone whose life has complexity worth managing:

- **Program/project managers** tracking commitments across dozens of stakeholders
- **Founders** juggling product, fundraising, hiring, and ops simultaneously
- **Consultants** managing multiple client engagements and relationships
- **Executives** who need strategic context before every meeting
- **Traders/investors** tracking positions, theses, and market dynamics
- **Creators** managing content pipelines, brand partnerships, and audience strategy
- **Anyone** who has 10+ meetings a week and commitments across multiple people

If your work involves tracking what people owe you, making decisions with incomplete information, and maintaining relationships that matter -- Lattice is for you.

---

## Quick Start (15 minutes)

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and authenticated
- A folder for your vault (Obsidian recommended, but plain markdown folders work fine)

### Step 1: Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/lattice.git
cd lattice
```

### Step 2: Copy the protocol into your Claude config

```bash
# The brain (required)
cp .claude/CLAUDE.md ~/.claude/CLAUDE.md

# The protocols (required -- CLAUDE.md references these)
cp -r protocols/ ~/.claude/protocols/

# The memory system (required)
mkdir -p ~/.claude/projects/YOUR_PROJECT/memory
cp -r memory/* ~/.claude/projects/YOUR_PROJECT/memory/
```

### Step 3: Point Lattice at your vault

Update the working directory path in `CLAUDE.md` to point to wherever you keep your notes.

### Step 4: Set up your vault

```bash
cp -r vault/* ~/Documents/YOUR_VAULT/
```

### Step 5: First run -- Identity Intake

Start a Claude Code session in your vault directory. Lattice detects it's the first run and walks you through 7 questions that seed the entire system:

1. Who are you?
2. What are your projects?
3. Who are your people?
4. What dimensions matter to you?
5. What does your week look like?
6. How do you communicate?
7. What are your operating principles?

### Step 6: Run your first weekly review

```
"Let's do a weekly review"
```

That's it. You're running Lattice.

See [QUICK-START.md](QUICK-START.md) for detailed setup instructions.

---

## The System Architecture

```
lattice/
|-- .claude/CLAUDE.md              # The brain (routing table + core identity)
|-- protocols/                      # Operational manuals (14 protocol files)
|   |-- session-start.md           # 8-step startup
|   |-- compile-on-ingest.md       # 9-row universal processing checklist
|   |-- weekly-review.md           # 13-step Friday pipeline
|   |-- session-crystallization.md # End-of-session digest
|   |-- mid-week-maintenance.md    # Lightweight maintenance pass
|   |-- daily-shutdown.md          # EOD recalibration ritual
|   |-- full-sync.md               # Total intelligence flush
|   |-- review-cadences.md         # Monthly / quarterly / annual
|   |-- meeting-prep.md            # Pre-meeting intelligence brief
|   |-- post-meeting.md            # Post-meeting extraction
|   |-- daily-brief.md             # Daily brief generation
|   |-- domain-knowledge.md        # Institutional expertise system
|   |-- system-governance.md       # Architecture evolution rules
|   |-- dashboard.md               # Cockpit view protocol
|
|-- vault/
|   |-- System/
|   |   |-- Commitment Tracker.md
|   |   |-- Dashboard.md
|   |   |-- Decision Journal.md
|   |   |-- Stakeholder Intelligence.md
|   |   |-- Wins Tracker.md
|   |   |-- Principles.md
|   |   |-- Inbox/
|   |-- Context Files/
|   |   |-- Business Context.md
|   |   |-- People Context.md
|   |   |-- Strategy Context.md
|   |-- Working Documents/
|   |-- Weekly Reviews/
|   |-- Monthly Reviews/
|   |-- Quarterly Reviews/
|   |-- Daily Briefs/
|   |-- Notes/
|
|-- memory/
|   |-- MEMORY.md
|   |-- templates/
|
|-- commands/COMMANDS.md
|-- integrations/
|-- README.md
|-- QUICK-START.md
|-- LICENSE
```

---

## The Cadence Stack

Lattice operates on nested cycles. Each cadence reads the output of the one below it.

```
Annual    -------- Full year synthesis, performance review, career trajectory
Quarterly -------- Strategic recalibration, framework catalog, relationship map
Monthly   -------- Theme persistence, commitment velocity, positioning trends
Weekly    -------- 13-step intelligence cycle (the compounding engine)
Daily     -------- Shutdown recalibration, meeting prep, post-meeting processing
Session   -------- 8-step startup, compile-on-ingest, crystallization
```

---

## Commands

Lattice responds to natural language, but these trigger phrases activate specific protocols:

| Command | What it does |
|---|---|
| "Weekly review" | Full 13-step Friday intelligence cycle |
| "Game plan" | Role scoring, Big Rocks, Daily Big 3, protected time |
| "Prep me for today" | Daily meeting briefs with full context |
| "Prep me for [meeting]" | Single meeting prep with stakeholder intel |
| "Process the [meeting]" | Post-meeting extraction and system updates |
| "Full sync" | Total intelligence flush -- every layer touched |
| "EOD" / "Shutdown" | End-of-day recalibration -- tomorrow's Big 3 from live state |
| "Quick maintenance" | 15-min mid-week system check |
| "Knowledge session" | Deep domain knowledge build |
| "Monthly review" | Month-level synthesis from 4 weekly reviews |
| "Quarterly review" | Strategic recalibration and framework catalog |
| "Annual review" | Full year retrospective |
| "Update dashboard" | Regenerate system cockpit view |
| "What do I owe [person]?" | Commitment lookup |
| "What does [person] owe me?" | Commitment lookup |
| "What do I know about [person]?" | Full stakeholder profile |

See [COMMANDS.md](commands/COMMANDS.md) for the full list.

---

## How It Learns

Lattice gets smarter through five mechanisms:

**1. Feedback memory** -- When you correct the system or confirm an approach, it saves a persistent rule. Never makes the same mistake twice. Never drifts from what works.

**2. Pattern detection** -- Over time, Lattice notices patterns about people, processes, and timelines. Whose estimates are reliable? Which processes run long? What decisions get stuck? Analysis gets sharper each session.

**3. Strategic lens calibration** -- When you reject or reframe a recommendation, Lattice updates its model of how you think. When you build something the system didn't propose, it asks why and learns the trigger.

**4. Domain knowledge compounding** -- Institutional expertise captured from any meeting is available to all projects. Three modes: auto-ingest (passive), knowledge build (active), domain discovery (proactive).

**5. Voice and style learning** -- When you share written communications, Lattice extracts your patterns. Over time, drafts match your actual voice, not generic AI output.

---

## Philosophy

**Intelligence compounds. Information doesn't.**

A note is information. A note processed into a commitment with an owner, a due date, and an aging flag is intelligence. A pattern noticed across 12 weeks of meeting notes about who consistently delivers late is intelligence. A pre-meeting brief that pulls together three open threads from different conversations is intelligence.

Most productivity systems help you store information. Lattice processes information into intelligence and feeds it forward.

**The system should be invisible infrastructure.**

You shouldn't have to think about maintaining it. The weekly cadence maintains itself. Context files update as a byproduct of normal work. Memory accumulates from natural corrections and confirmations.

**Self-evolving with governance.**

Lattice includes its own architecture governance -- 7 principles and a 13-point integration checklist that ensures new features are properly wired. The system knows how to grow without becoming bloated.

**Learn and get better every day.**

Every interaction teaches. Every pattern feeds forward. Every prediction gets calibrated against reality. The goal isn't a static system that works. It's a dynamic system that improves.

---

## Contributing

This is an open-source intelligence framework. Fork it, adapt it, make it yours. If you build something that makes the system better, PRs are welcome.

---

## License

MIT

---

Built by humans, powered by Claude. The AI doesn't replace your thinking. It amplifies it.
