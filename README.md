# JTBD Interview Assistant

AI-powered real-time assistant for conducting Jobs-to-Be-Done interviews using the Fogaev v3.3 methodology.

## What it does

- **Real-time speech recognition** — captures respondent answers via Web Speech API
- **AI-guided interview flow** — generates contextual follow-up questions based on JTBD ontology
- **Structured extraction** — automatically extracts 20+ JTBD fields (Core Job, Context, Triggers, Success Criteria, etc.)
- **Block-based interview control** — enforces methodological sequence with guard rails
- **Live JTBD card** — visual real-time extraction of interview insights

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Browser (Chrome)                   │
├──────────────┬──────────────────┬────────────────────┤
│  Web Speech  │   Interview UI   │   JTBD Card Panel  │
│  API (STT)   │   (7-step flow)  │   (live extraction) │
├──────────────┴──────────────────┴────────────────────┤
│              State Management Layer                    │
│  transcript[] · card{} · currentBlock · detectedJobs  │
├──────────────────────────────────────────────────────┤
│              Prompt Assembly Engine                    │
│  BASE_PROMPT + BLOCK_PROMPTS[blockId] + context       │
├──────────────────────────────────────────────────────┤
│              OpenAI API (GPT-4o / GPT-4o-mini)        │
│  JSON response: extracted fields + nextQuestion       │
└──────────────────────────────────────────────────────┘
```

## Interview Flow

```
Block 0: Greeting → Block 1: Qualification (6 dynamic slots)
    → Block 2: Navigation (list all solutions & jobs)
        → Block 3: Deep Dive (16 strict-order questions)
            ├── Drill Down (micro-jobs)
            ├── Problems (pain intensity cycles)
            └── Light Deep Dive (shortened for Big/Small Jobs)
        → Block 4: Timeline (previous/next jobs chain)
        → Block 5: Switch (frustration → search → purchase)
        → Block 6: Solution Interview
        → Block 7: Close
```

## Prompt Engineering

The system uses a **layered prompt architecture**:

- **BASE_PROMPT** (~1500 tokens) — JTBD ontology classifier, soft rephrasing patterns, clarification signals
- **BLOCK_PROMPTS** (7 blocks) — block-specific instructions with guard rails
- **BLOCK_CONTEXTS** — metadata (title, duration, goal, AI instruction)
- **Variable substitution** — `{expectedResult}`, `{coreJob}`, etc. filled from live card data

Key innovation: **lexical scoping** — the AI only receives rules for the current block, preventing methodology drift.

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Frontend | HTML5 + Tailwind CDN + vanilla JS |
| Speech | Web Speech API (Chrome) |
| AI | OpenAI GPT-4o / GPT-4o-mini |
| Prompts | Modular JS (BASE + BLOCK layering) |
| Deployment | Static files (no build step) |

## Quick Start

```bash
# Serve locally
python3 -m http.server 8765

# Open in Chrome (required for Web Speech API)
open http://localhost:8765
```

1. Enter your OpenAI API key
2. Select model (GPT-4o recommended)
3. Optionally describe your product context
4. Start interview — click "Start Listening" and begin

## Key Features

- **Interviewer voice filtering** — bag-of-words algorithm strips interviewer's voiced question from speech buffer
- **Field protection** — core JTBD fields (expectedResult, coreJob) are locked once filled
- **Duplicate job detection** — 50%+ word overlap detection prevents duplicate entries
- **Question tracking** — per-block Set tracks asked vs unanswered questions
- **Block transition guards** — minimum 8 questions before allowing Deep Dive exit
- **Export** — one-click Markdown export of full card + transcript

## File Structure

```
├── index.html      # Main UI + JS logic (1660 lines)
├── prompts.js      # Prompt system (587 lines)
└── mic_test.html   # Microphone test utility
```

## Methodology

Based on **Fogaev v3.3 JTBD Interview Framework**:
- Ontology classifier (Context vs Trigger, Result vs Solution, Emotion vs Problem)
- Strict question sequencing with allowed deviations
- Signal detection (switch, problem, orientation work)
- Multi-job interview support with priority selection
