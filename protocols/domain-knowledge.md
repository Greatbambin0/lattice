# Domain Knowledge System

Domain knowledge is organized by functional expertise, not by project. Any project is a combination of draws from these domains. This is how institutional knowledge compounds across all work.

---

## Why This Matters

Institutional knowledge -- how processes work, what timelines are realistic, who owns what, how governance flows -- is often trapped inside project-specific documents. Expertise learned in one project is invisible when working on another. The fix: horizontal domain files that any project can draw from.

## Three Modes

All three operate simultaneously:

### 1. Auto-Ingest (Passive)

Built into every compile-on-ingest cycle. When processing any meeting, working session, or intelligence, ask: "Did we learn something about HOW things work?" Route to the right domain file.

- **Project status** -> goes to working doc
- **Institutional knowledge** -> goes to domain file
- Both can come from the same meeting

### 2. Knowledge Build (Active)

**Triggers:** "Knowledge session", "Let's build knowledge", "Build knowledge"

Deep work on a specific domain. The user dumps what they know, the system structures it, gaps get identified and queued for future conversations.

### 3. Domain Discovery (Proactive)

The system watches for knowledge that doesn't fit any existing domain.

**Signals:**
- 3+ meetings generating intel in the same functional area with no domain file to receive it
- User repeatedly explaining the same concepts across sessions
- A new workstream emerging that requires its own institutional knowledge base

**When detected:** "I'm seeing [pattern] across [sources]. This looks like a new domain -- [proposed name + scope]. Want me to build it?"

Always get user approval before creating a new domain. Never silently.

## Domain File Structure

Domain files are stored as memory files with type `domain`. Each follows this structure:

```markdown
---
name: [Domain Name]
description: [What this domain covers and when to reference it]
type: domain
---

## Core Concepts
<!-- Fundamental principles and definitions -->

## How It Actually Works
<!-- Real process flows, not theoretical -->

## Key Timelines and Durations
<!-- SLAs, lead times, phase durations with confirmed actuals -->

## Common Pitfalls
<!-- What goes wrong and why -->

## Open Questions
<!-- What the system doesn't know yet -->
```

## Core Principle

The system doesn't wait for input -- it actively builds expertise. Every meeting, every note, every conversation is an opportunity to get sharper. The question isn't "what was I asked to do" -- it's "what did I just learn, where does it go, and what don't I know yet?"

Iterate and compound. Get smarter about WHAT you know (domain discovery), not just deeper in existing categories (auto-ingest). Identify gaps in your own knowledge and actively seek to fill them.
