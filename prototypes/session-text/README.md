---
title: Reachy EMT Session Prototype
emoji: 🩺
colorFrom: green
colorTo: gray
sdk: static
pinned: false
hf_oauth: true
short_description: Throwaway text-only prototype of a full practice Session
---

# Session prototype (text only) — THROWAWAY

For [reachy-emt-history#10](https://github.com/spowers42/reachy-emt-history/issues/10).
One self-contained page that runs a whole Session on a real model: settings →
Case generation → Dispatch Summary → interview with the Patient → ending phrase
or button → Field Impression → written Debrief → spoken-Debrief text and Q&A.

The `CORE` script block is the liftable part: code draws, prompts, Case
validation, ending/vitals/impression detection, quote checking and scoring.
The rest of the page is a throwaway shell.

## Run it

- **OpenAI-compatible model (llama.cpp, vLLM, HF router, frontier API):**
  double-click `index.html`, open *Advanced: backends*, pick OpenAI-compatible and
  fill in base URL / model / key. A plain `http://` LAN server works from the
  local file. From an `https://` Space it doesn't (mixed content).
- **Pollen hosted backend (the #9 default):** push this folder to a new static
  Space (the front matter above turns on HF OAuth), open the
  `*.static.hf.space` URL directly, and sign in. You can also paste an HF token
  into the local file; whether the allocator accepts a `file://` origin is untested.

Tester aids: spoiler toggle in *Current state*, *Hidden Case* and
*Patient prompt* tabs, a `+5 min` clock skip, a detector bench, and
*Notes & export*, which copies a full report.
