# Customer Support Agent — n8n Workflow

An n8n workflow that ingests support emails via Gmail, classifies them, looks up
business/customer context in Supabase and MongoDB, drafts a reply with an AI agent,
routes high-risk cases through Slack for human approval, and sends the final reply.

## Before importing into your n8n instance

This export has been redacted for sharing. You'll need to fix these placeholders:

- **Credentials**: reconnect Gmail, Supabase, Slack, Google Gemini, and MongoDB —
  every `credentials` block has an `ID` placeholder like `YOUR_GMAIL_CREDENTIAL_ID`.
- **Webhook IDs**: nodes tagged `REGENERATE_ON_IMPORT_*` (the Gmail nodes and the two
  Slack "send and wait for response" nodes) need fresh webhook IDs. n8n normally
  regenerates these automatically when you re-save the node in the editor — just open
  and re-save each flagged node after import.
- **Slack channel**: replace `your-support-channel` / `YOUR_SLACK_CHANNEL_ID` with your
  actual approvals channel.
- **Business name**: the AI agent's system prompt was written for a specific client and
  has been genericized to `YourStoreName` — restore or template it as needed.

## Note on the original export

Credential blocks in n8n exports only ever contain an internal reference ID and a
display name — never the actual secret material, which stays encrypted in the n8n
instance. So this workflow was safe to version-control even before redaction; the
changes above are mainly to strip client-specific and instance-specific identifiers.
