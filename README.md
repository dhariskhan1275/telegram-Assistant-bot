# Telegram Bot Automation Workflow 🤖

## 🌟 Overview

This automation workflow powers a Telegram bot that handles **text** and **voice messages**, integrates with an **AI agent** (using OpenAI's GPT-4.1-mini) for smart responses, and fetches tasks from **Google Tasks** when requested. The bot maintains conversation context for seamless interactions. 🚀

---

## 🛠️ Workflow Components

### 1. Telegram Trigger 📬

- **Purpose**: Captures incoming Telegram messages (text or voice).
- **Credentials**: `Telegram account 3` 🔑
- **Config**: Listens for `message` updates.

### 2. Switch 🔀

- **Purpose**: Routes messages based on type (text or voice).
- **Rules**:
  - 📝 Text: If `message.text` exists, go to the text branch.
  - 🎙️ Voice: If `message.voice.file_id` exists, go to the voice branch.

### 3. Text Processing Branch ✍️

- **Node**: `text edit field`
- **Purpose**: Formats the chat ID and text message.
- **Assignments**:
  - `message.chat.id` (number)
  - `message.text` (string)

### 4. Voice Processing Branch 🎵

- **Nodes**:
  - `Get a file`: Fetches the voice file via Telegram API. 📥
  - `Translate a recording`: Transcribes voice to text using OpenAI. 🗣️
  - `voice edit field`: Formats transcribed text and chat ID.
- **Credentials**:
  - `Telegram account 3` (file retrieval)
  - `OpenAi account 2` (transcription)

### 5. AI Agent 🧠

- **Node**: `AI Agent`
- **Purpose**: Processes text or transcribed voice with AI.
- **Config**:
  - Prompt Type: `define`
  - System Message: Acts as a helpful assistant, uses current date/time (`{{ $now }}`), and fetches tasks from Google Tasks if requested.
  - Input: `message.text` from either branch.

### 6. OpenAI Chat Model 💬

- **Node**: `OpenAI Chat Model`
- **Purpose**: Powers the AI Agent with GPT-4.1-mini.
- **Credentials**: `OpenAi account 2`

### 7. Simple Memory 🧾

- **Node**: `Simple Memory`
- **Purpose**: Stores conversation history using the Telegram chat ID.
- **Config**: Enables context-aware responses.

### 8. Google Tasks Tool ✅

- **Node**: `get_task`
- **Purpose**: Retrieves tasks from Google Tasks when prompted.
- **Credentials**: `Google Tasks account 2`
- **Config**: Fetches all tasks for a specific task list ID.

### 9. Send a Text Message 📤

- **Node**: `Send a text message`
- **Purpose**: Sends the AI's response back to Telegram.
- **Config**: Uses chat ID from `Telegram Trigger` and AI output.
- **Credentials**: `Telegram account 3`

---

## 🔄 Workflow Flow

1. **Trigger**: `Telegram Trigger` catches text or voice messages. 📩
2. **Routing**: `Switch` directs to text or voice branch. 🔀
3. **Text Branch**: `text edit field` formats input and sends to `AI Agent`. ✍️
4. **Voice Branch**: `Get a file` → `Translate a recording` → `voice edit field` → `AI Agent`. 🎙️
5. **AI Processing**: `AI Agent` uses `OpenAI Chat Model` and `Simple Memory` to process input. If tasks are requested, it queries `get_task`. 🧠
6. **Response**: `Send a text message` delivers the AI's response to Telegram. 📬

---

## 🛠️ Setup Instructions

1. **Credentials**:
   - 🔑 Set up `Telegram account 3` with a Telegram Bot API token.
   - 🔑 Configure `OpenAi account 2` with an OpenAI API key.
   - 🔑 Set up `Google Tasks account 2` with Google Tasks OAuth2 credentials.
2. **Dependencies**:
   - Ensure n8n has these nodes: `n8n-nodes-base.telegram`, `@n8n/n8n-nodes-langchain.agent`, `@n8n/n8n-nodes-langchain.lmChatOpenAi`, `@n8n/n8n-nodes-langchain.memoryBufferWindow`, `n8n-nodes-base.switch`, `@n8n/n8n-nodes-langchain.openAi`, `n8n-nodes-base.set`, `n8n-nodes-base.googleTasksTool`.
3. **Activation**:
   - 📥 Import the workflow JSON into n8n.
   - ✅ Verify node connections and credentials.
   - 🚀 Activate the workflow to start the bot.

---

## 🚀 Usage

- 📝 Send a text or 🎙️ voice message to the Telegram bot.
- Text messages are processed directly.
- Voice messages are transcribed and then processed.
- Use phrases like "show my tasks" to fetch Google Tasks. ✅
- The bot remembers past interactions for better responses. 🧾

---

## 📌 Notes

- ⏰ Uses current date/time (`{{ $now }}`) for time-sensitive replies.
- ✅ Ensure the Google Tasks task list ID in `get_task` is valid.
- ⚠️ Workflow is currently inactive (`active: false`). Activate in n8n to start.

---

# ✨ **Happy automating!** ✨
