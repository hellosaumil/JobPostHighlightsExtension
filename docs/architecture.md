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
TITLE | SALARY | TEAM | LOCATION | EXPERIENCE | ROLE FOCUS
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
    B --> C["Load stage_1.md + stage_2.md\ninto memory cache"]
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

| Score Range | Category       | Criteria                                                                       |
| ----------- | -------------- | ------------------------------------------------------------------------------ |
| 4.5–5.0     | **Full Match** | Strong alignment, Senior/Mid-Senior title, all hard requirements met           |
| 2.0–4.0     | **Semi Match** | Staff+ title (cap 4.0), missing preferred skills (cap 3.5), vague JD (cap 3.5) |
| 0           | **No Match**   | Any hard requirement fails                                                     |

### Hard Requirements (Score 0 if any apply)

- **Missing Python** — Python is not a primary required language (polyglot OK if Python explicitly listed)
- **Location** — Role is outside the US or not Remote
- **Over-Qualified** — Required experience exceeds 7 years (Bachelor's + 7y = Semi-match at best)
- **Wrong Focus** — Frontend, Mobile, Embedded, Hardware, Firmware, RF/Wireless, Connectivity, or Kernel/Driver roles

### Ollama Pipeline: System One Hybrid Decision Flow

When using the **Ollama** provider, Stage 2 uses a hybrid decision architecture:

```mermaid
flowchart LR
    A["Raw / Pre-parsed JD"] --> B["extractOllamaFacts()\n/api/chat (Selected Chat Model)\nOutputs FACTS_SCHEMA"]
    B --> C{"tev1:0.8b\navailable?"}
    C -->|"Yes (Primary)"| D["scoreWithSystemOne()\n/v1/systemone (tev1:0.8b)\nMulti-question: score + 3 choices\n~0 output tokens"]
    C -->|"No (Fallback)"| E["scoreFromFacts() + synthesizeOllamaSummary()\nDeterministic JS rules + /api/chat synthesis"]
    D --> F["Structured JSON Result + Confidences"]
    E --> F
```

1. **Step 1 (Fact Extraction)**: Chat-capable models (`phi4-mini:3.8b`, `deepseek-r1:8b`, etc.) extract structured facts using `FACTS_SCHEMA`.
2. **Step 2 (Decision Scoring)**: `tev1:0.8b` via `/v1/systemone` answers 4 decisions in a single call:
   - `relevance`: Continuous score 0–5 evaluated against candidate profile criteria.
   - `role_focus`: Primary engineering focus (backend, frontend, ML/AI, data, infra/devops, etc.).
   - `match_type`: Overall alignment status (`full_match`, `semi_match`, `no_match`).
   - `seniority`: Seniority assessment (`junior_mid`, `senior`, `staff_plus`).
3. **Graceful Fallback**: If `tev1:0.8b` is not installed or the endpoint is unavailable, the pipeline falls back seamlessly to deterministic code scoring (`scoreFromFacts`) and chat synthesis (`synthesizeOllamaSummary`).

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
| Stage 1 | Gemini Cloud / Ollama   | `STAGE1_CLOUD`      | Uncapped   | Now parses full page to prevent missing data  |
| Stage 1 | Hybrid refinement       | —                   | 10,000     | Slices via `processedCount` offset            |
| Stage 2 | On-Device               | `STAGE2_ON_DEVICE`  | 6,000      | ~1.5K tokens                                  |
| Stage 2 | Gemini Cloud            | `STAGE2_DEFAULT`    | 10,000     | ~2.5K tokens                                  |
| Stage 2 | Ollama                  | `STAGE2_OLLAMA`     | 4,000      | `num_predict: 400` (Stage 1), `800` (Stage 2) |

`smartTruncate()` cuts at the last newline boundary before the limit — never mid-sentence.
