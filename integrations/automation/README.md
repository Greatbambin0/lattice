# Automation

Wire your pipelines to run automatically so the system feeds itself.

---

## Philosophy

Automation should be invisible. You shouldn't think about feeding Lattice. The pipelines should run in the background, and when you start a session, fresh intelligence is already waiting.

Start manual. Automate what becomes repetitive. Don't over-engineer on day one.

---

## Automation Layers

### Layer 1: Scheduled Tasks

Run your pipeline scripts on a schedule.

**macOS (launchd / cron):**
```bash
# Example: pull calendar every morning at 7am
crontab -e
0 7 * * * /path/to/lattice/integrations/calendar/pull-calendar.sh
```

**Linux (cron):**
```bash
0 7 * * * /path/to/lattice/integrations/calendar/pull-calendar.sh
0 18 * * * /path/to/lattice/integrations/messaging/daily-digest.sh
```

**Windows (Task Scheduler):**
1. Open Task Scheduler
2. Create Basic Task
3. Set trigger (daily, specific time)
4. Set action (run your script)
5. Done

**Example schedules:**
| Pipeline | When | Why |
|----------|------|-----|
| Calendar export | 7:00 AM daily | Ready before your first session |
| Meeting notes sync | Every 30 min during work hours | Catch new transcripts quickly |
| Message digest | 6:00 PM daily | Capture the day's communications |

### Layer 2: Claude Code Hooks

Claude Code supports hooks that run shell commands in response to events. Use these to trigger intelligence processing when new files land.

**Example hook concept:**
When a new file appears in `vault/Notes/`, automatically trigger post-meeting processing.

See [Claude Code hooks documentation](https://docs.anthropic.com/en/docs/claude-code) for setup.

### Layer 3: File Watchers

Use filesystem watchers to detect new files and trigger processing automatically.

**macOS/Linux (fswatch):**
```bash
fswatch -o vault/Notes/ | xargs -n1 -I{} echo "New meeting note detected"
```

**Cross-platform (Node.js):**
```javascript
const chokidar = require('chokidar');
chokidar.watch('vault/Notes/').on('add', (path) => {
    console.log(`New file: ${path}`);
    // trigger processing
});
```

### Layer 4: Claude Code Scheduled Agents

Claude Code supports scheduled remote agents (triggers) that can run on a cron schedule. These can execute full Lattice protocols automatically.

**Example use cases:**
- Friday 5pm: auto-run weekly review prep (scan vault, flag new notes)
- Daily 7am: generate daily brief from calendar data
- Daily 6pm: process any unprocessed meeting notes

---

## Recommended Automation Timeline

**Week 1-2: Manual everything.**
Get comfortable with the system. Understand what each pipeline does. Drop files manually.

**Week 3: Automate calendar.**
This is the highest-ROI automation. Daily briefs with real meeting data, no effort.

**Week 4: Automate meeting notes.**
Set up your transcription pipeline. Notes land in the vault automatically.

**Week 5+: Automate messaging.**
Daily digest runs end-of-day. Full intelligence capture.

**Ongoing: Add hooks and watchers as needed.**
The goal is zero-friction intelligence ingestion. You take meetings, have conversations, make decisions. The system captures and processes everything in the background.

---

## Troubleshooting

**Scripts not running on schedule:**
- Check permissions (chmod +x on Unix)
- Check paths (use absolute paths in cron/Task Scheduler)
- Check logs (redirect output to a log file)

**Files not being detected:**
- Verify the vault path is correct
- Check file naming convention matches what Lattice expects
- Ensure the script has write permissions to the vault folder

**Authentication expiring:**
- API tokens for Google, Microsoft, Slack may expire
- Set up token refresh in your scripts
- Use long-lived tokens where available (with appropriate security)
