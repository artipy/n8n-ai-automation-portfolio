# Demo 3 — AI Content Repurposer

Telegram bot for content marketing. Send any text or idea — get three platform-ready posts: LinkedIn, Twitter/X, and Telegram channel.

## How it works

```
Telegram Trigger → Build Request → Groq AI → Format Result → Telegram Reply
```

1. **Telegram Trigger** — receives the source text or idea
2. **Build Request** — builds the request instructing the model to return a JSON with three platform posts
3. **Groq AI** — generates three post variants
4. **Format Result** — parses JSON and assembles a single formatted message with dividers
5. **Telegram Reply** — sends the result (with `parse_mode: Markdown`)

## Example

Send to the bot:
```
We launched a free n8n automation course for small businesses
```

Bot returns three ready-to-post pieces:

**LinkedIn** — professional post, 150-200 words with hashtags
**Twitter/X** — up to 280 characters, 2-3 hashtags
**Telegram** — casual tone, no hashtags, 100-150 words

## Configuration

### Credentials
- **Telegram Bot** — create via @BotFather, add to n8n

### Groq API
In the **Groq AI** node, replace the Bearer token with your key from [console.groq.com](https://console.groq.com).

### Adding more platforms
Extend the system prompt in **Build Request** and add the new platform to **Format Result**:

```json
{
  "linkedin": "...",
  "twitter": "...",
  "telegram": "...",
  "instagram": "..."
}
```

### Error handling
The **Format Result** node strips Groq markdown wrappers and returns raw text with an error flag if JSON parsing fails.

## Model parameters

| Parameter | Value |
|-----------|-------|
| Model | `llama-3.3-70b-versatile` |
| Temperature | `0.8` (high — for creative writing) |
| Max tokens | `1000` |
