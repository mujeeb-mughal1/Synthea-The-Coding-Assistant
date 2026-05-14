# SYNTHEA // Voice-Controlled Coding Enclave

Synthea is an advanced, voice-enabled development environment. It combines a modern Next.js frontend IDE, a robust Django multi-agent backend, and real-time audio transcription via FastAPI to provide a seamless voice-to-code experience.

## System Architecture
The application runs on three distinct servers that must be started simultaneously:
1. **Frontend IDE** (Next.js + React + Tailwind)
2. **Backend Engine** (Django + Channels/WebSockets + LangChain)
3. **Voice Transcriber** (FastAPI + WhisperFlow)

---

## 🚀 1. Setup & Installation

Before running the servers, you need to ensure all dependencies are installed across the different environments.

### Requirements
* Node.js (v18+ recommended)
* Python (3.10+ recommended)
* Optional: virtual environment tools (`venv`, `conda`)

### Frontend Installation
Navigate to the root directory where the `package.json` is located.
```bash
npm install
# or
yarn install
```

### Backend Installation (Django)
Navigate to the `/backend` directory and set up a Python virtual environment.
```bash
cd backend
python -m venv .venv
# Activate the virtual environment:
# Windows: .venv\Scripts\activate
# Mac/Linux: source .venv/bin/activate

pip install -r requirements.txt
```
*(Make sure to run Django migrations if you are setting this up for the first time by running `python manage.py migrate`)*

### Voice Server Installation (Whisper Flow)
Navigate to the `whisper-flow` folder situated inside the backend.
```bash
cd backend/whisper-flow
# It is recommended to use a virtual environment here as well
python -m venv .venv
# Activate it...

pip install -r requirements.txt
```

---

## ⚡ 2. Running the Servers

To launch Synthea, you must open **three separate terminals** and start each of the following servers.

### Terminal 1: Next.js Frontend
Runs the React/Next.js UI on `http://localhost:3000`.
```bash
# In the root project directory:
npm run dev
```

### Terminal 2: Django Backend Hub
Handles project management, WebSocket connections to the IDE, and the LangChain multi-agent execution pipeline. Runs on `http://127.0.0.1:8000`.
```bash
# In the /backend directory (ensure venv is active):
python manage.py runserver
```

### Terminal 3: Whisper Transcriber (FastAPI)
Listens for audio chunks from the frontend and performs real-time voice-to-text transcription. Runs on `http://0.0.0.0:8181`.
```bash
# In the /backend/whisper-flow directory (ensure venv is active):
python -m uvicorn whisperflow.fast_server:app --host 0.0.0.0 --port 8181
```

---

## 💡 Usage Notes
* **Microphone Access**: Make sure your browser grants microphone permissions to `localhost:3000` so the Agent Panel can capture your voice.
* **API Keys**: Ensure any necessary LLM API keys (like Groq/OpenAI) are configured within the `backend/.env` file.
* **Database**: If you encounter project creation errors, make sure the local Django SQLite database is initialized by running migrations.
