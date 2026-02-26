# PRD: ClaudeFluent ROI Calculator

## Overview

A single-page, interactive ROI calculator that helps a product marketer (see `persona.md`) quantify the time and revenue value they'd get from ClaudeFluent. The goal is to convert fence-sitters by making the value concrete and personal — not abstract.

This lives on the ClaudeFluent marketing site as a section or standalone page. It requires no backend. All logic runs in the browser.

---

## Problem

Product marketers visiting ClaudeFluent understand the pain (being blocked by engineering) but struggle to justify the investment — in time, money, or both — without a concrete number. Generic claims like "move faster" don't convert. A personalized dollar figure does.

---

## Goal

Turn a vague "this sounds useful" into "I lose $X/month sitting in backlog. I need this."

---

## User Story

> As a Senior PMM at a SaaS company, I want to see how much time and money I'm losing to dev dependency, so I can justify investing in ClaudeFluent to myself (and possibly my manager).

---

## Inputs (User-Adjustable Sliders or Number Fields)

Keep it to 4–5 inputs max. Fewer = more completion. Pre-fill with realistic defaults.

| Input | Label | Default | Notes |
|---|---|---|---|
| 1 | Dev tickets I submit per month that get blocked or delayed | 6 | Slider: 1–20 |
| 2 | Average days I wait per blocked ticket | 14 | Slider: 3–60 |
| 3 | My hourly rate (or annual salary ÷ 2000) | $75 | Text input |
| 4 | Hours I spend on follow-up, revisions, and re-briefing per ticket | 3 | Slider: 0–10 |
| 5 | How many launches per quarter are slowed down by dev dependency | 2 | Slider: 1–8 |

---

## Outputs (Auto-Calculated, Update in Real Time)

Display 3–4 bold, scannable results. No charts. Just numbers with labels.

| Output | Formula | Example |
|---|---|---|
| Hours lost per month to dev dependency | (tickets × hours on follow-up) + (tickets × wait days × 0.25 overhead) | 32 hrs/mo |
| Dollar value of time lost per month | Hours lost × hourly rate | $2,400/mo |
| Dollar value per year | Monthly × 12 | $28,800/yr |
| Experiments you're not running per quarter | Blocked tickets ÷ 3 (assumed experiments per project) | 2 experiments/qtr |

---

## Conversion Hook

Below the results, show:

> **ClaudeFluent costs $X.** At your current loss rate, it pays for itself in [X days].**
> [Reserve Your Spot →]

The payback calculation: `Cost of ClaudeFluent ÷ (dollar value lost per month)` = months to break even. Display as days if < 30, months if > 30.

---

## Design Requirements

- Matches the existing dark navy ClaudeFluent design system (`--navy`, `--blue`, `--navy-card`)
- Inputs use sliders with live value display, not dropdowns
- Results update instantly as sliders move (no submit button needed)
- Mobile responsive — sliders work on touch
- One clear CTA below results — same "Reserve Your Spot" button as rest of site
- Optional: include a "share your results" or "email me this" hook to capture leads

---

## Out of Scope (v1)

- Backend/database — no storing results
- Multi-persona modes (just PMMs for now)
- PDF export
- Team/manager-view mode
- Integration with email capture (nice to have in v2)

---

## Success Metrics

- % of visitors who interact with the calculator (target: >40% of page visitors)
- % of calculator users who click the CTA (target: >20%)
- Qualitative: do sales/cohort conversations reference "I ran the calculator"?

---

## Open Questions

1. What is the current price of ClaudeFluent? (Needed for payback calculation)
2. Should this be a dedicated `/roi` page or embedded in the main page as a section?
3. Do we want email capture at the end ("Send me my results") as an opt-in lead gen play?
4. Should results be framed as "you're losing X" (loss aversion) or "you could save X" (gain framing)? Recommend testing both — default to loss aversion (typically converts better).
