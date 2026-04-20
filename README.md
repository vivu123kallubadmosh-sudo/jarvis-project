# Jarvis Hybrid

Voice-first personal AI assistant with real-time tools, modular MCP architecture, trading intelligence, personalized interests, and a dashboard-ready upgrade path.

Jarvis Hybrid is designed as your own assistant codebase rather than a patchwork clone. It combines a voice agent, tool server, memory profile, and expandable modules such as markets, gaming, science, and world news.

---

## Features

* Voice conversations using LiveKit
* Speech-to-text via Sarvam
* LLM reasoning via Gemini
* Text-to-speech via OpenAI voice models
* MCP tool server for modular skills
* Market updates (Bitcoin, Sensex, US markets)
* Personalized interests memory
* Gaming updates
* Science updates
* World news summaries
* Easy to extend
* F1 Races
---

## Architecture

```text
Microphone
   ↓
Speech-to-Text
   ↓
Jarvis Voice Agent
   ↓
MCP Tool Server
   ├── World News
   ├── Trading
   ├── Memory
   ├── Gaming
   ├── Science
   └── System Tools
   ↓
Text-to-Speech
   ↓
Speaker
```

---

## Project Structure

```text
jarvis-hybrid/
├── README.md
├── .env.example
├── pyproject.toml
├── server.py
├── agent_jarvis.py
├── run.sh
├── jarvis/
│   ├── config.py
│   ├── prompts/
│   ├── tools/
│   └── data/
└── dashboard/
```

---

## Requirements

* Python 3.11+
* `uv` package manager recommended
* LiveKit account
* Google API key
* OpenAI API key
* Sarvam API key

---

## Installation

```bash
git clone <your-github-repo-url>
cd jarvis-hybrid
uv sync
```

---

## Environment Setup

Copy the example file:

```bash
cp .env.example .env
```

Fill in:

```env
LIVEKIT_URL=
LIVEKIT_API_KEY=
LIVEKIT_API_SECRET=

GOOGLE_API_KEY=
OPENAI_API_KEY=
SARVAM_API_KEY=

USER_NAME=Boss
USER_TIMEZONE=Asia/Kolkata
```

---

## Run Jarvis

Terminal 1:

```bash
uv run jarvis
```

Terminal 2:

```bash
uv run jarvis_voice
```

---

## Voice Examples

Say things like:

* Jarvis, what's happening in the world?
* Jarvis, market update.
* Jarvis, Bitcoin status.
* Jarvis, gaming news.
* Jarvis, science updates.
* Jarvis, what time is it?
* Jarvis, brief me.

---

## Custom Interests

Edit your memory/profile later to prioritize:

* Trading
* Science
* Comedy shows
* F1
* Gaming

Jarvis can eventually learn preferences and brief you automatically.

---

## Current Modules

### Trading

Tracks macro sentiment, crypto, and major indices.

### World News

Quick global headline summaries.

### Gaming

Release and patch summaries.

### Science

AI, medicine, and space developments.

### System

Current time and machine info.

---

## Planned V2 Upgrades

* React HUD dashboard
* Real-time WebSocket updates
* Autonomous morning/evening briefings
* Reminder engine
* App launcher
* Trading backtesting lab
* Paper trading simulator
* Multi-device sync
* Better memory system

---

## Troubleshooting

### Missing package errors

Run:

```bash
uv sync
```

### Voice agent not connecting

Check:

* LiveKit credentials
* `.env` values
* Internet connection

### No speech output

Check OpenAI key and audio device settings.

---

## Security Notes

Do not commit your `.env` file.
Keep API keys private.

---

## License

Use MIT License for your repo if you want maximum flexibility.
