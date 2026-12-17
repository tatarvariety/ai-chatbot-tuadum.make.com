# AI Chatbot Tuadum (Make.com)

> 🔒 **Confidentiality & Ownership Notice**  
> This workflow and project documentation were created by **Teerawat Kaewpinij**. Sensitive credentials, API tokens, private webhook endpoints, and internal account identifiers are omitted or replaced with placeholders for security.

Automated LINE group chatbot built on **Make.com**, integrating **Webhook**, **Google Gemini (`gemini-3.6-flash`)**, and **LINE Messaging Reply API**.

## How It Works
1. **Webhook Trigger (`gateway:CustomWebHook`):** Receives incoming event payloads from a LINE group chat[cite: 3].
2. **Mention & Text Filter (`Check Mention`):** Checks that the message type is `text` and contains `Ai.Tuadum`[cite: 3].
3. **AI Response Generation (`gemini-ai:createACompletionGeminiPro`):** Strips `@mention` tags (with a fallback prompt if empty) and generates a reply using `gemini-3.6-flash` and the configured system instruction[cite: 3].
4. **LINE Reply (`http:MakeRequest`):** Sends the generated response back to LINE via `https://api.line.me/v2/bot/message/reply` using `replyToken` and `Bearer YOUR_LINE_CHANNEL_ACCESS_TOKEN`[cite: 3].

## Setup & Sanitization Notes
- Replace `YOUR_LINE_CHANNEL_ACCESS_TOKEN` in the HTTP module header (`Authorization`) with your own LINE Channel Access Token before running the scenario[cite: 3].
- Reconnect your own Make.com connections (`Webhook` and `Gemini AI`) after importing the `.blueprint.json` file[cite: 3].
