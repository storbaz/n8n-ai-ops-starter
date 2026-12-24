# n8n AI Ops Starter Pack

Five n8n workflows for common small-business ops: email triage, lead qualification, follow-ups, and AI digests. **BYOK** — bring your own OpenAI key. No subscription, no SaaS.

## What's in the full pack

| Workflow | What it does | |
|---|---|---|
| AI Email Triage & Draft Reply | Classifies unread Gmail, labels spam, flags messages that need a human, and drafts replies | 🔒 Full pack only |
| Lead Form → AI Qualification → Sheet + Slack | Scores inbound leads (hot/warm/cold), logs them to Google Sheets, posts a Slack alert | 🔒 Full pack only |
| URL/RSS → AI Summary Digest → Slack | Fetches URLs on a schedule, summarizes with AI, sends a weekly digest to Slack | ✅ Free in this repo |
| Contact Form → AI Auto-Reply + Log to Sheets | Replies to contact-form submissions with an AI-drafted, friendly response and logs them | 🔒 Full pack only |
| New Sheet Row → AI Personalized Follow-up Draft | Watches a leads sheet and drafts a personalized follow-up email for each new row | 🔒 Full pack only |

## Try it free

`workflows/03-url-digest-to-slack.json` in this repo is fully functional — import it into n8n and try it at no cost.

## Get the full pack (all 5 workflows)

👉 **https://payhip.com/b/gNX21** — $10, one-time payment, no subscription.

## Requirements

- n8n (cloud or self-hosted)
- OpenAI API key (or swap the OpenAI node for another LLM node)
- Credentials: Slack (needed for the free workflow); Gmail OAuth2, Google Sheets OAuth2/Trigger are needed for the other workflows in the full pack

## Import (2 minutes)

1. In n8n, go to **Workflows → Import from File**.
2. Select `workflows/03-url-digest-to-slack.json`.
3. Open the imported workflow and connect your Slack credentials (replace `__REPLACE__` placeholders).
4. Edit the **"Source URLs (edit me)"** Code node with your own URLs.
5. Run once manually, then activate.

## Customization

- **Change model:** edit the OpenAI node (`gpt-6-luna` by default for low cost; keep the temperature option unset, this model rejects it).
- **Change destination:** replace Slack with Email, Telegram, Discord, Notion, Airtable, etc.
- **Change prompt:** the system message in the OpenAI node controls the summary format.
- **No OpenAI:** swap the OpenAI node for the n8n AI Agent / Anthropic / Gemini node; keep the same JSON output contract.

## Notes

- The workflow is inactive by default (`active: false`).
- Credentials are not included; you must connect your own.
- Test with sample data before enabling the trigger.

## Get it

- Full pack (5 workflows) on Payhip: https://payhip.com/b/gNX21
- Free preview workflow: this repo

## License

You may use and modify the free workflow in this repo in your own projects and client work. The full pack (Payhip) has its own license — do not resell it as-is.
