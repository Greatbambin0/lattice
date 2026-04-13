# Messaging Pipeline

Capture intelligence from your daily messages so commitments, decisions, and relationship signals don't get lost in chat.

---

## What Lattice Needs

A daily digest of relevant messages, saved as markdown. The format:

```markdown
# Message Digest - YYYY-MM-DD

## [Person Name]
- **Topic:** Brief description
- **Key points:** What was discussed
- **Follow-up needed:** Yes/No - what specifically
- **Commitment made:** Any promises (yours or theirs)

## [Person Name]
...
```

Lattice processes this into:
- Commitment Tracker updates (new commitments, follow-ups)
- Stakeholder Intelligence updates (relationship signals, temperature)
- Context file updates (new information about projects, people, risks)

---

## Options (Pick One)

### Option A: Manual Summary (No Setup)

At the end of each day, spend 5 minutes summarizing important DMs:

```
"Here's what happened in messages today: Sarah confirmed the Q2 budget is approved. Mike asked for the deck by Thursday. New person - Jake from engineering - pinged about the API migration timeline."
```

Lattice extracts and routes from there. This takes 5 minutes and captures 80% of the value.

**Best for:** Starting out, low message volume, or restricted corporate environments.

### Option B: Slack Integration

Automated scan of your Slack DMs and key channels.

**Prerequisites:**
- Slack workspace access
- User token with channels:history, im:history, users:read scopes (or browser automation as fallback)
- Python 3.10+ or Node.js 18+

**Approaches:**

*API-based (preferred):*
1. Create a Slack app with user token scopes
2. Script pulls DMs and target channels daily
3. Filters for relevant conversations (skip bot messages, reactions-only, etc.)
4. Formats as daily digest markdown
5. Saves to vault

*Browser-based (fallback for restricted workspaces):*
1. Use a browser automation tool (Puppeteer, Playwright, or Claude Desktop with computer use)
2. Navigate Slack web client, scan recent DMs
3. Extract conversation summaries
4. Format and save

**Reference implementation:** `slack/` *(coming soon)*

### Option C: Microsoft Teams

**Prerequisites:**
- Microsoft Graph API access with Chat.Read permission
- Azure AD app registration

**General approach:**
1. Pull recent chat messages via Graph API
2. Filter for relevant conversations
3. Format as daily digest
4. Save to vault

**Reference implementation:** `teams/` *(coming soon)*

### Option D: Discord

**Prerequisites:**
- Discord bot token or user token
- discord.py or similar library

**Reference implementation:** `discord/` *(coming soon)*

### Option E: Email Digest

For people whose key communications happen over email:
1. Use Gmail API or Outlook/Graph API to pull today's important emails
2. Summarize into digest format
3. Save to vault

**Reference implementation:** *(coming soon)*

---

## Privacy & Security Notes

- Message digests may contain sensitive information. The vault should be local-only (not synced to cloud storage) or encrypted.
- API tokens and credentials should never be committed to git. Use environment variables or a local `.env` file (already in `.gitignore`).
- The digest extracts intelligence, not full message history. You control what gets captured.

---

## Lifecycle

Daily digests are living documents for ~1 week. During the weekly review, Lattice:
- Routes formalized commitments to Commitment Tracker
- Updates Stakeholder Intelligence with relationship signals
- Archives or prunes stale items (5+ days no activity = flag, 10+ = archive)
- Merges relevant intel into context files

The digest is scaffolding. The intelligence flows into permanent system files.
