# CLAUDE.md — TripMind Project

## 🧠 What is this project?

**TripMind** is an AI-powered travel planner that generates personalized, structured trip itineraries from a simple natural language input. Built by a data science / AI engineering student as a real product — not a toy — with the goal of launching a live, monetizable web app.

The core insight: ChatGPT/Claude can generate travel plans, but they can't give you a *product experience* — structured output, maps, real-time data, persistent memory, shareable itineraries. That's the gap TripMind fills.

---

## 👤 Who is building this

- Engineering student specializing in data science & AI
- Python-first developer, comfortable with backend, learning frontend
- Currently interning at a tech consulting firm working on agentic AI
- Goal: launch a real product, build a brand, become an entrepreneur

---

## 🎯 Core product vision

User types: *"5 days in Lisbon, I love food and hiking, budget around 1500€"*
TripMind returns: a clean, structured, day-by-day itinerary with real restaurants, activities, logistics, and eventually — maps, booking links, flight options.

**The output is always structured JSON first, then rendered as UI. This is a hard architectural rule from day one.**

---

## 🗺️ Roadmap summary

| Phase | Goal | Stack |
|---|---|---|
| V0 | Core AI loop working | Streamlit + Claude API |
| V1 | Real product with maps | Next.js + FastAPI + Google Places |
| V2 | Personalization + auth | Supabase + Clerk + Amadeus |
| V3 | Monetization | Stripe + affiliates |

See `ROADMAP.md` for full detail.

---

## 📁 Project Structure

tripmind/
├── CLAUDE.md                  # This file — always read first
├── VISION.md                  # Product vision and principles
├── ROADMAP.md                 # Phased roadmap with success metrics
├── README.md
├── .env                       # API keys — never commit
├── .env.example               # Committed version with empty keys
├── requirements.txt
│
├── backend/
│   ├── app.py                 # Streamlit app (V0) → FastAPI in V1
│   ├── agent.py               # Core AI agent — Claude API calls
│   ├── prompts.py             # All system prompts and output schemas
│   └── tools/
│       ├── init.py
│       ├── search.py          # Web search tool wrapper
│       └── places.py          # Google Places API (V1+)
│
├── frontend/                  # Next.js app (V1+, empty for now)
│
└── docs/
├── decisions.md           # Architectural decisions log
└── api-keys.md            # Where to get each API key (no values)

---

## 🧠 AI Architecture — The Agentic Pipeline

**Core rule: never call Claude once. Always use a multi-step pipeline.**

[1] PARSE    — Extract structured intent from user input
(destination, dates, duration, vibe, budget, food prefs, activity prefs)
[2] RESEARCH — Web search for current, real information
(top neighborhoods, must-eat restaurants, seasonal events, weather)
[3] GENERATE — Produce full itinerary as structured JSON
(day-by-day, each day has: morning / afternoon / evening blocks)
[4] ENRICH   — Add metadata to each place (V1+)
(coordinates, opening hours, price range, booking links)
[5] RENDER   — Display JSON as clean UI
(Streamlit for V0, Next.js for V1)

---

## 📦 Output JSON Schema (never break this contract)

```json
{
  "trip": {
    "destination": "Lisbon, Portugal",
    "duration_days": 5,
    "budget_eur": 1500,
    "travel_style": ["food", "hiking"],
    "summary": "A food-first adventure combining...",
    "days": [
      {
        "day": 1,
        "theme": "Arrival & First Tastes",
        "morning": {
          "activity": "Explore Alfama district",
          "description": "...",
          "place_name": "Alfama",
          "coordinates": { "lat": 38.713, "lng": -9.133 },
          "duration_hours": 2,
          "tips": "Go early to avoid crowds"
        },
        "afternoon": {},
        "evening": {
          "type": "restaurant",
          "name": "Taberna da Rua das Flores",
          "cuisine": "Portuguese",
          "price_range": "€€",
          "must_order": "Bacalhau à brás",
          "opening_hours": "12:00–23:00",
          "booking_required": true
        }
      }
    ],
    "practical_info": {
      "best_transport": "Metro + walking",
      "budget_breakdown": {
        "accommodation": 600,
        "food": 400,
        "activities": 200,
        "transport": 300
      },
      "tips": ["Book Pastéis de Belém early", "Get a Lisboa Card"]
    }
  }
}
```

---

## ⚙️ Environment Variables

```bash
# .env — never commit. Use .env.example with empty values.
ANTHROPIC_API_KEY=

# V1+
GOOGLE_PLACES_API_KEY=
MAPBOX_TOKEN=
AMADEUS_API_KEY=
AMADEUS_API_SECRET=
SUPABASE_URL=
SUPABASE_ANON_KEY=
```

Get your Anthropic API key at: https://console.anthropic.com

---

## 📐 Code Conventions

- **Python 3.11+**, formatted with `black`, linted with `ruff`
- **All AI logic lives in `agent.py` and `prompts.py`** — never inline prompts in UI code
- **Always output JSON from the AI layer** — UI code only renders, never transforms
- **Every Claude API call must have a system prompt** from `prompts.py`
- **Use `python-dotenv`** to load `.env` — never hardcode keys
- **Comment non-obvious decisions** with a `# WHY:` prefix
- **Model to use:** `claude-sonnet-4-20250514`

---

## 🚀 Setup

```bash
python -m venv venv
source venv/bin/activate       # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env           # then add your ANTHROPIC_API_KEY
streamlit run backend/app.py
```

---

## 📌 Current Task (V0 — Start Here)

Build the following files in this order:

1. `requirements.txt` — anthropic, streamlit, python-dotenv
2. `.env.example` — empty key placeholders
3. `backend/prompts.py` — system prompt enforcing the JSON schema above
4. `backend/tools/search.py` — web search tool definition for Claude API
5. `backend/agent.py` — full agentic pipeline (parse → research → generate)
6. `backend/app.py` — Streamlit UI: text input, loading spinner, rendered itinerary

When building `agent.py`:
- Use `claude-sonnet-4-20250514`
- Enable web search tool on the research step
- Stream the response where possible
- Validate JSON output before passing to UI

When building `app.py`:
- One text input, one button, one output area
- Loading spinner while agent runs
- Each day rendered as an expandable section
- Raw JSON in a collapsed expander for debugging

---

## 🧭 Decision Log

| Date | Decision | Reason |
|---|---|---|
| 2025-05 | Start with Streamlit, not Next.js | Python-first builder; ship fast, migrate later |
| 2025-05 | Output JSON from AI layer always | Decouples AI from UI; makes V1 migration seamless |
| 2025-05 | Multi-step agentic pipeline from day 1 | Output quality >> single-call approach |
| 2025-05 | Claude API + web search, not static knowledge | Avoids hallucinated venues and outdated info |

---

## 💡 Notes for Claude Code

- **Always read this file at the start of every session**
- **Never break the JSON output contract** — update the schema here before changing it in code
- **Prefer small focused files** over large monoliths
- **Update the Decision Log** when making non-obvious architectural choices
- This project is built iteratively over weeks — write code that a future session can pick up cleanly without context loss