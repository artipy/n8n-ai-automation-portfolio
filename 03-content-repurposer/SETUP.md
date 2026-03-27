# Setup Guide — Demo 3: AI Content Repurposer

## What you will get

A Telegram bot for content marketing. Send a text or idea — receive three ready-to-post pieces: LinkedIn, Twitter/X, and a Telegram channel post, each adapted for the platform's format and audience.

---

## Step 1. Create a Telegram bot

1. Open Telegram, find **@BotFather**
2. Send `/newbot`
3. Enter a name (e.g. `Content Repurposer Bot`) and a username
4. Save the **token**

---

## Step 2. Get a Groq API key

1. Go to [console.groq.com](https://console.groq.com)
2. Go to **API Keys → Create API Key**
3. Copy the key (`gsk_...`)

---

## Step 3. Import the workflow into n8n

1. Open `http://localhost:5678`
2. Click **"+"** → **"Import from file"**
3. Select `workflow.json` from this folder

---

## Step 4. Connect Telegram credentials

1. Click the **Telegram Trigger** node → **"Create new credential"**
2. Paste the token → **Save**
3. Open the **Telegram Reply** node → select the same credential

---

## Step 5. Add the Groq API key

1. Click the **Groq AI** node
2. In **Headers** find `Authorization`
3. Replace with `Bearer YOUR_KEY`
4. Save the node

---

## Step 6. Activate the workflow

Toggle **Inactive → Active**.

---

## Step 7. Test

Send to the bot:

```
We just launched an AI automation tool for small businesses
```

You will receive:

```
🔄 Content Repurposed for 3 Platforms

💼 LinkedIn
Excited to announce... [professional post with hashtags]

━━━━━━━━━━━━━━━━━━━━

🐦 Twitter / X
Just launched... [short tweet]

━━━━━━━━━━━━━━━━━━━━

✈️ Telegram Channel
Hey everyone... [casual post]
```

---

## Customization

### Add new platforms

Update the `systemPrompt` in **Build Request**:

```javascript
const systemPrompt = 'Return JSON with: linkedin, twitter, telegram, instagram (casual, 5-7 sentences, emojis welcome).';
```

Then add to the output in **Format Result**:

```javascript
`📸 *Instagram*\n${result.instagram}\n\n` +
```

### Set the output language

Add to the system prompt:

```javascript
'Respond in Russian. ...'
// or
'Use the same language as the input text. ...'
```

### Enforce Twitter character limit

```javascript
'twitter: STRICT LIMIT 280 characters including spaces and hashtags. Count carefully.'
```

---

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| Bot does not respond | Workflow not activated | Toggle Active |
| Markdown not rendered | No `parse_mode` set | Check Telegram Reply → Additional Fields → parse_mode = Markdown |
| Groq returns non-JSON | Temperature too high | Try lowering to `0.6` |
| Twitter post too long | Model ignores the limit | Add `STRICT LIMIT` to the prompt |
