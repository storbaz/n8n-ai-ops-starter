# n8n AI Ops Starter Pack (5 workflows)

Five ready-to-import n8n workflows for common small-business ops. No SaaS, no monthly fee from this pack: you bring your own API keys (BYOK).

## What's included

| File | What it does | Good for |
|---|---|---|
| `workflows/01-ai-email-triage.json` | Reads unread Gmail, classifies with AI, marks spam, flags human-needed emails, or creates a draft reply | Support inbox triage |
| `workflows/02-lead-qualify-to-sheet-slack.json` | Webhook receives a lead form, AI scores it (hot/warm/cold), appends to Google Sheets, notifies Slack | Lead qualification |
| `workflows/03-url-digest-to-slack.json` | Weekly schedule fetches URLs, extracts text, summarizes with AI, posts a digest to Slack | Monitoring / research digest |
| `workflows/04-contact-form-auto-reply.json` | Webhook receives a contact form, AI drafts an auto-reply, logs to Sheets, sends reply via Gmail | Contact form response |
| `workflows/05-sheet-row-followup-draft.json` | New Google Sheets row triggers an AI-personalized follow-up draft in Gmail | Lead follow-up |

## Requirements

- n8n (cloud or self-hosted)
- OpenAI API key (or swap the OpenAI node for another LLM node)
- Workflow-specific credentials:
  - 01: Gmail OAuth2
  - 02: Google Sheets OAuth2 + Slack
  - 03: Slack (or replace the Slack node with Email/Telegram)
  - 04: Google Sheets OAuth2 + Gmail OAuth2
  - 05: Google Sheets Trigger OAuth2 + Gmail OAuth2

## Import (2 minutes)

1. In n8n, go to **Workflows → Import from File**.
2. Select one of the JSON files from `workflows/`.
3. Open the imported workflow and connect credentials (replace `__REPLACE__` placeholders).
4. For workflow 02, set your Google Sheet ID and make sure the sheet has columns matching the fields (`name,email,company,message,source,score,tier,reason,next_action,summary,receivedAt`).
5. For workflow 03, edit the **"Source URLs (edit me)"** Code node.
6. For workflow 04, set your Sheet ID and make sure the sheet has columns (`name,email,message,subject,reply,internal_note,should_notify,receivedAt`).
7. For workflow 05, set your Sheet ID/tab and make sure rows include at least `email` (and ideally `name`).
8. Run once manually, then activate.

## Customization

- **Change model:** edit the OpenAI node (`gpt-4o-mini` by default for low cost).
- **Change destination:** replace Slack with Email, Telegram, Discord, Notion, Airtable, etc.
- **Change prompt:** the system message in each OpenAI node controls classification/format.
- **Use Gemini/Claude instead of OpenAI:** replace the OpenAI node with the corresponding n8n AI/LLM node and keep the same prompt + JSON output contract. The Code nodes after the AI step already parse JSON defensively.

## Troubleshooting

- **No output / bad JSON:** open the AI node execution and confirm it returned JSON; lower temperature or keep `jsonOutput` enabled.
- **Webhook not receiving data:** use the test webhook URL in n8n, then switch to production URL when activating.
- **Gmail/Sheets auth errors:** reconnect credentials and confirm the selected Google account has access.
- **Wrong sheet columns:** column names must match the mapped fields (or change mapping to manual).
- **Duplicate runs:** keep polling/trigger intervals sensible and test with one sample row/email first.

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
