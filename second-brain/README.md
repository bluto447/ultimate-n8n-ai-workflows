# Second Brain System - n8n Workflows

A "Second Brain" capture and synthesis system using n8n, based on Nate B. Jones' architecture. The system captures thoughts via Telegram (text + voice), classifies them using Claude AI, stores them in Google Sheets, and delivers daily/weekly digests.

## Architecture

```
CAPTURE (Telegram) -> PROCESS (Claude AI) -> STORE (Google Sheets) -> SYNTHESIZE (Digests)
```

### Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| **Capture** | Telegram message | Classify and store thoughts |
| **Daily Digest** | 7:00 AM daily | Morning briefing |
| **Weekly Review** | Sunday 6:00 PM | Weekly synthesis |
| **Fix Command** | `/fix` message | Reclassify items |

### Categories

- **PERSON** - Information about people
- **PROJECT** - Work tasks and goals
- **IDEA** - Creative insights to explore later
- **ADMIN** - Logistics, appointments, errands
- **INBOX** - Ambiguous items for manual review

## Quick Start

1. **Import Workflows**: Import JSON files from `workflows/` folder into n8n
2. **Configure Credentials**: Set up required API credentials (see below)
3. **Create Google Sheet**: Set up the database with required sheets
4. **Update Placeholders**: Replace `YOUR_*` values in each workflow
5. **Activate**: Enable workflows in n8n

See `docs/setup-guide.md` for detailed instructions.

## Required Credentials

| Service | Purpose | n8n Credential Type |
|---------|---------|---------------------|
| Telegram | Input/output messaging | Telegram API |
| Anthropic | Claude AI classification | Anthropic API |
| OpenAI | Whisper transcription | OpenAI API |
| Google Sheets | Data storage | Google Sheets OAuth2 |
| Google Calendar | Calendar events (digest) | Google Calendar OAuth2 |

## File Structure

```
second-brain/
├── README.md
├── workflows/
│   ├── second-brain-capture.json
│   ├── second-brain-daily-digest.json
│   ├── second-brain-fix.json
│   └── second-brain-weekly-review.json
├── prompts/
│   ├── classification-prompt.md
│   ├── daily-digest-prompt.md
│   └── weekly-review-prompt.md
└── docs/
    ├── setup-guide.md
    └── sheets-schema.md
```

## Usage

### Capturing Thoughts

Send a message to your Telegram bot:
- **Text**: Just type your thought
- **Voice**: Record a voice memo (auto-transcribed)

You'll receive a confirmation with the classification:
```
Captured to PROJECT

Website redesign - consider adding dark mode

Next: Create mockups for dark mode toggle

SB-1705012345678
```

### Reclassifying Items

If an item was misclassified:
```
/fix SB-1705012345678 IDEA
```

### Digests

- **Daily** (7 AM): Morning briefing with yesterday's captures, today's calendar, and pending actions
- **Weekly** (Sunday 6 PM): Strategic review with patterns, insights, and next week priorities

## Customization

### Adjusting Classification

Edit the system prompt in the Capture workflow's "Classification Agent" node. The prompt is also documented in `prompts/classification-prompt.md`.

### Changing Schedule

Update the cron expressions in the trigger nodes:
- Daily Digest: `0 7 * * *` (7:00 AM daily)
- Weekly Review: `0 18 * * 0` (6:00 PM Sunday)

### Adding Categories

1. Create new sheet in Google Sheets with standard schema
2. Update the classification prompt to include the new category
3. The routing will work automatically

## Troubleshooting

### Voice messages not transcribing
- Verify OpenAI API credentials
- Check that the bot has permission to access voice files

### Classification going to INBOX too often
- Review the classification prompt
- Ensure examples cover your common input types
- Consider adjusting confidence thresholds

### Sheets errors
- Verify the spreadsheet ID is correct
- Check that all required sheets exist
- Ensure OAuth2 credentials have write access

## License

MIT License - feel free to use and modify for your own Second Brain system.
