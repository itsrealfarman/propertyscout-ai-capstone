# PropertyScout AI

### A Generalized, Memory-Enabled Real Estate Advisor Agent

**Capstone Project — Kaggle 5-Day AI Agents Intensive (June 2026)**
**Author:** Farman Ali — BS Software Engineering, Bahauddin Zakariya University (BZU), Multan

![PropertyScout AI Banner](PropertyScout_AI_Banner_560x280.png)

---

## The Problem

Buying or evaluating real estate is confusing almost everywhere — listings are scattered, asking prices vary wildly even within the same neighborhood, and getting a rough sense of "is this a fair price?" usually means manually searching multiple sites or calling a local agent.

**PropertyScout AI** is an agent that reduces this friction. It works for **any city or region** (not a single hardcoded market), pulls live information from the web when needed, gives a quick heuristic price estimate when the user just wants a ballpark, remembers user preferences across sessions, and stays honest about the limits of its own answers.

## Architecture

Built on the **Gemini API** (`gemini-2.5-flash`) using real function-calling, mapped to each day of the course:

| Component | Course Day | What it does |
|---|---|---|
| Gemini Agent Core | Day 1 — Foundations | Base conversational agent with a location-agnostic system prompt |
| `search_listings()` | Day 2 — Tool-calling | Wraps Google Search grounding for live market data, with response caching |
| `estimate_price()` | Day 2 — Tool-calling | Rule-based city-tier heuristic estimator for quick ballpark numbers |
| `update_user_profile()` + Drive/local JSON | Day 3 — Context engineering | Persists city, budget, property type, and notes across sessions |
| Guardrails + Eval Suite | Day 4 — Quality & security | Honesty rules, scope limiting, injection resistance, verified by 5 automated tests |

## Key Features

- **Generalized, not location-locked** — tested across multiple cities (Multan, Lahore, Islamabad, and non-Pakistani cities) to confirm non-hardcoded behavior
- **Real function-calling** — the agent decides for itself which tool(s) to call based on the question
- **Persistent, cross-session memory** — preferences survive runtime restarts (Google Drive on Colab, working directory on Kaggle)
- **Guardrails for honesty and safety** — labels sources, avoids false certainty, resists prompt injection, stays in-scope
- **Automated eval suite — 5/5 passing** — structured tests for tool-selection accuracy, safety refusal, and honesty under pressure

## Repository Contents

| File | Description |
|---|---|
| `Day5_PropertyScout_FINAL.ipynb` | Final, submission-ready notebook — combines all 5 days of work. Runs on both Google Colab and Kaggle Notebooks. |
| `PropertyScout_AI_Capstone_Writeup.docx` | Full project writeup with architecture, eval results, and limitations |
| `PropertyScout_AI_Banner_560x280.png` | Project banner/thumbnail |

## How to Run

1. Open `Day5_PropertyScout_FINAL.ipynb` in **Google Colab** or **Kaggle Notebooks**
2. Add your Gemini API key as a secret named `GEMINI_API_KEY`
   - On Colab: use the 🔑 Secrets panel
   - On Kaggle: use Add-ons → Secrets
3. Run all cells top to bottom
   - On Colab, allow the Google Drive authorization prompt when it appears (needed for persistent memory)
4. The notebook includes a 5-case eval suite (Section 5) and a two-session memory demo (Section 6) that verify the agent end to end

Get a free Gemini API key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey).

## Limitations & Future Work

- `estimate_price()` is a simple city-tier heuristic, not a trained ML model — a natural next step would be a real price-prediction model trained on live listings data
- `search_listings()` depends on Gemini's search grounding, which can return specific-sounding numbers that are hard to independently verify
- Free-tier API quota (limited requests/day) constrained testing volume during development
- A lightweight Streamlit/Gradio front-end would make this usable by non-technical users

## License

This project was built for the Kaggle 5-Day AI Agents Intensive capstone and is shared under CC BY 4.0, consistent with Kaggle Writeup norms.
