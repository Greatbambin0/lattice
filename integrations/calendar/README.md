# Calendar Pipeline

Export your calendar so Lattice can build daily briefs and weekly game plans with real meeting data.

---

## What Lattice Needs

A structured view of your meetings for a given day or week. The format can be:

**Option 1: Markdown file** (simplest)
```markdown
# Calendar - YYYY-MM-DD

| Time | Meeting | Attendees |
|------|---------|-----------|
| 9:00 AM | Q2 Planning | Sarah, Mike, Jess |
| 10:30 AM | 1:1 with Manager | David |
| 2:00 PM | Client Review | Acme team |
```

**Option 2: Just tell Lattice**
```
"My meetings tomorrow: 9am Q2 Planning with Sarah/Mike/Jess, 10:30 1:1 with David, 2pm Client Review with Acme"
```

Lattice can work with either. Structured files enable automation. Plain language works for manual use.

---

## Options (Pick One)

### Option A: Manual (No Setup)

At the start of each day or during your Sunday game plan, paste your calendar into the session or into a markdown file. Quick and effective.

**Best for:** People who want to start simple, or who have a small number of meetings.

### Option B: Google Calendar Export

Use the Google Calendar API to pull your schedule into markdown automatically.

**Prerequisites:**
- Google Cloud project with Calendar API enabled
- OAuth credentials (calendar read-only scope)
- Python 3.10+ or Node.js 18+

**General approach:**
1. Authenticate with Google Calendar API
2. Pull events for target date range
3. Format as markdown table
4. Save to vault or pipe directly to Lattice

**Reference implementation:** `google-calendar/` *(coming soon)*

### Option C: Outlook / Microsoft 365

Use the Microsoft Graph API to export calendar events.

**Prerequisites:**
- Azure AD app registration with Calendars.Read permission
- OAuth credentials
- Python 3.10+ or Node.js 18+

**General approach:**
1. Authenticate with Microsoft Graph API
2. Pull calendar events for target date range
3. Format as markdown table
4. Save to vault or pipe directly to Lattice

**Reference implementation:** `outlook/` *(coming soon)*

### Option D: iCal / .ics Import

Most calendar apps can export .ics files. A simple parser can convert these to markdown.

**Best for:** Apple Calendar, Fastmail, or any CalDAV-based calendar.

**Reference implementation:** `ical/` *(coming soon)*

### Option E: Screenshot + Claude Vision

If API access is complicated (corporate SSO, restricted permissions), you can:
1. Screenshot your calendar view
2. Drop it into the session
3. Lattice reads the image and extracts your meetings

This is surprisingly effective and requires zero setup.

---

## How Lattice Uses Calendar Data

**Daily brief generation:**
- Builds a meeting-by-meeting prep with stakeholder intelligence, open commitments, and active threads for each meeting
- Identifies gaps for deep work or quick wins

**Weekly game plan:**
- Maps the full week to identify heavy vs light days
- Suggests which Big Rocks to tackle on which days based on meeting density
- Flags days where protected time is at risk

**Meeting prep:**
- When you say "prep me for [meeting]," Lattice cross-references the attendee list against People Context and Stakeholder Intelligence
