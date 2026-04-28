# StudyMate AI — Setup Guide

## Quick Start

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Set environment variables
```bash
# Required: your Groq API key
export GROQ_API_KEY="gsk_..."

# Optional: production secret key
export SECRET_KEY="your-secret-key-here"
```

### 3. Run
```bash
python app.py
```
Visit → http://localhost:5000

---

## What's New

### AI Chatbot — Fully Powered by Groq
- `/api/chat` — Powered by Mixtral (via Groq) with conversation history & topic context
- `/api/chat` — Powered by Llama 3.1 (via Groq) with conversation history & topic context
- `/api/study-summary` — AI generates detailed topic summaries on demand
- `/api/generate-questions` — AI creates 5 practice MCQs with explanations per topic

### Study Room (Major Update)
- **Integrated AI Tutor panel** — chat sidebar lives inside the study page
- **Quick prompt buttons** — Explain / Example / Quiz me / Exam tips
- **AI Study Summary** — Generate a full structured summary for any topic
- **AI Practice Questions** — Interactive MCQs created by the AI for the exact topic
- **Study Timer** — Start/stop timer that auto-logs minutes to the database

### Modern UI
- Dark theme with `#080c14` base and cyan (`#22d3ee`) accent
- Syne + DM Sans font pairing
- Glassmorphism cards, gradient stat counters
- Animated progress bars, badge system, responsive sidebar
- Markdown rendered AI responses (via marked.js)

### Efficient Backend
- Single `ai_chat()` function replaces all rule-based bot logic
- Conversation history sent to the AI for contextual multi-turn chat
- Clean helper functions, no duplicate DB queries
- Proper error handling throughout all API endpoints

---

## File Structure
```
study_assistant/
├── app.py                  # Main Flask app
├── requirements.txt
├── study_assistant.db      # Auto-created on first run
└── templates/
    ├── base.html           # Layout, sidebar, nav
    ├── login.html
    ├── signup.html
    ├── dashboard.html
    ├── study.html          # Study room + AI tutor panel
    ├── test.html           # Mock test with progress sidebar
    ├── result.html         # Test results + recommendations
    └── chat.html           # Full-page AI chat
```
