# Demo 1 — AI Customer Support Bot

LLM-powered Telegram support bot. Accepts user messages and responds as a professional support agent.

## How it works

```
Telegram Trigger → Build Request → Groq AI → Telegram Reply
```

1. **Telegram Trigger** — listens for incoming messages to the bot
2. **Build Request** — extracts message text and `chat_id`, builds the API payload with a system prompt
3. **Groq AI** — sends the request to `llama-3.3-70b-versatile`, receives the response
4. **Telegram Reply** — sends the reply back to the chat

## Configuration

### Credentials
- **Telegram Bot** — create a bot via @BotFather, add the token to n8n (`Credentials → Telegram API`)

### Groq API
In the **Groq AI** node (HTTP Request), replace the Bearer token in the `Authorization` header with your key from [console.groq.com](https://console.groq.com).

### Customizing the bot
Bot behavior is controlled by the `system` prompt in the **Build Request** node:

```javascript
content: 'You are a helpful customer support assistant. Be friendly, concise, and professional.'
```

Replace with your own business context: topic, tone, and constraints.

## Model parameters

| Parameter | Value |
|-----------|-------|
| Model | `llama-3.3-70b-versatile` |
| Temperature | `0.7` |
| Max tokens | `500` |
