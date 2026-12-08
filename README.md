# Multilingual Client Intake with AI Pre-Call Summary · n8n

**Tally brief in Ukrainian, English or Polish → one client record → AI pre-call summary → owner approves by e-mail → booking link in the client's language → Cal.com booking lands in the same record.**

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![Tally](https://img.shields.io/badge/Tally-forms-1F2A33)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?logo=googlegemini&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-EA4335?logo=gmail&logoColor=white)
![Cal.com](https://img.shields.io/badge/Cal.com-booking-1F2A33)
![Telegram](https://img.shields.io/badge/Telegram-26A5E4?logo=telegram&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-1F2A33)

This is the intake flow Procesto runs for its own clients, published as a free template you can import and adapt.

## The problem

Briefs arrive in several languages, the booking lives in a calendar and the reply goes out from the inbox. Before every call someone has to collect the answers, read all of them and decide what to send. Without control, an AI summary could reach a client before anyone has checked it.

## What the workflows do

![Flow](docs/flow.png)

**01 · Multilingual brief → approved pre-call summary** (`workflows/01-multilingual-brief-approval.json`)

1. Tally posts each submission to a webhook. A hidden `lang` field tells the workflow which language was used.
2. Answers are mapped to stable keys (`name`, `email`, `company`, ...) using the question labels for each language in **Settings**. No Code node is needed.
3. Briefs without consent or e-mail are skipped. Others are **upserted by e-mail** in an n8n Data table.
4. Google Gemini drafts a short pre-call summary from the facts in the brief.
5. The owner gets one e-mail with the answers, the summary and **Approve / Decline** buttons. Nothing reaches the client before that.
6. Approved: the client gets the booking link in their language. Declined, or no answer within 2 days: status `needs_review`.
7. A Cal.com booking with the same e-mail marks the record `call_booked`.
8. Every night, briefs older than the retention period (90 days by default) are deleted.

**02 · Error monitor with muted repeats and weekly digest** (`workflows/02-error-monitor.json`)

Set it as the *Error workflow* of workflow 01 (and any other workflow):

1. A failure is reduced to workflow, failed node, message and execution link.
2. The first occurrence sends a Telegram alert. The same error within 60 minutes is only logged.
3. Every Monday a digest counts errors per workflow for the last 7 days. No errors, no message.
4. Log entries older than 30 days are deleted.

Each workflow carries a setup note and short notes on every section of the canvas.

## Stack

n8n · Tally · n8n Data Tables · Google Gemini · Gmail · Cal.com · Telegram Bot API

## Setup

1. Import both JSON files into n8n (*Workflows → Import from file*).
2. Create two Data tables with the columns from [`docs/data-schema.md`](docs/data-schema.md) and select them in the Data table nodes.
3. Connect credentials: Gmail, Google Gemini, Cal.com, Telegram.
4. In workflow 01, fill in **Settings**: your e-mail, booking link, signature, question labels and reply texts for each language.
5. In workflow 02, enter your Telegram chat ID in **Alert settings** and **Digest settings**.
6. In Tally, add a hidden field `lang` (`uk`, `en` or `pl`) and point the form webhook to the production URL of **Receive Tally brief**.
7. Run **Test with sample brief** in workflow 01 and **Test with sample error** twice in workflow 02 (the second run should be muted).
8. Publish workflow 02, then set it as the *Error workflow* in the settings of workflow 01, and publish workflow 01.

Every value removed before publishing is listed in [`.env.example`](.env.example).

## Customization

- Add a language: one block in `labels` and one in `replies` in **Settings**.
- Swap Gemini for another chat model.
- Change the retention period in **Retention settings**, the dedupe window and digest period in the monitor's settings nodes.
- Replace Telegram with Slack or e-mail in workflow 02.

## Notes

- The model only summarises facts from the brief. A person approves every message that goes to a client.
- If a step after saving fails, the brief stays saved with status `new`, and the error monitor reports it.
- n8n runs error workflows only for production executions.
- In Procesto's own setup the same flow also keeps a copy of each brief in Google Sheets and sends out-of-focus requests to a separate branch.
- No client data is included in this repository.

## License

MIT, see [LICENSE](LICENSE). Use and adapt the workflows freely.

## Want this for your team?

Procesto designs and runs automations like this for small and mid-sized businesses in the EU.
→ [Fill in a short brief](https://tally.so/r/e5aaG0?utm_source=github&utm_medium=repo&utm_campaign=portfolio&utm_content=client-intake-sync) · [Full case study](https://super-kettle-5ea.notion.site/41f396519ffa816e94e8f84fec15ba47) · [procesto.eu](https://procesto.eu)
