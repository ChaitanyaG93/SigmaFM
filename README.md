# SigmaFM — Math-Aware PDF to Audiobook, Podcast & AI Study Studio

SigmaFM transforms math-heavy PDFs, textbooks, and research papers into natural chapter-wise audiobooks, two-voice AI podcasts, and interactive exam-prep study sessions — with **private accounts, `@username` creator profiles, grounded page citations, and hands-free Jarvis-style voice Q&A**.

---

## Key Features

- **Math-Aware LaTeX-to-Speech Engine (`backend/app/latex_to_speech.py`)**
  - Converts fractions (`\frac`), roots (`\sqrt`), Greek letters, integrals, summations, limits, and Unicode math/geometry symbols into clear spoken English.
  - Interactive **LaTeX Translator Playground** with live KaTeX preview and instant speech synthesis.
- **Full-Book Background Audiobook Pipeline (`backend/app/jobs.py`, `backend/app/pdf_engine.py`)**
  - Handles 100+ page PDFs (up to 50 MB) with concurrent synthesis, SQLite persistence, stale-job recovery, and SHA-256 page-level MP3 caching.
  - Automatic chapter detection from Table of Contents, printed index pages, or heading patterns (English/Marathi/Hindi).
  - Synced PDF reader with word-level `edge-tts` highlight tracking and click-to-seek transcripts.
- **Zero-Quota Local-First AI Study Studio (`backend/app/ai_studio.py`, `AiStudyPanel.tsx`)**
  - **Ask Paper (Exam Tutor RAG):** Overlapping sentence-window BM25 retrieval with intent detection (`explain`, `formula`, `steps`, `compare`, `summary`, `exam`, `example`), exact page citations, matching equations, and follow-up chips.
  - **Chapter-Wise & Full Syllabus Scope:** Switch between `Full Book / Syllabus Overview` or any detected chapter to scope Q&A, study packs, flashcards, and podcasts.
  - **Understand This:** Paste any sentence or LaTeX equation for a plain-English breakdown, revision cue, and instant **Speak Aloud**.
  - **Study Pack & Flashcards:** Extractive key takeaways, formula cheat-sheet, self-check MCQs, and click-to-flip revision flashcards.
  - **Two-Voice AI Podcast:** Host (Aria) & Expert (Guy) conversational episode synthesis via `edge-tts`.
  - Optional LLM enhancement via `GROQ_API_KEY`, `GEMINI_API_KEY`, or local `OLLAMA_HOST` with automatic fallback to the local engine on quota errors (429).
- **Hands-Free Jarvis Live Voice & Accessibility**
  - **`Live`** hands-free Q&A loop, optional **`Wake`** word (`"Hey Sigma"` / `"Jarvis"`), and **`Alt+S`** keyboard shortcut.
  - Automatically pauses the playing audiobook while asking a question and resumes when done (or on `"resume"` / `"chalu kar"`).
  - Instant hard stop via **`Stop`** button or saying `"stop"` / `"thamb"` / `"band kar"`.
- **Accounts, `@username` Creator Profiles & Content Safety (`backend/app/auth.py`, `backend/app/security.py`)**
  - Salted `scrypt` password hashing, 30-day SHA-256 hashed sessions, and forgot/reset password flow (single-use 15-min code that revokes all older sessions).
  - Strict **Private / Unlisted / Public** visibility with mandatory copyright ownership confirmation before publishing publicly.
  - **Public Library** with featured creators strip, creator search (by name or `@username`), category filters, and content **Report** moderation (auto-hides to `unlisted` after 3 distinct reports).
  - HMAC-SHA256 expiring signed asset tokens, PDF magic-bytes validation (`%PDF-`), auth rate limiting (`429`), and security headers middleware.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, TypeScript, Vite 6, Tailwind CSS v4, Framer Motion, KaTeX, Recharts, Lucide Icons |
| **Backend** | Python 3.11+, FastAPI, Uvicorn, PyMuPDF, `edge-tts`, SQLite (`sqlite3`) |

---

## Local Setup

### 1. Backend
```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

### 2. Frontend
```bash
cd frontend
npm install
npm run dev
```

### 3. Tests
```bash
cd backend
.venv/bin/python -m unittest discover -s tests -v
```

---

## Deployment (Render Backend + Vercel Frontend)

1. **Backend (Render Docker):** Deploy from `render.yaml` (`backend/Dockerfile`). `SIGMAFM_SECRET` is auto-generated. Set `SIGMAFM_ALLOWED_ORIGINS` to your Vercel URL.
2. **Frontend (Vercel):** Import repo with **Root Directory** = `frontend`, Build Command = `npm run build`, Output Directory = `dist`, and set `VITE_API_BASE_URL` to your Render backend URL.
