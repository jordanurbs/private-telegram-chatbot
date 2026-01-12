# Telegram Voice + Text Conversational Bot (n8n)

This repo contains a sanitized n8n workflow JSON for a Telegram bot that:
- Accepts **text messages** and responds conversationally
- Accepts **voice/audio messages**, transcribes them with **Deepgram** (optional), then responds
- Restricts usage via an **allowlist** of Telegram usernames
- Maintains short-term conversation context using an n8n **Memory** node (per chat)

## Contents
- `telegram-voice-text-bot.sanitized.json` (the workflow export you import into n8n)

## How It Works (High Level)
1. **Telegram Trigger** receives incoming messages
2. **Auth + Routing**:
   - Detects input type (voice/audio vs text)
   - Checks if sender is allowed (username allowlist)
   - Routes to one of: `process_voice`, `process_text`, `auth_denied`, `auth_granted`, `invalid_input`
3. **Voice path**:
   - Validate Telegram `file_id`
   - Download voice file from Telegram
   - Send audio binary to Deepgram for transcription
   - Extract transcript text
4. **Text path**:
   - Use message text directly
5. **AI Agent**:
   - Adds memory context (per `chatId`)
   - Sends prompt to the configured chat model
6. **Telegram Send**:
   - Formats and sends the response back to the user

## Requirements
- A running **n8n** instance (cloud or self-hosted)
- **Telegram Bot Token** (via BotFather)
- Optional (for voice transcription): **Deepgram API Key**
- A Venice LLM provider credential configured in n8n (matching the workflow’s **Chat Model** node)

## Setup
### 1) Import the workflow
1. In n8n, go to **Workflows → Import from File** 
2. Import `telegram-voice-text-bot.sanitized.json`

### 2) Create credentials in n8n
#### Telegram
1. Create a **Telegram** credential
2. Paste your BotFather token
3. In the workflow, select this credential in:
   - **Telegram Trigger**
   - **Auth Granted / Auth Denied / Invalid Input / Send Response**
   - **Get Voice File**

#### Deepgram (optional, voice transcription)
1. Create an **HTTP Header Auth** credential for Deepgram (You'll need a Deepgram API key)
2. Configure the header so the workflow can authenticate requests to Deepgram (use `Authorization` for Name and the Value should be your key)
3. Assign that credential to the **Deepgram Transcribe** node

#### Venice provider
1. Create an OpenAI credential
2. Paste in your Venice API key and Venice's Base URL: https://api.venice.ai/api/v1
3. Make sure this credential is selected in the **Chat Model** node

### 3) Configure allowlist
In the **Auth + Routing** node, replace:
```js
const allowedUsernames = ['<TELEGRAM_USERNAME_1>', '<TELEGRAM_USERNAME_2>'];
```

### 3) Configure allowlist
In the **Auth + Routing** node, replace:
```js
const allowedUsernames = ['<TELEGRAM_USERNAME_1>', '<TELEGRAM_USERNAME_2>'];
```
with the Telegram usernames you want to authorize.

Notes:
- Usernames are case-sensitive as returned by Telegram.
- If a user has no username set, they will not match (consider switching to numeric Telegram user IDs if needed).
  
### 4) Activate and test
1. Click Activate in n8n
2. In Telegram, send your bot:
  - A text message (authorized user) → should respond
  - A voice message (authorized user) → should transcribe + respond (if Deepgram configured)

### Configuration Notes
- Memory: The workflow uses chatId as the session key, so each Telegram chat maintains separate conversational context.
- Telegram message length limit: The workflow truncates long responses to ~4000 characters to stay under Telegram’s 4096 limit.
- Conversation history storage: The workflow includes a placeholder node (Update Conversation History) that does not persist data. Add a DB node (Postgres/Redis/Notion/etc.) if you want long-term memory.
