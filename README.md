# n8n AI Ops Starter Pack (3 workflows)

Three ready-to-import n8n workflows for common small-business ops. No SaaS, no monthly fee from this pack: you bring your own API keys (BYOK).

## What's included

| File | What it does | Good for |
|---|---|---|
| `workflows/01-ai-email-triage.json` | Reads unread Gmail, classifies with AI, marks spam, flags human-needed emails, or creates a draft reply | Support inbox triage |
| `workflows/02-lead-qualify-to-sheet-slack.json` | Webhook receives a lead form, AI scores it (hot/warm/cold), appends to Google Sheets, notifies Slack | Lead qualification |
| `workflows/03-url-digest-to-slack.json` | Weekly schedule fetches URLs, extracts text, summarizes with AI, posts a digest to Slack | Monitoring / research digest |

## Requirements

- n8n (cloud or self-hosted)
- OpenAI API key (or swap the OpenAI node for another LLM node)
- Workflow-specific credentials:
  - 01: Gmail OAuth2
  - 02: Google Sheets OAuth2 + Slack
  - 03: Slack (or replace the Slack node with Email/Telegram)

## Import (2 minutes)

1. In n8n, go to **Workflows → Import from File**.
2. Select one of the JSON files from `workflows/`.
3. Open the imported workflow and connect credentials (replace `__REPLACE__` placeholders).
4. For workflow 02, set your Google Sheet ID and make sure the sheet has columns matching the fields (`name,email,company,message,source,score,tier,reason,next_action,summary,receivedAt`).
5. For workflow 03, edit the **"Source URLs (edit me)"** Code node.
6. Run once manually, then activate.

## Customization

- **Change model:** edit the OpenAI node (`gpt-4o-mini` by default for low cost).
- **Change destination:** replace Slack with Email, Telegram, Discord, Notion, Airtable, etc.
- **Change prompt:** the system message in each OpenAI node controls classification/format.
- **No OpenAI:** swap the OpenAI node for the n8n AI Agent / Anthropic / Gemini node; keep the same JSON output contract.

## Notes

- Workflows are inactive by default (`active: false`).
- Credentials are not included; you must connect your own.
- Test with sample data before enabling triggers.
- The AI output is parsed defensively; invalid JSON falls back to a safe default.


## Get it

- Payhip: https://payhip.com/b/gNX21
- GitHub: https://github.com/storbaz/n8n-ai-ops-starter

## License

You may use and modify these workflows in your own projects and client work. Do not resell this pack as-is.
