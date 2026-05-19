# TripMind — Roadmap

## V0 — Proof of Concept *(Week 1)*
Goal: prove the core AI loop works. One input, one beautiful structured output.

- [ ] Project scaffolding (folders, .env, requirements.txt)
- [ ] `prompts.py` — system prompt + JSON output schema
- [ ] `agent.py` — multi-step agentic pipeline with web search
- [ ] `app.py` — Streamlit UI (input → structured itinerary)
- [ ] Itinerary rendered as clean expandable sections

**Success metric:** Used to plan a real trip, genuinely better than ChatGPT.

---

## V1 — Real Product *(Weeks 2–4)*
Goal: something you'd show to real users.

- [ ] Migrate frontend to Next.js + Tailwind CSS
- [ ] FastAPI Python backend (keep all AI logic in Python)
- [ ] Interactive maps via Mapbox or Google Maps API
- [ ] Real restaurant data via Google Places API (hours, ratings, photos)
- [ ] Shareable itinerary links (unique URLs)
- [ ] Export to PDF
- [ ] Landing page + waitlist

**Success metric:** 10 people use it and say they'd use it again.

---

## V2 — Connected & Personalized *(Month 2–3)*
Goal: build real defensibility through data and personalization.

- [ ] Auth via Clerk
- [ ] Database via Supabase — store trips, preferences, history
- [ ] Flight data via Amadeus API
- [ ] Personalization — remember travel style, dietary prefs, past trips
- [ ] Collaborative editing — tweak days, swap activities, regenerate sections

**Success metric:** Users return for their second trip.

---

## V3 — Monetization *(Month 3+)*
Goal: first euros of revenue.

- [ ] Freemium model — 1 free trip/month, then ~9€/month
- [ ] Stripe integration
- [ ] Affiliate revenue — Booking.com, Skyscanner
- [ ] Premium features — multi-city trips, group planning, offline PDF export

**Success metric:** First paying user.