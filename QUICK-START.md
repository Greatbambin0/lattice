# Quick Start

Get Lattice running in 15 minutes.

---

## What You Need

- **Claude Code** installed and authenticated ([docs](https://docs.anthropic.com/en/docs/claude-code))
- **A folder for your vault** -- Obsidian is great but not required. Plain markdown folders work fine.

## Setup

### 1. Clone

```bash
git clone https://github.com/YOUR_USERNAME/lattice.git
```

### 2. Install the Protocol

Copy the Lattice brain and protocols into your Claude config:

```bash
# The brain (required)
cp lattice/.claude/CLAUDE.md ~/.claude/CLAUDE.md

# The protocols (required -- CLAUDE.md references these)
cp -r lattice/protocols/ ~/.claude/protocols/

# The memory system (required)
mkdir -p ~/.claude/projects/YOUR_PROJECT/memory
cp -r lattice/memory/* ~/.claude/projects/YOUR_PROJECT/memory/
```

### 3. Set Up Your Vault

Copy the vault templates to wherever you want your intelligence layer to live:

```bash
cp -r lattice/vault/* ~/Documents/YOUR_VAULT/
```

Or if you already use Obsidian, copy the System/, Context Files/, Working Documents/, Weekly Reviews/, Monthly Reviews/, Quarterly Reviews/, and Daily Briefs/ folders into your existing vault.

### 4. Update the Path

Open `~/.claude/CLAUDE.md` and update the vault path to point to your folder. Also update protocol file paths if you placed them somewhere other than `~/.claude/protocols/`.

### 5. First Run

Start Claude Code in your vault directory:

```bash
cd ~/Documents/YOUR_VAULT
claude
```

Lattice detects empty context files and walks you through the identity intake -- 7 questions that seed the entire system:

1. **Who are you?** -- Your role, responsibilities, what success looks like
2. **What are your projects?** -- Active workstreams and areas of focus
3. **Who are your people?** -- Key stakeholders, reports, managers, collaborators
4. **What dimensions matter?** -- Life scoring categories (default: Professional, Relationships, Health, Growth, Finances, Creative)
5. **What does your week look like?** -- Recurring meetings, rituals, deep work blocks
6. **How do you communicate?** -- Your style, preferences, what you want from the system
7. **What are your operating principles?** -- How you evaluate what's worth your time, your decision-making framework

### 6. Your First Weekly Review

After a week of using your vault (taking meeting notes, jotting things down), run:

```
"Let's do a weekly review"
```

Watch the 13-step pipeline synthesize your entire week into actionable intelligence.

---

## What Happens Next

### Week 1: Foundation
The system is useful. It tracks commitments, preps you for meetings, and starts learning your patterns. Run your first weekly review on Friday.

### Week 2-3: Context Builds
Stakeholder intelligence starts compounding. The system knows your people. Meeting preps get sharper. The commitment tracker catches things you'd have missed.

### Week 4: Cadences Lock In
Daily shutdowns recalibrate priorities from live state. Mid-week maintenance prevents staleness. The weekly cycle is smooth. You stop thinking about maintaining the system.

### Week 8: Domain Knowledge Compounds
Institutional knowledge is flowing across projects. The system starts flagging risks before you see them. Pattern detection gets real.

### Week 12+: Strategic Partner
The system thinks the way you think. Strategic proposals start landing. Monthly reviews reveal trends invisible at the weekly level. The operating doctrine filter catches low-leverage work automatically.

### Week 20+: Full Intelligence OS
Quarterly reviews show trajectory. The principles log has universal insights. Domain knowledge is deep. The system knows your world better than your closest colleague.

---

## Tips

- **Don't skip the weekly review.** It's the compounding engine. Skipping a week doesn't break anything, but the system gets dumber for a week.
- **Run daily shutdowns.** They take 15 minutes and are the bridge between static weekly planning and dynamic daily execution.
- **Let the system learn from corrections.** "Don't do that" and "yes, exactly like that" are both saved as persistent rules.
- **Feed it meeting notes.** The more context in the vault, the sharper the intelligence.
- **Trust the session start.** Lattice briefs you at every session start. Don't re-explain what happened last time.
- **Use the Intelligence Inbox.** Quick captures that don't fit a meeting note go in `System/Inbox/`. They get processed during maintenance sweeps.
- **Let domain knowledge build naturally.** The system auto-routes institutional expertise from meetings. Over time, you build a knowledge base that's fungible across all projects.
- **Start manual, automate later.** The system works without any automation. Add pipelines as you find friction.
