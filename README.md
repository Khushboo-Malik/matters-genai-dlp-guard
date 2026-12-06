# GenAI Prompt & Agent Tool-Call DLP Redaction Inspector (Concept for Matters.AI)

> I read about Matters.AI's recent raise and focus on AI-native data security, and having built an internal AI agent platform used by a risk team, I saw firsthand how easily PAN numbers, API keys, or ledger rows slip into LLM prompts and agent tool calls. So I built a small live-redaction inspector on sample events showing exact entity detection and allow/redact/block verdicts. Would love to hear what you think!

**Unofficial concept by Khushboo Malik** — runs entirely on hard-coded sample data in plain HTML/CSS/JS.

## What it shows
- **Inline PII redaction**: swaps Indian identity numbers (PAN, Aadhaar, phone) with placeholders so users keep working safely without leaking sensitive data.
- **Hard-block on live credentials**: blocks production Stripe/API keys pasted into coding assistants immediately.
- **Agent tool-call governance**: gates outbound AI agent `send_email()` calls carrying bank account/IFSC details to external domains.
