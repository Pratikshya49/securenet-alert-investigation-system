# SecureNet Alert Investigation System

An n8n multi-agent cybersecurity investigation workflow (`SecureNet Alert Investigation System`) that ingests a security alert ID via chat, correlates logs and user/asset context, assesses risk and severity against company escalation rules, routes critical or incomplete cases for human-in-the-loop SOC analyst review via Gmail, and logs outcomes to Google Sheets.

## Repository Structure

```text
securenet-alert-investigation-system-workflow/
│
├── workflows/
│   └── SecureNet_Alert_Investigation_System.json
│
├── screenshots/
│   ├── workflow-overview.png      # (add your workflow overview screenshot)
│   └── workflow-execution.png     # (add your workflow execution screenshot)
│
├── README.md
└── .gitignore
```

## Workflow Architecture

1. **Trigger & Dataset Loading**
   - **When chat message received**: Accepts an alert investigation prompt (e.g. `Investigate A004` or `Investigate A099`).
   - **Load Alert Dataset**, **Load Logs Dataset**, & **Load Reference Data**: Resolves the alert record (`A001`–`A012`, `A099`), matching log entries, and user/asset reference metadata.
2. **Multi-Agent Investigation Pipeline** *(powered by OpenRouter `openai/gpt-4o-mini` + Structured Output Parsers)*
   - **Alert Classifier Agent**: Confirms the alert type, writes a neutral summary, and lists required evidence categories.
   - **Evidence Correlator Agent**: Reconstructs a chronological timeline from the logs and evaluates `evidence_completeness` (`complete`, `partial`, or `missing`).
   - **Context Enricher Agent**: Checks user working hours, role consistency, asset sensitivity, and any recorded business explanation.
   - **Risk and Severity Assessor Agent**: Assigns severity (`Low`, `Medium`, `High`, or `Critical`), applies SecureNet company escalation rules, and outputs confidence (`low`, `medium`, `high`).
   - **Report Writer Agent**: Compiles the structured investigation record and a plain-English summary.
3. **Escalation & Human-in-the-Loop SOC Review**
   - **Escalation Router**: Routes `High`/`Critical` alerts or cases with non-`complete` evidence to **Requires Human Review**; all other cases go to **Logged for Monitoring** and **Append row in sheet**.
   - **Critical Severity Check**: `Critical` alerts immediately trigger **Notify Incident Response Team** via Gmail; other review-required alerts go to **Analyst Review Request** (Gmail `sendAndWait` custom form with `Approve`, `Decline`, or `Escalate`).
   - **Analyst Decision Router1**:
     - `Approve` → **Action: Escalated to Incident Response** → **Notify Incident Response Team**
     - `Decline` → **Action: Closed as False Positive** → **Append row in sheet1**
     - `Escalate` → **Action: Sent to Tier-2 Senior Review** → **Notify Senior SOC Lead**
4. **Master Audit Logging**
   - **Append row in sheet2**: Records `alert_id`, `timestamp`, `severity`, `ai_summary`, `final_outcome`, `reviewer`, and `execution_id` to the `Alert_History_Master` tab in the `SecureNet SOC Audit Log` Google Sheet.

## Prerequisites & Setup

1. Import `workflows/SecureNet_Alert_Investigation_System.json` into your n8n instance.
2. Configure the required credentials in n8n:
   - **OpenRouter API** (`openRouterApi`) for the five investigation agents
   - **Gmail OAuth2** (`gmailOAuth2`) for `Analyst Review Request`, `Notify Incident Response Team`, and `Notify Senior SOC Lead`
   - **Google Sheets OAuth2** (`googleSheetsOAuth2Api`) for logging to `SecureNet SOC Audit Log`
3. Update the recipient email addresses (`sendTo`) in the Gmail nodes and the Google Sheet `documentId` in the Google Sheets nodes to match your environment.
4. Trigger the workflow from the n8n Chat interface with an alert ID such as `Investigate A004` or `Investigate A099`.

## Screenshots

Add `workflow-overview.png` and `workflow-execution.png` to the `screenshots/` directory to document your n8n canvas and execution runs.
