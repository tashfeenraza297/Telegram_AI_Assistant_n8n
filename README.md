# 🤖 AI-Powered Telegram Assistant (Text + Voice)

[![n8n](https://img.shields.io/badge/Built%20with-n8n-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io)
[![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://core.telegram.org/bots)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--5--mini-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com)
[![Google Gemini](https://img.shields.io/badge/Google-Gemini%202.5%20Flash-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://deepmind.google/technologies/gemini/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

> An intelligent Telegram bot that handles both **text and voice messages**, transcribes voice to text, and responds with context-aware AI replies — powered by n8n automation.

---

## 📸 Demo

🎥 [Watch the demo video](https://drive.google.com/file/d/1YXwMmzLK94H_9-X3OM6lP-k3GxK7rriE/view?usp=sharing)

---

## ⚡ Features

- 🎙️ **Voice Input Support** — Sends a voice note? The bot transcribes it automatically
- 💬 **Text Input Support** — Standard text messages handled instantly
- 🧠 **AI-Powered Replies** — Uses OpenAI GPT to generate intelligent, concise responses
- 🔁 **Chat Memory** — Remembers conversation context per user (session-based)
- 📡 **Real-time** — Responds directly inside Telegram

---

## 🏗️ Workflow Architecture

```
Telegram Trigger
      │
    Switch
   ┌──┴──┐
 Text   Voice
   │      │
   │   Get File (Telegram)
   │      │
   │   Transcribe (Google Gemini 2.5 Flash)
   │      │
   └──┬───┘
   Edit Fields
      │
   AI Agent (OpenAI GPT-5-mini)
      │    └── Simple Memory (Buffer Window)
      │
Send Text Message (Telegram)
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **n8n** | Workflow orchestration |
| **Telegram Bot API** | Input trigger + response delivery |
| **OpenAI GPT-5-mini** | AI response generation |
| **Google Gemini 2.5 Flash** | Voice → Text transcription |
| **LangChain Memory (n8n)** | Conversation context per user |

---

## 🚀 Setup & Installation

### Prerequisites
- [n8n](https://n8n.io) instance (self-hosted or cloud)
- Telegram Bot Token — create one via [@BotFather](https://t.me/BotFather)
- OpenAI API Key
- Google Gemini (PaLM) API Key

### Steps

1. **Clone this repo**
   ```bash
   git clone https://github.com/YOUR_USERNAME/telegram-ai-assistant.git
   ```

2. **Import the workflow into n8n**
   - Open your n8n instance
   - Go to **Workflows → Import from file**
   - Select `GKockxtPwPZvk2u9-Telegram_chatbot.json`

3. **Configure Credentials in n8n**
   - `Telegram API` → Add your Bot Token
   - `OpenAI API` → Add your OpenAI API Key
   - `Google Gemini (PaLM) API` → Add your Gemini API Key

4. **Activate the workflow** and start chatting!

---

## 📁 Project Structure

```
telegram-ai-assistant/
├── GKockxtPwPZvk2u9-Telegram_chatbot.json   # n8n workflow file
└── README.md
```

---

## 💡 How It Works

1. A user sends a **text or voice message** to the Telegram bot
2. A **Switch node** detects the message type
3. If **voice** → downloads the file → transcribes it using **Google Gemini**
4. If **text** → passes directly to the AI Agent
5. The **AI Agent** (with memory) generates a context-aware reply
6. The reply is sent back to the user on **Telegram**

---

## ⚙️ Nodes Used

| Node | Type |
|------|------|
| Telegram Trigger | Input |
| Switch | Router (text vs voice) |
| Telegram - Get File | File download |
| Google Gemini - Transcribe | Voice → Text |
| Edit Fields | Data transformation |
| AI Agent (LangChain) | AI processing |
| OpenAI Chat Model | LLM |
| Simple Memory | Conversation memory |
| Telegram - Send Message | Output |

---

## 🔐 Security Note

> No API keys are hardcoded in the workflow JSON. All credentials are managed through n8n's encrypted credential store. When importing, you will be prompted to connect your own credentials.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 🙋‍♂️ Author

Built by **Tashfeen Raza** · [LinkedIn](https://www.linkedin.com/in/tashfeen-raza-2a8b35253/) · [GitHub](https://github.com/tashfeenraza297)
