npx n8n
```
Or use [n8n Cloud](https://n8n.io) (free tier available)

### 2. Import a workflow
- Open n8n → click **Import from File**
- Select any `.json` from the `workflows/` folder
- Configure your credentials (API keys)
- Hit **Execute**

---

## 🔧 Credentials You'll Need

| Service | How to Get Free Access |
|---|---|
| Hugging Face | Free at [huggingface.co](https://huggingface.co) → Settings → Access Tokens |
| Telegram Bot | Message [@BotFather](https://t.me/botfather) on Telegram |
| Notion API | [notion.so/my-integrations](https://www.notion.so/my-integrations) |
| OpenAI / Claude | [platform.openai.com](https://platform.openai.com) or [console.anthropic.com](https://console.anthropic.com) |

---

## 📌 Workflow Descriptions

### 1. AI Image → Telegram Bot
**Use case:** Type a prompt into Telegram, get an AI-generated image back in seconds.

**Flow:**
```
Telegram Trigger → Format Prompt → Hugging Face API (FLUX.1) → Send Image to Telegram
```
**Why it's useful:** Instant AI image generation from your phone without any UI.

---

### 2. RSS → AI Summary → Notion
**Use case:** Stay updated on AI news — automatically summarized and saved to your knowledge base.

**Flow:**
```
Schedule (every 6h) → RSS Feed → Filter New Items → Claude API (summarize) → Notion Database
```
**Why it's useful:** Zero-effort AI research digest, organized in Notion.

---

### 3. Google Sheets → Bulk Image Generation
**Use case:** Have a list of 50 product descriptions? Auto-generate images for all of them.

**Flow:**
```
Google Sheets (read rows) → Loop → Hugging Face API → Write image URL back to Sheet
```
**Why it's useful:** Batch AI image generation for e-commerce, marketing, or content.

---

### 4. Webhook Image Pipeline
**Use case:** Call from any app or website → generate image → get URL back.

**Flow:**
```
Webhook (POST with prompt) → Hugging Face API → Respond with image URL
