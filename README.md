# Day 25 — AI Shark Tank Simulator

## Task Overview
Built a complete AI-powered Shark Tank Simulator as a single self-contained HTML/CSS/JS web application. The app lets a founder pitch a startup idea to 5 distinct AI "shark" judges, answer investor questions, receive a scorecard, get an investment verdict with valuation/funding recommendations, and track pitches on a persistent leaderboard.

## What Was Built
- **Startup Input Form** — captures name, tagline, problem, solution, target market, business model, traction, funding ask, equity offered, and team background.
- **5 AI Shark Judges** (Numbers, Market, People, Product, Wildcard) — each with a distinct persona, asking dynamically personalized questions based on the founder's input.
- **Q&A Round** — founder answers each shark's questions directly in-app.
- **Startup Scorecard** — scores across 5 criteria: Market Size, Team, Product, Traction, Financials & Answers (out of 10 each).
- **Investment Decision Engine** — each shark independently decides IN/OUT with a reasoned explanation, based on the scorecard.
- **Valuation & Funding Recommendation** — auto-calculated from the funding ask, equity offered, and average shark score.
- **Leaderboard** — persists across sessions using browser localStorage, ranks all simulated pitches by average score.
- **Downloadable Pitch Report** — full Q&A transcript, scorecard, and verdict exported as a `.txt` file.

## Tech Stack
- Pure HTML, CSS, and vanilla JavaScript — no external libraries or CDN dependencies.
- Fully client-side; no data leaves the browser (leaderboard stored in localStorage).

## Files in This Folder
- `ai-shark-tank-simulator.html` — the complete application
- `day25.md` — this file
- Screenshots of the simulation flow (form → questions → scorecard → verdict → leaderboard)
- Sample generated pitch report (`.txt`)

## Key Learnings
- Designing multi-persona AI simulations requires distinct question templates per "character" to feel authentic rather than repetitive.
- A deterministic-but-varied scoring system (seeded pseudo-random + input-based weighting) makes repeated runs feel fair rather than purely random.
- Client-side persistence (localStorage) is enough to deliver a "leaderboard" feature without needing a backend for an MVP demo.
- Breaking a complex simulation into a step-based wizard (form → questions → scorecard → decision → leaderboard) makes a single-file app much easier to navigate.
