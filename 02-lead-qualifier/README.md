# Demo 2 — AI Lead Qualifier

Telegram bot for sales teams. Accepts a lead description and returns a HOT/WARM/COLD classification with a score and recommended next action.

## How it works

```
Telegram Trigger → Build Request → Groq AI → Format Result → Telegram Reply
```

1. **Telegram Trigger** — receives a lead description as plain text
2. **Build Request** — builds the request with a system prompt instructing the model to return a classification JSON
3. **Groq AI** — analyzes the lead and returns structured JSON
4. **Format Result** — parses JSON, formats a readable message with emojis and markdown
5. **Telegram Reply** — sends the result (with `parse_mode: Markdown`)

## Example

Send to the bot:
```
Company: logistics firm, 200 employees
Budget: $30k/year for automation
Contact: COO, decision maker
Timeline: wants to start next month
```

Bot returns:
```
🔥 Lead Classification: HOT

📊 Score: 9/10
📝 Analysis: High budget, urgent timeline, decision-maker contact...
✅ Next Action: Schedule demo call within 24 hours
```

## Configuration

### Credentials
- **Telegram Bot** — create a separate bot via @BotFather

### Groq API
In the **Groq AI** node, replace the Bearer token with your key.

### Customizing qualification criteria
The system prompt in **Build Request** defines the classification logic. Default response fields:

| Field | Description |
|-------|-------------|
| `classification` | HOT / WARM / COLD |
| `emoji` | visual indicator |
| `reason` | 1-2 sentence explanation |
| `next_action` | recommended next step |
| `score` | lead score from 1 to 10 |

### Error handling
The **Format Result** node automatically strips markdown code blocks that Groq sometimes wraps around JSON responses before parsing.

## Model parameters

| Parameter | Value |
|-----------|-------|
| Model | `llama-3.3-70b-versatile` |
| Temperature | `0.3` (low — for stable JSON output) |
| Max tokens | `300` |
