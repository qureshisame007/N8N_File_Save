# n8n Content Automation (Gemini → GitHub → Telegram)

An n8n workflow that generates a short AI learning note every day, saves it to GitHub, and sends a Telegram message. It checks for missing input, avoids duplicates, retries failures, and logs every run.

## How it works

1. **Schedule Trigger** runs the workflow once a day.
2. **Pick Topic** selects the topic for the day. If the topic is empty, the run is skipped and a Telegram message is sent.
3. **Gemini Generate** creates the note. Retry on fail is on (up to 5 tries), because Gemini sometimes returns a 503 error.
4. **Validate Output** removes markdown fences, parses the JSON, and fails clearly if title, caption or notes are missing.
5. **Check File Exists** asks GitHub if the file is already there.
6. **File Exists?** decides what to do:
   - File exists: update it using its SHA, so GitHub accepts the change.
   - File does not exist: create a new file.
7. **Telegram Success** sends a message with the file path.
8. **Log** saves one row per run in a data table: `saved`, `skipped` or `failed`.

## Error handling

A separate **Error Handler** workflow (Error Trigger) sends a Telegram alert with the workflow name, the failed node, and the error message. It also writes a `failed` row to the log.

## Files in this repo

- `workflows/` contains the exported workflow JSON files (main workflow and error handler).
- Screenshots of the workflow, the error handler, and the data table.

## Tools used

n8n Cloud, Gemini API, GitHub API, Telegram Bot API, n8n Data Tables

## Setup

1. Import the JSON files into n8n.
2. Create these credentials in n8n:
   - Gemini API key (Header Auth, header name `x-goog-api-key`)
   - GitHub token with Contents read/write access (Header Auth, `Authorization: Bearer <token>`)
   - Telegram bot token
3. Replace `YOUR_CHAT_ID` with your Telegram chat ID.
4. Create a data table named `pipeline_log` with the columns `date`, `topic`, `status`, `file`.
5. In the main workflow settings, set the error workflow to the Error Handler.

No API keys or tokens are stored in this repo.

## Author

Sameer Qureshi
