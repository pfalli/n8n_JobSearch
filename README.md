# n8n Job Hunter

An n8n workflow that searches recent LinkedIn job listings, compares each listing with a resume using Gemini, stores results in Google Sheets, and can send high-scoring matches to Telegram.

![Workflow overview](n8n.png)

## Privacy and security

This repository contains a reusable workflow template only. It intentionally excludes resumes, application data, n8n credential bindings, Google resource IDs, Telegram chat IDs, and n8n instance metadata. Never commit exported credentials, `.env`, resumes, or generated application data.

## Setup

1. Import `Job Application Workflow.json` into n8n.
2. Copy `.env.example` to `.env` and provide your own Google Drive file ID, Google Sheet ID, and optional Telegram chat ID.
3. Make those environment variables available to the n8n process. For Docker Compose, add them under the n8n service `environment` or use `env_file`.
4. In n8n, select your own Google Drive, Google Sheets, Gemini, and Telegram credentials on the corresponding nodes. Credential bindings are deliberately not included in the exported template.
5. Create two sheets using the names/IDs expected by the workflow, or update the two Google Sheets nodes after import. The input sheet uses `Keyword`, `Location`, `Experience Level`, `Remote`, `Job Type`, and `Easy Apply`; the output sheet uses `Title`, `Company`, `Location`, `Link`, `Score`, `Description`, and `Cover Letter`.
6. Test the workflow manually before enabling its schedule. The Telegram node is disabled by default.

## Required environment variables

| Variable | Purpose |
| --- | --- |
| `RESUME_GOOGLE_DRIVE_FILE_ID` | ID of the private resume PDF in Google Drive |
| `JOB_HUNTER_SPREADSHEET_ID` | ID of the private Google Sheets workbook |
| `TELEGRAM_CHAT_ID` | Destination chat for optional notifications |

## Before publishing changes

- Export workflows without credential data.
- Search diffs for names, email addresses, phone numbers, document URLs/IDs, chat IDs, tokens, and resume text.
- Keep personal documents under an ignored `private/` or `resumes/` directory.
- If a real secret was ever committed, revoke/rotate it and purge it from Git history; deleting it in a later commit is not sufficient.

## Responsible use

Review generated scores and cover letters before applying. Respect website terms, rate limits, privacy requirements, and applicable anti-automation rules. AI output can be inaccurate and should not invent candidate experience.
