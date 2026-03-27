# Setup Guide — Demo 2: AI Lead Qualifier

## What you will get

A Telegram bot for sales teams. Describe a lead in plain text — the bot instantly classifies it as HOT/WARM/COLD, assigns a score from 1 to 10, and recommends the next action.

---

## Step 1. Create a Telegram bot

1. Open Telegram, find **@BotFather**
2. Send `/newbot`
3. Enter a name and username (e.g. `lead_qualifier_bot`)
4. Save the **token**

> Use a separate bot from Demo 1.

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
2. In **Headers** find the `Authorization` header
3. Replace with `Bearer YOUR_KEY`
4. Save the node

---

## Step 6. Activate the workflow

Toggle **Inactive → Active**.

---

## Step 7. Test

Send a lead description to the bot:

```
Logistics company, 200 employees.
Annual automation budget: $30k.
Contact: Director of Operations, ready to meet next week.
Already evaluated competitors but hasn't decided yet.
```

Expected response:

```
🔥 Lead Classification: HOT

📊 Score: 8/10
📝 Analysis: Mid-size company with clear budget...
✅ Next Action: Schedule a discovery call within 48 hours
```

---

## Customization

### Change qualification criteria

Edit the `systemPrompt` in the **Build Request** node. Example — add a `timeline` field:

```javascript
const systemPrompt = 'Return JSON with: classification (HOT/WARM/COLD), emoji, reason, next_action, score (1-10), timeline (estimated deal close in weeks).';
```

Then add it to the **Format Result** node output:

```javascript
`⏱ *Timeline:* ${result.timeline} weeks\n\n` +
```

### Keep temperature low for stable JSON

`temperature: 0.3` is already set low. Do not raise above `0.5` — the model may return invalid JSON at higher values.

---

## How broken JSON is handled

The **Format Result** node handles two edge cases:

1. **Groq wraps JSON in markdown** — ` ```json ... ``` ` is stripped automatically
2. **Invalid JSON** — returns raw text flagged as `UNKNOWN` for manual review

---

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| Bot does not respond | Workflow not activated | Toggle Active |
| No markdown formatting | `parse_mode` not set | Check Telegram Reply → Additional Fields → parse_mode = Markdown |
| JSON parse error in logs | Model returned unexpected format | Check Groq response in n8n Executions |
| Score always 0 | Format Result falls into catch block | Lower temperature to 0.2 |
