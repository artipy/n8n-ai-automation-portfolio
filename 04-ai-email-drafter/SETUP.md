# Setup Guide — Demo 4: AI Email Drafter

## What you will get

The workflow watches for new emails in Gmail. For every unread message it automatically generates a draft reply and saves it to Gmail Drafts. Just review and hit Send.

---

## Step 1. Get a Groq API key

1. Go to [console.groq.com](https://console.groq.com)
2. Go to **API Keys → Create API Key**
3. Copy the key (`gsk_...`)

---

## Step 2. Set up Gmail OAuth2 in n8n

This is the most involved step — you need to create an OAuth2 app in Google Cloud.

### 2.1 Create a Google Cloud project

1. Open [console.cloud.google.com](https://console.cloud.google.com)
2. Click **"Select a project" → "New Project"**
3. Enter a name (e.g. `n8n-gmail`) → **Create**

### 2.2 Enable Gmail API

1. Go to **APIs & Services → Library**
2. Search for **"Gmail API"** → click **Enable**

### 2.3 Create OAuth2 credentials

1. Go to **APIs & Services → Credentials**
2. Click **"+ Create Credentials" → "OAuth client ID"**
3. If prompted, configure the **OAuth consent screen** first:
   - User Type: **External**
   - App name: `n8n`
   - Support email: your email
   - Click **Save and Continue** through all steps
4. Back to OAuth client ID creation:
   - Application type: **Web application**
   - Name: `n8n`
   - Authorized redirect URIs: `http://localhost:5678/rest/oauth2-credential/callback`
5. Click **Create** → copy **Client ID** and **Client Secret**

### 2.4 Add the credential to n8n

1. In n8n go to **Settings → Credentials → New Credential**
2. Select **"Gmail OAuth2 API"**
3. Paste **Client ID** and **Client Secret**
4. Click **"Connect my account"** — a Google authorization window will open
5. Select your Google account and allow access
6. The credential appears as **Connected** → **Save**

---

## Step 3. Import the workflow into n8n

1. Open `http://localhost:5678`
2. Click **"+"** → **"Import from file"**
3. Select `workflow.json` from this folder

---

## Step 4. Attach Gmail credentials to nodes

After import, credentials are not linked automatically:

1. Click the **Gmail Trigger** node → select your `Gmail OAuth2 API` credential
2. Repeat for **Save as Draft** and **Mark as Read** nodes

---

## Step 5. Add the Groq API key

1. Click the **Groq AI** node (HTTP Request)
2. In **Headers** find `Authorization`
3. Replace with `Bearer YOUR_KEY`
4. Save the node

---

## Step 6. Activate the workflow

Toggle **Inactive → Active**. The workflow will poll Gmail every minute.

---

## Step 7. Test

1. Send an email to the connected Gmail address from any other account
2. Wait up to 1 minute
3. Open Gmail → **Drafts** — a reply draft should appear with a filled **To** field

---

## Customization

### Change reply style

Edit `systemPrompt` in the **Build Request** node:

```javascript
const systemPrompt = 'You are a professional email assistant...'
```

Examples:
- Freelance: `You are a freelance developer. Reply professionally, mention availability when relevant.`
- Sales: `You are a sales manager. Be helpful and steer towards a discovery call.`
- Russian language: `You are a professional email assistant. Write polite, concise replies in Russian.`

### Change polling frequency

Click the **Gmail Trigger** node → **Poll Times**:
- `Every Minute` — every minute
- `Every Hour` — once per hour
- `Custom (Cron)` — e.g. `*/5 * * * *` for every 5 minutes

### Filter emails

In the **Gmail Trigger** node under **Filters**:
- **Labels** — process only emails with a specific label
- **Search Query** — Gmail search syntax, e.g. `from:client@example.com` or `subject:invoice`

---

## Critical implementation note

### Why `options` and not `additionalFields`

In n8n's Gmail node (v2.1) for **Draft Create**, the recipient field `sendTo` must be placed inside `options` — not `additionalFields`. The node reads recipients with `getNodeParameter('options', i)`:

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

Using `additionalFields` instead leaves the **To** field empty in the draft — no error is thrown, the recipient is simply ignored.

---

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| Workflow does not trigger | Not activated | Toggle Active |
| **To** field empty in draft | `sendTo` not in `options` | Move `sendTo` and `threadId` into `options` (not `additionalFields`) |
| `401` from Google | OAuth token expired | Reconnect: Settings → Credentials → Reconnect |
| `401` from Groq | Invalid API key | Replace token in the Groq AI node |
| Draft created outside the thread | `threadId` not passed | Check Prepare Draft — `threadId` must come from Build Request |
| Workflow processes old emails | Unread emails on first run | Mark all emails as read before activating |
