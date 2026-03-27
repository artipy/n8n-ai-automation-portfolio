# n8n AI Automation — Portfolio

A collection of production-ready n8n workflow automations with AI (LLM) integrations.
Built with n8n, Groq API (LLaMA 3.3 70B), Python, and Gmail/Telegram APIs.

---

## Demos

### 01. AI Customer Support Bot
Telegram bot that handles customer support messages using LLM. Responds automatically to any incoming message with a professional, context-aware reply.

**Stack:** n8n, Telegram Bot API, Groq API (LLaMA 3.3 70B)
**Trigger:** Telegram message
**[View workflow](./01-ai-support-bot/workflow.json) · [Setup guide](./01-ai-support-bot/SETUP.md)**

---

### 02. AI Lead Qualifier
Telegram bot for sales teams. Send a lead description — get instant HOT/WARM/COLD classification with a score (1-10) and recommended next action.

**Stack:** n8n, Telegram Bot API, Groq API (LLaMA 3.3 70B)
**Trigger:** Telegram message
**[View workflow](./02-lead-qualifier/workflow.json) · [Setup guide](./02-lead-qualifier/SETUP.md)**

---

### 03. AI Content Repurposer
Telegram bot that converts any text or idea into 3 platform-ready posts: LinkedIn (professional), Twitter/X (punchy, 280 chars), and Telegram (casual).

**Stack:** n8n, Telegram Bot API, Groq API (LLaMA 3.3 70B)
**Trigger:** Telegram message
**[View workflow](./03-content-repurposer/workflow.json) · [Setup guide](./03-content-repurposer/SETUP.md)**

---

### 04. AI Email Drafter
Monitors Gmail for unread emails and automatically generates a professional reply draft saved directly to Gmail Drafts. Review and send with one click.

**Stack:** n8n, Gmail API (OAuth2), Groq API (LLaMA 3.3 70B)
**Trigger:** Gmail polling (every minute)
**[View workflow](./04-ai-email-drafter/workflow.json) · [Setup guide](./04-ai-email-drafter/SETUP.md)**

---

## How to use

1. Import any `workflow.json` into your n8n instance via **+ → Import from file**
2. Follow the `SETUP.md` in each folder for credentials and configuration
3. Activate the workflow and test

## Stack

- **[n8n](https://n8n.io)** — workflow automation platform
- **[Groq API](https://console.groq.com)** — free-tier LLM inference (LLaMA 3.3 70B)
- **Gmail OAuth2** — for email automation
- **Telegram Bot API** — for bot-based workflows

---

> Available for custom automation projects on [Fiverr](https://www.fiverr.com)
