# Demo 4 — AI Email Drafter

Automatically drafts replies to incoming emails. The workflow monitors Gmail for unread messages, generates a professional reply via LLM, and saves it directly to Gmail Drafts — ready to review and send.

## How it works

```
Gmail Trigger → Build Request → Groq AI → Prepare Draft → Save as Draft → Mark as Read
```

1. **Gmail Trigger** — polls Gmail every minute, fires on unread emails
2. **Build Request** — extracts `From`, `Subject`, `Body`, builds the Groq API payload
3. **Groq AI** — generates a professional reply (body only, no subject line)
4. **Prepare Draft** — extracts the sender's email from `Name <email@example.com>` format, prepends `Re:` to the subject
5. **Save as Draft** — creates the draft in Gmail
6. **Mark as Read** — marks the original email as read

## Configuration

### Credentials
- **Gmail OAuth2** — connect your account in n8n via `Credentials → Gmail OAuth2 API`
- Required scopes: read emails, create drafts, manage labels

### Groq API
In the **Groq AI** node (HTTP Request), replace the Bearer token in the `Authorization` header with your key from [console.groq.com](https://console.groq.com).

### Customizing reply style
System prompt in the **Build Request** node:

```javascript
content: 'You are a professional email assistant. Write a polite, concise, and professional reply...'
```

## Important implementation notes

### Recipient field (Save as Draft)

In n8n's Gmail node (v2.1), the "To" address for draft creation must be passed inside the `options` section — **not** `additionalFields`:

```json
"parameters": {
  "resource": "draft",
  "operation": "create",
  "subject": "={{ $json.draftSubject }}",
  "emailType": "text",
  "message": "={{ $json.reply }}",
  "options": {
    "sendTo": "={{ $json.toEmail }}",
    "threadId": "={{ $json.threadId }}"
  }
}
```

Placing `sendTo` in `additionalFields` results in an empty `To` field — the workflow runs without errors but the recipient is missing.

### Parsing the sender address

Gmail returns `From` as `"Name <email@example.com>"`. The **Prepare Draft** node extracts the clean address:

```javascript
const emailMatch = from.match(/<([^>]+)>/);
const toEmail = emailMatch ? emailMatch[1] : from;
```

### Thread linking

`options.threadId` links the draft to the original thread so the reply appears in the correct conversation.

## Model parameters

| Parameter | Value |
|-----------|-------|
| Model | `llama-3.3-70b-versatile` |
| Temperature | `0.7` |
| Max tokens | `400` |
