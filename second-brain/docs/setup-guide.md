# Second Brain Setup Guide

Complete setup instructions for the Second Brain n8n workflow system.

## Prerequisites

- n8n instance (self-hosted or cloud)
- Telegram account
- Google account
- Anthropic API key (Claude)
- OpenAI API key (Whisper)

## Step 1: Create Telegram Bot

1. Open Telegram and search for `@BotFather`
2. Send `/newbot` and follow the prompts
3. Save the **Bot Token** (format: `123456789:ABC...`)
4. Send `/setprivacy` and disable privacy mode to receive all messages
5. Start a chat with your bot and send `/start`
6. Get your **Chat ID** by sending a message to `@userinfobot`

## Step 2: Set Up Google Spreadsheet

1. Create a new Google Spreadsheet named "Second Brain"
2. Create these sheets with the exact names:
   - `Log`
   - `PERSON`
   - `PROJECT`
   - `IDEA`
   - `ADMIN`
   - `INBOX`

3. Add headers to the **Log** sheet (Row 1):
   ```
   ID | Timestamp | Summary | Routed To | Confidence | Needs Review | Fixed | Original Category
   ```

4. Add headers to all category sheets (PERSON, PROJECT, IDEA, ADMIN, INBOX):
   ```
   ID | Timestamp | Raw Input | Summary | Category | Confidence | Entities | Next Action | Needs Review | Input Type | Status
   ```

5. Note your **Spreadsheet ID** from the URL:
   ```
   https://docs.google.com/spreadsheets/d/SPREADSHEET_ID_HERE/edit
   ```

## Step 3: Configure n8n Credentials

### Telegram API
1. In n8n, go to **Credentials** > **New**
2. Select "Telegram API"
3. Enter your Bot Token
4. Save as "Telegram account"

### Anthropic API
1. Get your API key from [console.anthropic.com](https://console.anthropic.com)
2. In n8n, create new "Anthropic API" credential
3. Enter your API key
4. Save as "Anthropic account"

### OpenAI API
1. Get your API key from [platform.openai.com](https://platform.openai.com)
2. In n8n, create new "OpenAI API" credential
3. Enter your API key
4. Save as "OpenAI account"

### Google Sheets OAuth2
1. Create a project in [Google Cloud Console](https://console.cloud.google.com)
2. Enable the Google Sheets API
3. Create OAuth2 credentials (Web application)
4. Add n8n's OAuth callback URL as authorized redirect URI
5. In n8n, create new "Google Sheets OAuth2 API" credential
6. Enter Client ID and Client Secret
7. Click "Sign in with Google" to authorize
8. Save as "Google Sheets account"

### Google Calendar OAuth2 (for Daily Digest)
1. In the same Google Cloud project, enable Google Calendar API
2. In n8n, create new "Google Calendar OAuth2 API" credential
3. Use the same Client ID and Client Secret
4. Authorize and save as "Google Calendar account"

## Step 4: Import Workflows

1. Download workflow JSON files from `workflows/` folder
2. In n8n, click **Workflows** > **Import from File**
3. Import each workflow:
   - `second-brain-capture.json`
   - `second-brain-daily-digest.json`
   - `second-brain-fix.json`
   - `second-brain-weekly-review.json`

## Step 5: Update Placeholders

In each workflow, update these values:

| Placeholder | Value | Where to Find |
|-------------|-------|---------------|
| `YOUR_SPREADSHEET_ID` | Your Google Sheets ID | URL of your spreadsheet |
| `YOUR_TELEGRAM_CHAT_ID` | Your Telegram chat ID | @userinfobot |
| `YOUR_TELEGRAM_CREDENTIAL_ID` | n8n credential ID | Credentials page |
| `YOUR_ANTHROPIC_CREDENTIAL_ID` | n8n credential ID | Credentials page |
| `YOUR_OPENAI_CREDENTIAL_ID` | n8n credential ID | Credentials page |
| `YOUR_GOOGLE_SHEETS_CREDENTIAL_ID` | n8n credential ID | Credentials page |
| `YOUR_GOOGLE_CALENDAR_CREDENTIAL_ID` | n8n credential ID | Credentials page |

### How to Find Credential IDs

1. Go to **Credentials** in n8n
2. Click on a credential
3. Look at the URL: `.../credentials/CREDENTIAL_ID`

Alternatively, select the credential from the dropdown in each node and n8n will populate the ID automatically.

## Step 6: Test the Capture Workflow

1. **Activate** the Capture workflow
2. Send a test message to your Telegram bot:
   ```
   Remember to buy milk tomorrow
   ```
3. Check that you receive a confirmation message
4. Verify the entry appears in:
   - The `ADMIN` sheet (with full details)
   - The `Log` sheet (with routing info)

## Step 7: Activate Scheduled Workflows

1. Activate the **Daily Digest** workflow
2. Activate the **Weekly Review** workflow
3. Optionally, activate the **Fix Command** workflow

## Step 8: Test Voice Capture (Optional)

1. Send a voice memo to your Telegram bot
2. Verify it gets transcribed and classified correctly
3. Check the `Input Type` column shows "voice"

## Troubleshooting

### "Unauthorized" errors in Telegram
- Verify bot token is correct
- Make sure you've started a chat with the bot

### Google Sheets "Access Denied"
- Re-authorize the OAuth2 credentials
- Check that the Sheets API is enabled

### Claude classification fails
- Verify Anthropic API key is valid
- Check you have API credits available

### Voice transcription fails
- Verify OpenAI API key is valid
- Check that voice messages are in a supported format (OGG)

## Optional Enhancements

### Add Error Notifications
Add a Telegram node at the end of error branches to notify you of failures.

### Webhook instead of Polling
For faster response, configure Telegram webhook mode instead of polling.

### Multiple Users
To support multiple users, add user ID validation and per-user spreadsheets.

## Support

For issues with these workflows, check:
- n8n community forum
- Repository issues page
- n8n documentation for node-specific help
