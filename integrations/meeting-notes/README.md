# Meeting Notes Pipeline

Get meeting notes into your vault automatically so Lattice can process them into intelligence.

---

## What Lattice Needs

A markdown file per meeting in `vault/Notes/` with this minimum structure:

```markdown
# [Meeting Title]

**Date:** YYYY-MM-DD
**Attendees:** Name1, Name2, Name3

## Notes
- bullet points, paragraphs, whatever you have
```

That's it. Lattice handles extraction of commitments, decisions, risks, and stakeholder updates from whatever format you provide. Cleaner notes produce sharper intelligence, but rough bullets work fine.

---

## Options (Pick One)

### Option A: Manual Drop (No Setup)

Just create markdown files in `vault/Notes/`. Write them by hand, paste from your notes app, whatever. This is how most people start.

**Best for:** People who take notes in a specific app and want to paste them over, or who only have a few meetings per week.

### Option B: Zoom Local Recordings

If you use Zoom and save recordings locally, a watcher script can detect new recordings, extract the transcript, and convert to markdown in your vault.

**Prerequisites:**
- Zoom configured to save recordings locally (Settings → Recording → Store recordings locally)
- Python 3.10+
- Zoom transcript files (.vtt) enabled

**Reference implementation:** `zoom-local/` *(coming soon)*

### Option C: AI Transcription Service

Services like Fireflies.ai, Otter.ai, or Granola capture meetings and provide transcripts via API or export.

**General approach:**
1. Configure your transcription service to export markdown or plain text
2. Set up a script or Zapier/Make workflow to drop exports into `vault/Notes/`
3. Lattice picks them up on next session or sync

**Reference implementations:** *(coming soon)*

### Option D: Google Meet

Google Meet recordings with Google Docs transcripts can be exported via Google Apps Script or API.

**Reference implementation:** `google-meet/` *(coming soon)*

### Option E: Build Your Own

Any tool that can output text can feed Lattice. The spec is simple:

1. Get the text out of your meeting tool (API, export, copy-paste automation)
2. Format as markdown with date, title, attendees at minimum
3. Save to `vault/Notes/YYYY-MM-DD [Meeting Title].md`

If you build an integration for a tool not listed here, consider submitting a PR.

---

## Post-Ingestion

Once notes land in the vault, tell Lattice:

```
"Process the [meeting name]"
```

Or during a full sync or weekly review, Lattice automatically detects and processes new notes.

---

## File Naming Convention

```
vault/Notes/YYYY-MM-DD [Meeting Title].md
```

Examples:
- `2026-04-07 Q2 Planning Sync.md`
- `2026-04-07 1on1 with Sarah.md`
- `2026-04-08 Client Review - Acme Corp.md`

Lattice uses the date prefix for chronological ordering and change detection.
