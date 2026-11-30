# Architecture Guide

## Overview

Job Post Highlights uses a **2-stage AI pipeline** designed to minimize token usage and cost while maximizing scoring accuracy.

```mermaid
flowchart TD
    A["🌐 Raw Page Text\n(5,000–20,000 chars)"] --> B["⚡ STAGE 1: Pre-Extraction\nGoal: Reduce noisy text → 300–800 char\nstructured summary"]
    B --> C{"Gaps?"}
    C -->|"Yes"| D["🔄 Hybrid Refinement\nTargeted re-extraction\n(offset unprocessed text)"]
    D --> E
    C -->|"No"| E["🧠 STAGE 2: Relevance Analysis\nGoal: Score job vs resume,\noutput JSON"]
    E --> F["📊 JSON Output → UI Render"]

    subgraph S1["Stage 1 Routing & Fallback"]
        direction TB
        S1_Route{"Pre-parse setting"}
        S1_Route -->|"Model Provider"| S1C["Cloud / Ollama\n(Strict JSON Schema)"]
        S1_Route -->|"On-Device"| S1A["Prompt API\n(Gemini Nano)"]
        S1A -.->|"unavailable"| S1B["Summarizer API"]
        S1C & S1B -.->|"fallback"| S1D["Regex Cleaner"]
    end

    subgraph S2["Stage 2 Provider Routing"]
        direction TB
        S2A["On-Device\nsummarizeWithOnDevice()"]
        S2B["Gemini Cloud\nsummarizeWithGemini()"]
        S2C["Ollama\nsummarizeWithOllama()"]
    end

    B -.-> S1
    E -.-> S2

    style S1 fill:#1a1a2e,stroke:#4a9eff,stroke-width:2px,color:#fff
    style S2 fill:#1a1a2e,stroke:#10b981,stroke-width:2px,color:#fff
```

---

## Stage 1: Pre-Extraction

**File:** `ai_service.js` → `preParseJobText()`, `extractWithOnDevice()`, `extractWithSummarizer()`
**Prompt:** `prompts/stage_1.md` (loaded at runtime via `getStage1SystemPrompt()`, cached in memory)

Stage 1 condenses raw job page text into a concise structured format that feeds into Stage 2. This reduces token usage and focuses Stage 2 on relevant signals.

### Extracted Fields

```
TITLE | SALARY | TEAM | LOCATION | EXPERIENCE | ROLE FOCUS | DOMAIN
PRIMARY LANGUAGES | REQUIRED SKILLS | PREFERRED SKILLS
KEY RESPONSIBILITIES | ABOUT ROLE
```

### Provider Routing & Fallback

Stage 1 respects the user's explicit **Pre-Extract Provider** setting:

| Priority | Method                          | Function                  | Trigger                                                        |
| -------- | ------------------------------- | ------------------------- | -------------------------------------------------------------- |
| 1a       | **Cloud / Ollama**              | `preParseWithProvider()`  | `preparseProvider === 'modelProvider'`                         |
| 1b       | **On-Device Prompt API**        | `extractWithOnDevice()`   | `preparseProvider === 'ondevice'` & `onDeviceAPI === 'prompt'` |
| 2        | **Summarizer API** (key-points) | `extractWithSummarizer()` | On-device fallback                                             |
| 3        | **Regex Cleaner**               | `cleanJobText()`          | All models/providers fail                                      |

### Hybrid Refinement

After initial extraction, missing critical fields (`salary`, `team`, `keyResponsibilities`, `aboutRole`) trigger a second targeted pass using the **user's selected Model Provider** (Gemini Cloud, Ollama, or On-Device).

```mermaid
flowchart LR
    A["Stage 1 Output"] --> B["detectMissingFields()"]
    B -->|"gaps found"| C["refineStage1WithProvider()\nUses processedCount offset\nto analyze only unread text"]
    C --> D["mergeRefinedFields()\nreplaces/appends refined\nvalues into Stage 1 text"]
    B -->|"no gaps"| E["Pass through"]
    D --> F["Final Stage 1 Output"]
    E --> F
```

This is called from `summarizeJob()` — it isolates sections of the JD containing compensation and other scattered details by sending only the trailing text (based on the `processedCount` offset) to the provider with a strict JSON schema.

### On-Device Session Management

The Gemini Nano session is **pre-warmed at startup** to eliminate the ~25s initialization cost from each evaluation:

```mermaid
flowchart TD
    A["Extension loads"] --> B["initializePrompts()\n(auto-called at module load)"]
    B --> C["Load stage_1.md + stage_2.md\n+ resume.md into memory cache"]
    C --> D["initOnDeviceModel()"]
    D --> E["getOnDeviceAPI()\nresolve LanguageModel or\nwindow.ai.languageModel"]
    E --> F["aiAPI.create()\ntemperature: 0.1, topK: 1\n(greedy decoding)"]
    F --> G["_onDeviceSession\n(persistent base session)"]

    H["Each evaluation"] --> I["_onDeviceSession.clone()\nfresh context, reuses model"]
    I --> J["Extract / Score"]
    J --> K["session.destroy()"]

    style G fill:#10b981,stroke:#10b981,color:#fff
```

Both `sidepanel.js` and `window.js` also call `initOnDeviceModel()` on `DOMContentLoaded` (only when provider is `'ondevice'`) to show init status in the UI.

---

## Stage 2: Relevance Analysis

**File:** `ai_service.js` → `summarizeJob()`, `summarizeWithOnDevice()`, `summarizeWithGemini()`, `summarizeWithOllama()`
**Prompt:** `prompts/stage_2.md` (loaded at runtime via `fetchPrompt()`, cached in memory)

Stage 2 applies the full scoring rubric against the Stage 1 output.

### Scoring Rubric (0–5)

| Score Range | Category       | Criteria                                                                                |
| ----------- | -------------- | --------------------------------------------------------------------------------------- |
| 4.5–5.0     | **Full Match** | Strong alignment, Senior/Mid-Senior title, all hard requirements met                    |
| 2.0–4.4     | **Semi Match** | Staff+ title (cap 4.0), 8–9 yrs / M.S.+7–8 yrs (cap 3.5), missing preferred or vague JD (cap 3.5) |
| 0.1–1.9     | **No Match**   | Minimal overlap; mostly irrelevant stack or domain                                      |
| 0.0         | **No Match**   | Any hard requirement fails                                                              |

> **Domain Bonus:** Adds **+0.3** (never exceeding an active cap or 5.0) for GPU/graphics, pre-silicon emulation, silicon software infra, HPC/compute infra, test/validation/benchmarking/triage infra, CI/CD, developer productivity, observability, or MCP/agentic AI tooling.

### Hard Requirements (Score 0 if any apply)

- **Missing Python** — Python is not a primary required language (polyglot OK if Python is explicitly listed)
- **Location** — Role is outside the US (Remote US-based is allowed)
- **Under-Qualified** — Required experience is 10+ years (or M.S. + 9+ years); ≤7 yrs (or M.S. + 6 yrs) has no penalty
- **Wrong Focus** — Primary deliverable is writing Frontend, Mobile, Embedded, Hardware/RTL, Firmware, RF/Wireless, or Kernel/Driver _code_ (**Exception:** infra, tooling, CI/CD, test/validation, benchmarking, simulation/emulation, regression triage, or agentic systems built _for_ those teams)

### System One Hybrid Decision Flows (Gemini Cloud & Ollama)

Both **Gemini Cloud** and **Ollama** use a two-step System 1 decision architecture by default, returning calibrated probabilities and confidences with zero generated output tokens:

```mermaid
flowchart LR
    A["Raw / Pre-parsed JD"] --> B["Fact Extraction\nextractGeminiFacts() / extractOllamaFacts()\nOutputs FACTS_SCHEMA"]
    B --> C{"Decision Model\navailable?"}
    C -->|"Gemini: gemini-decision-1"| D1["scoreWithGeminiDecision()\nPOST /v1beta/decisions\n~0 output tokens"]
    C -->|"Ollama: tev1:0.8b"| D2["scoreWithSystemOne()\nPOST /v1/systemone\n~0 output tokens"]
    C -->|"Fallback / 'none'"| E["Fallback Scoring\nGemini: stage_2.md prompt\nOllama: scoreFromFacts() + synthesis"]
    D1 & D2 & E --> F["Structured JSON Result + Confidences"]
```

1. **Step 1 (Fact Extraction)**: Extracts structured facts (`FACTS_SCHEMA`, including `domain`) via `geminiGenerateContent()` or Ollama `/api/chat`.
2. **Step 2 (Decision Scoring)**: `gemini-decision-1` (`/v1beta/decisions`) or `tev1:0.8b` (`/v1/systemone`) answers 4 questions in a single forward pass:
   - `relevance`: Continuous score 0–5 evaluated against `DEFAULT_RESUME_PROFILE` criteria.
   - `role_focus`: Primary engineering focus (`backend`, `frontend`, `ml_ai`, `data`, `infra_devops`, `mobile`, `embedded_hw`, `other`).
   - `match_type`: Overall alignment status (`full_match`, `semi_match`, `no_match`).
   - `seniority`: Seniority assessment (`junior_mid`, `senior`, `staff_plus`, `unclear`).
3. **Resilience & Fallback**: All Google REST calls (`models`, `generateContent`, `decisions`) enforce a **5s per-request timeout** with **2 automatic retries** on timeouts, network errors, or HTTP `429`/`5xx` via `geminiFetchWithRetry()`. If `gemini-decision-1` is unavailable or set to `'none'`, Gemini falls back to `stage_2.md` prompt scoring (with `thinkingConfig.thinkingLevel`); if `tev1:0.8b` is unavailable, Ollama falls back to `scoreFromFacts()` + `synthesizeOllamaSummary()`.

### Template Variables

`fetchPrompt()` substitutes two placeholders in `stage_2.md`:

- `{{resume}}` — contents of `prompts/resume.md` (single source of truth for the candidate resume)
- `{{pageText}}` — the truncated Stage 1 output

---

## Output JSON Schema

```json
{
  "title": "string",
  "salary": "string",
  "team": "string",
  "expReq": "string",
  "relevanceScore": 0.0,
  "summary": {
    "primaryStatus": {
      "match": "NO-MATCH | SEMI-MATCH | FULL-MATCH",
      "reason": "string (max 15 words)"
    },
    "levelingNote": "string | NULL",
    "fullMatches": ["Category (Tech in JD & Resume)"],
    "partialMissing": ["Gap (Tech in JD, not in Resume)"],
    "uniqueInsight": "string (max 15 words)"
  }
}
```

---

## File Responsibilities

| File                 | Responsibility                                                                                     |
| -------------------- | -------------------------------------------------------------------------------------------------- |
| `ai_service.js`      | All AI logic: Stage 1 & 2 pipeline, session management, hybrid refinement, provider routing        |
| `prompts/stage_1.md` | Stage 1 extraction prompt — field definitions, rules, examples                                     |
| `prompts/stage_2.md` | Stage 2 scoring rubric — injected with `{{pageText}}` and `{{resume}}` at runtime                  |
| `prompts/resume.md`  | Candidate resume profile — single source of truth injected into `stage_2.md`                       |
| `content.js`         | Content script — extracts DOM text from the active job tab (selectors + fallback to `body`)        |
| `background.js`      | Service worker — side panel toggle, pop-out window, Ollama CORS bypass via `declarativeNetRequest` |
| `sidepanel.js`       | Side panel UI controller — model init on load, evaluation flow, result rendering                   |
| `window.js`          | Pop-out window controller — adds tab selector for cross-tab analysis                               |
| `shared.js`          | Shared controller logic: evaluation orchestration, UI rendering, settings, deterministic scoring   |
| `proxy.py`           | Local proxy bridge: forwards browser requests to remote/local Ollama with header & CORS management  |

---

## Context Window Management

| Stage   | Provider                | Constant            | Char Limit | Notes                                         |
| ------- | ----------------------- | ------------------- | ---------- | --------------------------------------------- |
| —       | Content script          | `PAGE_EXTRACT`      | 15,000     | Raw DOM text cap (~3,750 tokens)              |
| Stage 1 | On-Device (Gemini Nano) | `STAGE1_NANO`       | 4,000      | ~1K tokens                                    |
| Stage 1 | Summarizer API          | `STAGE1_SUMMARIZER` | 8,000      | Dynamic via `measureInputUsage()`             |
| Stage 1 | Gemini Cloud / Ollama   | `STAGE1_CLOUD`      | 6,000      | ~1.5K tokens                                  |
| Stage 1 | Hybrid refinement       | —                   | 10,000     | Slices via `processedCount` offset            |
| Stage 2 | On-Device               | `STAGE2_ON_DEVICE`  | 6,000      | ~1.5K tokens                                  |
| Stage 2 | Gemini Cloud            | `STAGE2_DEFAULT`    | 10,000     | ~2.5K tokens (`5s` timeout, `2` retries)      |
| Stage 2 | Ollama                  | `STAGE2_OLLAMA`     | 8,000      | `num_ctx: 8192`, `num_predict: 1024` (Stage 1)|

`smartTruncate()` cuts at the last newline boundary before the limit — never mid-sentence.
