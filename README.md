# AI Chat Assistant

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-black?logo=vercel)](https://ai-chat-assistant-next-gen-ai.vercel.app/)
[![OpenAI](https://img.shields.io/badge/Powered%20by-OpenAI%20GPT--4o-412991?logo=openai)](https://platform.openai.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite)](https://vite.dev/)

A production-grade conversational AI interface that integrates the **OpenAI Chat Completions API** directly from the browser, supporting five GPT model variants with multi-turn context-aware conversations, persistent session history, and full Markdown rendering.

**[→ Try it live](https://ai-chat-assistant-next-gen-ai.vercel.app/)**

---

## Key Technical Achievements

- **OpenAI API integration** — Connects to `gpt-4o`, `gpt-4o-mini`, `gpt-4-turbo`, `gpt-4`, and `gpt-3.5-turbo`; model is switchable at runtime via a header dropdown
- **Multi-turn context management** — Full conversation history is assembled and sent on every request, maintaining accurate context across the session without a backend
- **Persistent multi-session state** — Chat sessions are serialized to `localStorage` and hydrated on load; sessions survive page refreshes and browser restarts
- **Auto-titled sessions** — Session titles are generated from the first user message automatically, matching the ChatGPT UX pattern
- **Markdown + GFM rendering** — AI responses render headings, tables, inline code, fenced code blocks (with syntax highlighting via `react-syntax-highlighter`), and task lists
- **Responsive sidebar** — Collapsible chat history panel with overlay support on mobile; no CSS framework dependency
- **Graceful error handling** — API errors surface as inline chat bubbles with actionable messages; missing API key is detected and communicated clearly

---

## Architecture

```
User types message
       │
       ▼
InputArea.jsx (controlled textarea, auto-resize, Enter-to-send)
       │
       ▼
useChatManager.js (custom hook — owns all state)
  • Appends user message to session
  • Builds full conversation history array (role: user/assistant)
  • Prepends system prompt
       │
       ▼
OpenAI JS SDK — openai.chat.completions.create()
  • Model: runtime-selected (default gpt-4o)
  • Messages: [system] + full prior turns + current user message
       │
       ▼
AI response appended to session messages
       │
       ▼
ChatArea.jsx renders all messages via ReactMarkdown + remark-gfm
       │
       ▼
Sessions persisted to localStorage
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| UI Framework | React 19 |
| Build Tool | Vite 7 |
| LLM Provider | OpenAI (GPT-4o, GPT-4o-mini, GPT-4-turbo, GPT-4, GPT-3.5-turbo) |
| OpenAI Client | `openai` npm package v6 |
| Markdown Rendering | `react-markdown` v10 + `remark-gfm` v4 |
| Syntax Highlighting | `react-syntax-highlighter` v16 |
| State Persistence | Browser `localStorage` |
| Styling | Vanilla CSS with CSS custom properties (glassmorphism design system) |

---

## Features

### AI-Specific Capabilities
- **Multi-turn conversation** — every request includes the full prior message history, giving the model complete context
- **Runtime model switching** — switch between five OpenAI models mid-conversation without losing history
- **System prompt** — a configurable system-level instruction is injected at the top of every API call
- **Context window awareness** — conversation history is passed as-is; for long sessions the oldest messages are naturally pushed toward the token limit

### UX Capabilities
- Multiple named chat sessions with persistent history
- Auto-generated session titles from first user message
- Full Markdown response rendering including tables, code blocks, and task lists
- Typing indicator while awaiting API response
- Mobile-responsive layout with collapsible sidebar
- Keyboard shortcut: `Enter` to send, `Shift+Enter` for newline

---

## Local Setup

### 1. Clone and install

```bash
git clone https://github.com/Engr-BenitoIshimwe/AI-Chat-Assistant-Next-Gen-AI-Communicator.git
cd AI-Chat-Assistant-Next-Gen-AI-Communicator
npm install
```

### 2. Configure environment variables

```bash
cp .env.example .env.local
```

Open `.env.local` and set your OpenAI API key:

```
VITE_OPENAI_API_KEY=sk-...your-key-here...
```

Get an API key at [platform.openai.com/api-keys](https://platform.openai.com/api-keys).

> **Note:** This app calls the OpenAI API directly from the browser using `dangerouslyAllowBrowser: true`. This is fine for local development and personal demos, but for a production deployment with public traffic you should proxy requests through a backend server to keep your API key secret.

### 3. Run

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `VITE_OPENAI_API_KEY` | Yes | Your OpenAI API key (`sk-...`). Exposes to client — use a restricted key for demos. |

---

## Screenshots

### Main Interface
![AI Chat Assistant](screenshots/ai-chat-assistant.png)

---

## License

MIT
