# Primnox

> A personal AI operating environment for your desktop. Listens, remembers, researches, and acts, without sending your data anywhere it shouldn't go.

**Current Version:** `v0.1.0` | **Windows Beta** | [Download](https://github.com/Primnox/public/releases/tag/v0.1.0)

---

## What is Primnox?

Primnox is a desktop-native AI assistant that runs entirely on your machine. No cloud subscriptions required beyond an optional API key. It integrates with your OS at the system level: reads your screen, monitors your clipboard, captures meetings, manages your calendar, and builds a persistent memory of your work over time.

---

## 🔌 Primnox Extensions & Skills

Primnox isn't just an app, it's an orchestrator. We have a unified API so you can build your own custom "skills" or extensions. We provide the core engine and the screen-scraping pipeline, and you can build whatever integrations you want! 🚀

### 🛠️ Directory Structure

* `/backend` - Python plugins, new AI skills, and backend integrations.
* `/frontend` - React components, custom themes, and UI modules.

### Contributing

Feel free to fork this repository, add your own custom Primnox extensions under the appropriate folder, and submit a pull request!

---

## Features

### 🧠 AI Chat
- Persistent, folder-organised chat sessions with full history.
- Real-time streaming responses.
- Right-click context menu on sessions: Pin, Move to Folder, Auto-assign, Delete.
- Reference any previous conversation as context within a new message.
- Multi-model support — switch between providers in Settings without restarting.

### ⚡ AI Model Routing
Primnox routes inference across multiple providers with automatic fallback — if one fails or rate-limits, the next kicks in seamlessly.

Supported: **Groq**, **OpenAI**, **Anthropic**, **Ollama** (local).

### 🔬 Deep Research
- Multi-round research engine with live streaming output.
- Three depth modes: **Fast**, **Standard**, **Deep**.
- Produces a structured cited report with headings, bullet lists, and source badges.
- Live progress log as it works — stop anytime.

### 📝 Notes
- Rich text editor — full markdown, headings, lists, code blocks.
- Auto-saves continuously.
- Pinning, workspace/folder filtering, full-text search.
- Context panel: word count, read time, table of contents, quick actions.
- Knowledge Graph view — visualise connections between notes.

### 🧩 Memory
- Every conversation and observation can be saved to a persistent memory store.
- Full-text search across all memories.
- Memories older than 7 days are automatically compressed into weekly summaries — key facts preserved, storage kept lean.
- No auto-deletion — you delete memories manually from Data Vault.
- Memory categories: `work`, `personal`, `project`, `session`.

### ✅ Tasks
- Add, complete, and delete tasks from the dashboard or via chat.
- Priority levels: low, normal, urgent.

### ⏰ Reminders
- Set a reminder with a message and a delay — fires as a notification when due.

### 📅 Calendar
- Full calendar: month grid, week strip, day agenda.
- Connects to Google Calendar, Outlook, Apple Calendar, and any CalDAV source.
- Dynamic Island integration — upcoming events surface as ambient strips.

### 🎙️ Meeting Recordings
- Records system audio during meetings.
- Browse recordings by date with transcript and summary preview.
- Manual delete only — nothing disappears until you review it.

### 🏝️ Dynamic Island
A floating always-on-top overlay that surfaces what matters without interrupting your flow:
- AI state, focus duration, Now Playing, productivity score.
- Error detection with AI-generated fix suggestions.
- Background task progress.
- Proactive alerts with quick-action suggestions.
- Minimising the main window transitions Primnox into Island Mode.

### 🛡️ Smart Clipboard
- Monitors clipboard for sensitive data (API keys, passwords, card numbers) and alerts you immediately.
- **Smart Paste**: paste anything → AI rewrites it for the active context → drops the improved version back to your clipboard.

### 📊 Dashboard
- Daily overview: today's events, tasks, reminders, recent meetings, current focus.
- Quick navigation to all major sections.

### ⌨️ Command Palette
- Global `Ctrl+K` palette accessible from anywhere in the app.
- Type naturally to navigate, search, run actions, or ask the AI.

### 🧬 Ambient Intelligence
- **Emotion Engine**: detects your mood from conversation history and adapts its tone accordingly.
- **Learning Profiler**: learns how you communicate and adjusts over time.
- **Flow State Tracker**: detects deep focus and shows how long you've been in it.
- **Error Streak Detector**: notices repeated errors and flags them proactively.

### 🔒 Encrypted Backups
- End-to-end encrypted backups to your storage of choice: S3, Backblaze B2, Cloudflare R2, Google Drive, Dropbox, or self-hosted.
- Protected by a 12-word seed phrase — we cannot decrypt your data even if we wanted to.
- Auto-syncs every 24 hours.

### 🔌 Skills
- Pluggable background skills that run alongside the main AI — shown as strips in the Dynamic Island.
- Drop any `*_skill.py` file into `backend/skills/` and Primnox auto-discovers it on next startup.
- Two base classes: `BaseSkill` for chat/file-triggered skills, `BaseIslandSkill` for Dynamic Island strips.

### 🚀 Onboarding
13-step guided setup covering privacy preferences, API key connection, voice settings, workspace creation, and personalisation. Existing users are automatically skipped past it after updates.

### 🔄 Auto-Updater
- Silent background update checks against GitHub Releases.
- Prompts to install when a new version is ready.

---

## Supported AI Providers

| Provider | Free tier | Needs key |
|---|---|---|
| Groq | ✅ Generous free tier | ✅ |
| OpenAI | ❌ | ✅ |
| Anthropic | ❌ | ✅ |
| Ollama (local) | ✅ Fully free | ❌ |

Get a free Groq key at [console.groq.com](https://console.groq.com).

### 🦙 How to Link Ollama (Local AI)

Primnox supports running 100% locally with Ollama. No API keys or cloud queries are sent for chat operations when using local mode.

1. **Install Ollama:**
   Download and install Ollama from [ollama.com](https://ollama.com).

2. **Pull a Model:**
   Open a terminal and download your preferred model (e.g. `llama3.2` or `mistral`):
   ```bash
   ollama pull llama3.2
   ```

3. **Start Ollama:**
   Ensure Ollama is running in the background. If it isn't running in your system tray, start it from the terminal:
   ```bash
   ollama serve
   ```

4. **Connect in Primnox Settings:**
   - Open Primnox and navigate to **Settings** (or through the onboarding workflow).
   - Change your **Active Model** to `Ollama: Local / Hybrid (No API Key)`.
   - Ensure the `Ollama_URL` is set to `http://localhost:11434` (the default).
   - Select your pulled model (e.g., `llama3.2:latest`) from the model dropdown list.
   - Click **Check Status** to verify the connection.

*Note: Since speech-to-text (transcription) requires specialized processing, you can optionally add a free Groq API key in Settings to handle voice inputs via Whisper, even while using Ollama for chat text generation.*

---

## 🔮 Coming Soon

The Primnox extensions platform is evolving rapidly. Here is a sneak peek at what we're working on:
- **Global Keybinding API**: Map custom multi-key combinations directly to your extension logic.
- **Vision Modifiers**: Inject computer vision overlays straight into the screen-scraping pipeline.
- **App-Specific Context Triggers**: Extensions that activate or sleep based on which application is currently focused.
- **In-App Marketplace UI**: Browse, download, and manage community extensions directly inside the Primnox dashboard!
