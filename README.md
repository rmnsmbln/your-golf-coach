# Your Golf Coach 🏌️

An AI-powered golf swing analysis web app that watches your swing video, detects faults, and builds a personalized coaching profile that gets smarter every session.

> Built as a summer portfolio project by a CS student who actually plays golf.

---

## What it does

- Upload a swing video from the range
- AI extracts key frames and analyzes your swing like a real coach
- Detects faults, assigns drills, builds a weekly practice plan
- Remembers your history — every session makes the coaching more specific to you

## Tech stack

| Layer | Tech |
|---|---|
| Frontend | React + Vite + TypeScript |
| Backend | Python + FastAPI |
| Database | PostgreSQL + SQLAlchemy |
| AI | Claude Vision API (Anthropic) |
| Video processing | OpenCV |
| Migrations | Alembic |
| Dev environment | Docker + Docker Compose |

## Project status

🚧 Active development — building in public over 8 weeks

| Phase | Status |
|---|---|
| Foundation — project setup, DB models | ✅ Done |
| Video pipeline + AI core | 🔄 In progress |
| React frontend | ⏳ Upcoming |
| Auth + golfer profile | ⏳ Upcoming |
| Progress dashboard | ⏳ Upcoming |
| Deploy | ⏳ Upcoming |

---

## Getting started

### Prerequisites

- Docker + Docker Compose
- An Anthropic API key — get one at console.anthropic.com

### Setup

1. Clone the repo

```bash
   git clone https://github.com/rmnsmbln/your-golf-coach.git
   cd your-golf-coach
```

2. Create your environment file

```bash
   cp backend/.env.example backend/.env
```

   Then open `backend/.env` and fill in your real values.

3. Start the stack

```bash
   docker compose up --build
```

4. Verify it's running

   - API: http://localhost:8000/health
   - Swagger docs: http://localhost:8000/docs

That's it. One command and everything is running.

---

## Project structure