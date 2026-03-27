# Setup Guide — Demo 1: AI Customer Support Bot

## What you will get

A Telegram bot that replies to user messages as an AI support agent. User sends a question — bot responds within seconds.

---

## Step 1. Create a Telegram bot

1. Open Telegram, find **@BotFather**
2. Send `/newbot`
3. Enter a display name (e.g. `My Support Bot`)
4. Enter a username (e.g. `my_support_demo_bot`) — must end with `bot`
5. BotFather will send a **token** like `7123456789:AAF...` — save it

---

## Step 2. Get a Groq API key

1. Go to [console.groq.com](https://console.groq.com)
2. Sign up / log in
3. Go to **API Keys → Create API Key**
4. Copy the key (`gsk_...`)

---

## Step 3. Import the workflow into n8n

1. Open n8n at `http://localhost:5678`
2. Click **"+"** → **"Import from file"**
3. Select `workflow.json` from this folder

---

## Step 4. Connect Telegram credentials

1. Click the **Telegram Trigger** node
2. In the **Credential** field click **"Create new credential"**
3. Paste the bot token → **Save**
4. Open the **Telegram Reply** node → select the same credential

---

## Step 5. Add the Groq API key

1. Click the **Groq AI** node (HTTP Request)
2. Go to the **Headers** section
3. Find the `Authorization` header
4. Replace the value with: `Bearer YOUR_KEY_HERE`
5. Save the node

---

## Step 6. Activate the workflow

Toggle **Inactive → Active** in the top right corner.

---

## Step 7. Test

1. Find your bot in Telegram by username
2. Press **Start** or send any message
3. The bot should respond within 3-5 seconds

---

## Customization

### Change the reply style

Open the **Build Request** node and edit the `content` field:

```javascript
content: 'You are a helpful customer support assistant. Be friendly, concise, and professional.'
```

Examples:
- E-commerce: `You are a support agent for an online store. Help with orders, returns, and delivery questions.`
- SaaS: `You are a technical support specialist. Provide clear troubleshooting steps.`
- Healthcare: `You are a clinic assistant. Answer general questions about services. Never give medical advice.`

### Change the model

In the **Build Request** node, update the `model` field:

```javascript
model: 'llama-3.3-70b-versatile'  // current — fast and capable
model: 'mixtral-8x7b-32768'       // larger context window alternative
```

---

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| Bot does not respond | Workflow not activated | Toggle Active |
| `401 Unauthorized` from Groq | Invalid API key | Check the key in the Groq AI node |
| `Forbidden` from Telegram | Invalid bot token | Recreate the credential |
| Bot only replies to the first message | Webhook not registered | Deactivate and re-activate the workflow |
