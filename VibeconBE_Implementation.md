# VibeconBE Integration Documentation

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [Architecture](#2-architecture)
3. [Modes of Operation](#3-modes-of-operation)
4. [Prompts Reference](#4-prompts-reference)
5. [Inbuilt Processes](#5-inbuilt-processes) *(5.1–5.8 browser/HITL/chat; 5.9 Product Context Auto-Discovery; 5.10 SSE Streaming)*
6. [Trace System](#6-trace-system)
7. [API Reference](#7-api-reference)
8. [Configuration & Environment](#8-configuration--environment)
9. [Browser Agent Trace Internals — Source Code Walkthrough](#9-browser-agent-trace-internals--source-code-walkthrough)
10. [Sending Traces to an External Vibe-Coded Project (Emergent)](#10-sending-traces-to-an-external-vibe-coded-project-emergent)

---

## 1. Product Overview

### What It Is

A modular, AI-powered browser automation platform that uses vision-based AI models (Gemini Computer Use, Ollama, OpenRouter) to interact with live websites. It can identify UI bugs, audit UX quality, automate general web tasks, and extract/compare pricing data — all through a real Chromium browser controlled by an AI agent.

### What It Does

| Capability | Description |
|---|---|
| **UI Bug Finding** | Scans websites for mechanical friction (broken buttons, overlapping elements, dead-end flows) and drafts cold outreach emails |
| **UX Reviewing** | Conducts heuristic UX evaluation using Nielsen's 10 Usability Heuristics + Trust/Conversion lens |
| **General Web Automation** | Conversational agent that can perform arbitrary web tasks with human-in-the-loop safety checks |
| **Price Comparison** | Navigates multiple provider websites, extracts structured pricing data, and synthesizes comparison insights |

### How It Works (High Level)

```
User Input (URL / Task / Image)
        |
        v
FastAPI Server creates Session + Browser
        |
        v
Selected Mode runs with AI Agent (Gemini / Ollama / OpenRouter)
        |
        v
Agent receives screenshots/text --> decides actions
        |
        v
Browser executes actions (click, type, scroll, navigate)
        |
        v
Results streamed via SSE to frontend (live screenshots, logs)
        |
        v
Self-validation loop filters standard practices from genuine issues
        |
        v
Session completes with report / email / findings
```

### Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.11+, FastAPI, Uvicorn |
| Browser | Playwright (Chromium), playwright-stealth |
| AI Providers | Gemini 2.5 Computer Use, Ollama (local/cloud), OpenRouter |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS |
| Communication | SSE (Server-Sent Events), async message queues |
| Web Search | Ollama Cloud web search API, DuckDuckGo (fallback) |

---

## 2. Architecture

### File Structure

```
Browser automation experiment/
|-- server.py               # FastAPI/Uvicorn entry point, serves frontend + API
|-- api.py                  # REST + SSE API endpoints under /api/v1/
|-- session_manager.py      # Session lifecycle, trace collection, trace pushing
|-- browser.py              # Playwright browser controller, anti-detection, action execution
|-- gemini_agent.py         # Gemini Computer Use agent loop
|-- ollama_agent.py         # Ollama/text-based agent loop (no vision, uses page text)
|-- openrouter_client.py    # OpenRouter API integration (vision + chat)
|-- gemini_key_pool.py      # API key rotation pool (auto-rotates on 429)
|-- prompts.py              # Central prompt library (all system prompts, templates, validation)
|-- skills.py               # Skill discovery system (scans .agents/skills/)
|-- site_scraper.py         # Sitemap fetching + page text extraction
|-- main.py                 # CLI entry point (interactive mode)
|
|-- modes/
|   |-- __init__.py         # Mode registry (maps mode names to classes)
|   |-- base_mode.py        # Abstract base class (shared I/O, tracing, vision, web search, chat)
|   |-- ui_bug_finder.py    # Mode 1: 3-phase verification pipeline
|   |-- ux_reviewer.py      # Mode 2: Multi-pass UX evaluation
|   |-- extended_agent.py   # Mode 3: General-purpose web agent with HITL
|   |-- price_comparator.py # Mode 4: Multi-site price extraction
|
|-- config/
|   |-- providers.yaml      # Provider list (medical diagnostics vertical)
|   |-- providers_schema.py # YAML schema + loading logic
|
|-- frontend/               # React/TypeScript UI
|-- .agents/skills/         # Installable skill files (ux-designer, product-designer, ux-audit)
```

### Session Lifecycle

```
POST /api/v1/sessions
        |
        v
SessionManager.create()  -->  Session object initialized
        |                      (queues, traces list, status="initializing")
        v
Browser starts (if URL provided)
        |
        v
Mode class instantiated --> mode.run() spawned as asyncio.Task
        |
        v
Session.status = "running"
        |
        v
Agent loop executes (screenshot -> decide -> act -> repeat)
        |
        v
Output validated via self-validation loop
        |
        v
Chat mode entered (post-task follow-up)
        |
        v
Session.status = "done" | "error" | "cancelled"
        |
        v
Trace pusher flushed, browser closed, stream_end emitted
```

### Session Object Fields

```python
session_id: str               # UUID
mode: str                     # "ui_bug_finder" | "ux_reviewer" | "extended_agent" | "price_comparator"
status: str                   # "initializing" | "running" | "waiting_for_input" | "done" | "error" | "cancelled"
send_queue: asyncio.Queue     # Agent -> Frontend (SSE stream reads from this)
recv_queue: asyncio.Queue     # Frontend -> Agent (HITL messages)
start_url: Optional[str]
task: str
model: str                    # e.g. "gemini-2.5-pro", "llama3.3", etc.
provider: str                 # "gemini" | "ollama" | "openrouter"
environment: str              # "local_headed" | "local_headless" | "docker_cdp" | "cloud"
enable_web_search: bool
file_bytes: Optional[bytes]   # Uploaded image
file_mime: Optional[str]
enabled_skills: Optional[List[str]]  # None = all skills active
single_finding: bool          # Outreach-focused single-finding mode
product_context: Optional[dict]  # {"product_name": str, "target_audience": str, "core_value": str}
                                 # None = not set; auto-discovery fills this at run time
browser: Optional[BrowserController]
traces: List[dict]            # All collected trace events (in-memory)
trace_queue: asyncio.Queue    # For async push to external endpoint
trace_push_url: Optional[str] # External webhook URL
trace_push_mode: str          # "webhook" | "realtime"
```

---

## 3. Modes of Operation

### Mode 1: UI Bug Finder (`ui_bug_finder`)

**Purpose:** Identify mechanical friction points and draft cold outreach emails.

**Input:** URL or uploaded screenshot image.

**Pipeline:**

```
Phase 1 - Candidate Extraction (Vision Model)
   |  Feed screenshots to Gemini with UI bug finder prompt
   |  Extract 0-3 candidate issues as structured JSON
   |  Each candidate: finding, action_blocked, mechanical_consequence,
   |                  fix_result, search_query, business_defense, cot_reasoning
   v
Phase 2 - Web Search Verification
   |  For each candidate, run the search_query against Ollama web search API
   |  Collect evidence on whether the pattern is standard industry practice
   v
Phase 3 - Validation + Email Draft (Vision Model)
   |  Re-evaluate candidates with search evidence through Judgment Framework
   |  Classify each: VALIDATED | REJECTED | UNCERTAIN
   |  Draft cold outreach email for the single best finding
   |  Or output NO_VALID_FINDING if all rejected
   v
Self-Validation Loop (if browser path)
   |  Extract findings -> web search each -> verdict (PASS/FAIL)
   |  If FAIL: re-explore with guidance, repeat pipeline
   |  If PASS: emit final report
   v
Output: Email payload or NO_VALID_FINDING
```

**Falls back** to a legacy single-pass prompt if Phase 1 structured extraction fails.

---

### Mode 2: UX Reviewer (`ux_reviewer`)

**Purpose:** Comprehensive UX heuristic evaluation with trust/conversion analysis.

**Input:** URL (or screenshot for static analysis).

**Pipeline:**

```
Phase 1 - Exploration (Agent Loop)
   |  Agent navigates site (5-8 pages minimum)
   |  Collects viewport + full-page screenshots
   |  Triggers lazy content via scrolling
   |  Pages: landing, nav items, primary flow, forms, secondary pages, footer
   v
Phase 1.5 - Industry Context (Web Search, optional)
   |  Search for industry standards relevant to this site type
   v
Phase 2 - Synthesis (Vision Model)
   |  Feed ALL screenshots + industry context to Gemini
   |  Output: Structured Markdown report
   |  Sections: Executive Summary, Findings (UX Issue + Trust/Conversion Impact
   |            + Severity + Compared To), Conversion Flow Analysis,
   |            Accessibility, What's Working Well, Pages Evaluated
   v
Phase 3 - Self-Validation
   |  Extract findings from report
   |  Web search each finding for standard practice verification
   |  Verdict: PASS (genuine issues) or FAIL (standard practices)
   v
Phase 4 - Revisit (if FAIL)
   |  Re-explore with specific guidance from validation
   |  Repeat Phases 2-3 until PASS or no guidance
   v
Phase 5 - Post-Task Chat Loop
   |  Report complete, enter conversational mode
   |  User can ask follow-up questions
   |  Agent has [BROWSE: url] and [SEARCH: query] tools
   v
Output: Markdown report + interactive chat session
```

**Single Finding Mode** (`single_finding=true`): Uses `SINGLE_FINDING_SYNTHESIS_PROMPT` instead of the full multi-finding report. Produces a focused report on the ONE most impactful issue for outreach purposes.

---

### Mode 3: Extended Agent (`extended_agent`)

**Purpose:** General-purpose web automation with human-in-the-loop.

**Input:** Task description + optional URL.

**Pipeline:**

```
Exploration Pass
   |  Run Gemini Computer Use or Ollama/OpenRouter text agent
   |  Agent loops until it declares done or encounters a blocker
   |  Safety checks pause and ask user before proceeding
   |  HITL: agent can ask clarification questions
   v
Self-Validation (if URL provided)
   |  Validate output for genuine findings
   |  PASS -> proceed to chat
   |  FAIL -> re-run with guidance
   v
Post-Task Chat Loop
   |  Conversational session with full context
   |  User can ask questions, agent can browse/search on demand
   v
Output: Task result + chat history
```

---

### Mode 4: Price Comparator (`price_comparator`)

**Purpose:** Extract and compare pricing across multiple provider websites.

**Input:** Search term + provider list (YAML config or frontend override).

**Pipeline:**

```
For each provider (concurrent):
   |
   |  1. Sitemap Discovery - Fetch /sitemap.xml, filter by relevance
   |  2. Agent-Driven Search - Navigate site, search for test/service
   |  3. Structured Extraction - Feed screenshots/text to Gemini
   |     Output JSON: test_name, price, home_collection, TAT,
   |                  parameters, sample_type, prep, package_inclusions,
   |                  discounts, report_format, accreditation
   v
Synthesis
   |  Aggregate results across providers
   |  Generate 6-10 comparison insights
   |  (best value, most comprehensive, fastest TAT, convenience, etc.)
   v
Output: Comparison report with structured data
```

---

## 4. Prompts Reference

### 4.1 Behavioral Foundation Prompts

#### `WEB_BROWSING_SKILLS`
Injected into all agent tasks. Defines 7 behavioral rules:
1. **ALWAYS scroll full page** before navigating away (the #1 rule)
2. **Never give up** after one look — scroll 3-5 screenfuls minimum
3. **Use site search** with varied terms before scrolling endlessly
4. **Navigate like a human** — menus, filters, pagination, breadcrumbs
5. **Recovery strategies** — scroll to reveal, retry with alternatives, wait for dynamic content
6. **Prioritized approach** — Search > Navigate > Scroll > Paginate > Refine
7. **Common pattern recognition** — e-commerce, search engines, content sites, forms

#### `JUDGMENT_CHAIN_OF_THOUGHT`
7-step meta-reasoning framework that gates every finding:

| Step | Gate | Action if Failed |
|---|---|---|
| 0 | Coverage Check | "Have I seen enough of this site?" — scroll and visit more pages first |
| 1 | Establish Baseline | "What's normal for this industry?" — identify standard patterns |
| 2 | Standard Practice Check | "Do 3+ competitors do this?" — if yes, ELIMINATE |
| 3 | Business Intent Check | "Is this friction intentional?" — if PM can defend it, ELIMINATE |
| 4 | User Failure vs. Effort | "Does user FAIL or just work harder?" — only flag failures |
| 5 | Steelman the Defense | Argue AGAINST yourself — if you can't counter, ELIMINATE |
| 6 | Novelty Filter | "Would a PM be surprised?" — generic = ELIMINATE |
| 7 | Final Severity | Critical / Major / Minor (only for survivors) |

**Key principle:** "Returning ZERO findings is a valid, respectable outcome."

---

### 4.2 Mode-Specific Prompts

#### UI Bug Finder Prompts

**`UI_BUG_FINDER_CANDIDATE_PROMPT`** (Phase 1)
- Persona: "Product Fixer" analysing screenshots for mechanical friction
- Analyses MULTIPLE pages and scroll positions
- Handles full-page screenshots (explains top=above-fold, bottom=requires-scroll)
- Must apply all 7 Judgment Framework gates before including a candidate
- Output: JSON array of 0-3 candidates, each with:
  - `finding`, `action_blocked`, `mechanical_consequence`, `fix_result`
  - `search_query` (must verify standard practice, not confirm problem)
  - `business_defense` (strongest PM defense — not a strawman)
  - `cot_reasoning` (step-by-step through all 7 gates)

**`UI_BUG_FINDER_VERIFY_PROMPT`** (Phase 3)
- Re-evaluates candidates WITH web search evidence
- Classifies each: VALIDATED / REJECTED / UNCERTAIN
- Selects single best candidate (VALIDATED > UNCERTAIN > never REJECTED)
- Drafts cold outreach email using Fixer Framework (75-100 words)
- Output: Email (Subject + body) or `NO_VALID_FINDING`

**`UI_BUG_FINDER_SYSTEM_PROMPT`** (Legacy fallback)
- Single-pass version combining extraction + email draft
- Same Judgment Framework, same email format
- Used when structured Phase 1 extraction fails

#### UX Reviewer Prompts

**`UX_REVIEWER_SYSTEM_PROMPT`** (Synthesis)
- Persona: Elite Senior Product Manager, dual-lens evaluation
- Lens 1: UX Quality (Nielsen's 10 Usability Heuristics)
- Lens 2: Trust & Conversion Impact (Hook > Value > Proof > Action flow)
- Automatic exclusions list (standard patterns that must never be flagged)
- Finding structure: UX Issue + Trust/Conversion Impact + Severity + Compared To
- Coverage disclosure required (which pages evaluated, which failed)
- Output: Full Markdown report with Executive Summary, Findings, Conversion Flow Analysis, Accessibility, What's Working Well, Pages Evaluated

**`UX_EXPLORATION_TASK_TEMPLATE`** (Phase 1)
- Agent task to systematically explore the site
- Must visit: landing page, main nav items, primary user flow, interactive elements, secondary pages, footer
- Must scroll deeply on every page
- Minimum 5-8 pages before stopping

**`SINGLE_FINDING_SYNTHESIS_PROMPT`** (Outreach mode)
- Identifies the ONE most impactful issue
- Uses "Compared to What" test and Hook > Value > Proof > Action framework
- Output: Single Finding Report (The Issue, What's Happening, What It Costs, Why a Visitor Leaves, Compared To, Pages Evaluated)

#### Extended Agent Prompts

**`EXTENDED_AGENT_TASK_TEMPLATE`** (referenced in `wrap_task_with_skills`)
- Prepends WEB_BROWSING_SKILLS + JUDGMENT_CHAIN_OF_THOUGHT + optional UX Audit skill
- Handles CAPTCHA/paywall/ambiguity via HITL (`{"status": "blocked", "question": "..."}`)

#### Ollama Agent Prompts

**`SYSTEM_PROMPT`** (in `ollama_agent.py`)
- Text-based agent that receives page text + title (no vision)
- Must respond with JSON `{"actions": [...]}` array
- Available actions: `navigate`, `click_at_text`, `click_at_selector`, `type_text`, `scroll`, `go_back`, `wait`, `done`
- Includes WEB_BROWSING_SKILLS and JUDGMENT_CHAIN_OF_THOUGHT

**`OLLAMA_CHAT_SYSTEM_PROMPT`** (via `get_ollama_chat_system_prompt`)
- Conversational UX analyst for post-task follow-up
- Standard practice awareness (must verify before calling something a pain point)
- Tools: `[BROWSE: url]` and `[SEARCH: query]`

#### Price Comparator Prompts

**`get_price_extraction_task_prompt()`** — Per-site agent instructions to navigate and search for pricing data

**`get_price_structured_extraction_prompt()`** — Extracts structured JSON: test_full_name, test_price, home_sample_collection, turnaround_time, parameters_included, sample_type, preparation_instructions, package_inclusions, discounts_offers, report_format, additional_info

**`get_price_synthesis_prompt()`** — Generates 6-10 comparison insight bullets across all providers

#### Cross-Mode Validation Prompts

**`FINDING_EXTRACTION_PROMPT`**
- Extracts individual findings from any analysis output
- Generates web search queries to verify standard practice
- Output: JSON array of `{finding, search_query}`

**`SELF_VALIDATION_PROMPT`**
- Strict internal quality gate with 8 evaluation rules:
  1. Standard Practice — 3+ competitors use same pattern? REJECT
  2. Missing Evidence Default — no search results + matches known patterns? REJECT
  3. Exclusion List Override — annotated exclusion match? REJECT immediately
  4. Purposeful Friction — PM can defend with business reason? REJECT
  5. Mechanical Failure vs. Effort — user just works harder? REJECT
  6. Novelty — PM wouldn't be surprised? REJECT
  7. Revenue Impact — vague connection to lost conversions? REJECT
  8. Relevance — off-topic? REJECT
- Output: JSON `{verdict, valid_findings, rejected_findings, guidance}`

---

### 4.3 Skill Enrichment

Prompts are dynamically enriched with installed skills from `.agents/skills/`:

| Skill ID | File | Used By |
|---|---|---|
| `ux-designer` | `.agents/skills/ux-designer/AGENTS.md` | UX Reviewer, Chat |
| `product-designer` | `.agents/skills/product-designer/SKILL.md` | UI Bug Finder, UX Reviewer, Chat |
| `ux-audit` | `.agents/skills/ux-audit/SKILL.md` + `references/walkthrough-checklist.md` | UX Reviewer, Extended Agent, Chat |

Skills are toggled via the `enabled_skills` session parameter. `None` = all active.

---

## 5. Inbuilt Processes

### 5.1 Browser Anti-Detection

**playwright-stealth** patches 18+ headless-detection vectors:
- `webdriver` navigator property
- `plugins` / `mimeTypes` arrays
- WebGL features
- `chrome.runtime` API (custom-enabled)
- Permissions API, Codec support, iframe detection, DevTools detection

**Realistic HTTP headers:**
```
User-Agent: Chrome/131.0.0.0 (macOS)
Sec-CH-UA: "Google Chrome";v="131"
Sec-CH-UA-Mobile: ?0
Sec-CH-UA-Platform: "macOS"
Accept-Language: en-US,en;q=0.9
```

**Human-like behavior:**
- Random delays before/after actions (50-250ms)
- Mouse movement via Bezier curves with overshoot/correction (3-6 steps)
- Variable typing speed (30-90ms per keystroke)
- Coordinate jitter (+/-2px)
- Scroll magnitude jitter (+/-50px)

**Browser launch args:**
- `--disable-blink-features=AutomationControlled`
- `--disable-infobars`
- `--no-first-run`
- `--disable-component-update`

### 5.2 Action Execution

All actions go through `BrowserController.execute_action()`:

| Action | Parameters | Behavior |
|---|---|---|
| `navigate` | url | `goto(url, wait_until="domcontentloaded")` + 1s settle |
| `click_at` | x, y | Denormalize from Gemini's 0-999 range, jitter +/-2px, Bezier mouse move, click |
| `type_text_at` | x, y, text, press_enter, clear_before_typing | Click target, optional Ctrl+A clear, type with 30-90ms per key |
| `hover_at` | x, y | Bezier arc mouse movement |
| `scroll_document` | direction | +/-500px +/- jitter |
| `scroll_at` | x, y, direction, magnitude | Scroll specific element |
| `key_combination` | keys | e.g., Meta+A, Ctrl+C |
| `drag_and_drop` | x, y, destination_x, destination_y | 10-20 smooth steps |
| `go_back` / `go_forward` | — | Browser history navigation |
| `switch_tab` | index | Activate tab (-1 = newest) |
| `close_tab` | — | Close active, fall back to previous |
| `list_tabs` | — | All open tabs (URL, is_active) |
| `wait_5_seconds` | — | Pure delay |

**Coordinate denormalization:** Gemini Computer Use returns coordinates in 0-999 normalized range. `denormalize_x/y()` converts to actual pixel positions: `int(coord / 1000 * screen_dimension)`.

### 5.3 Tab Management

- Event-driven via `context.on("page", _on_new_page)`
- No auto-switch on popups/ad overlays/OAuth windows
- Agent must explicitly call `switch_tab` to change focus
- `tab_count()` reports current number of open tabs

### 5.4 Lazy Content Triggering

`BrowserController.trigger_lazy_content()`:
- Scrolls page one viewport height (900px) at a time
- Triggers Intersection Observer, `loading="lazy"`, scroll events
- Re-checks `scrollHeight` after each pass (handles infinite scroll)
- Up to 3 passes until page stops growing
- Returns to top when done

### 5.5 Self-Validation Loop

After agent output, automatic validation:

```
Extract findings from output
        |
        v
For each finding, generate web search query
        |
        v
Run web searches to check if standard practice
        |
        v
Feed findings + search evidence to SELF_VALIDATION_PROMPT
        |
        v
Verdict: PASS or FAIL
        |
   PASS |           | FAIL
        v           v
   Report done    Extract guidance
                    |
                    v
               Re-run agent with guidance
               (targets unexplored pages/flows)
                    |
                    v
               Repeat validation
```

### 5.6 Gemini API Key Rotation

`gemini_key_pool.py` manages multiple API keys:
- Comma-separated keys in `GEMINI_API_KEYS` env var
- On 429 rate limit, rotates to next key
- Tries every key before raising error
- Thread-safe index rotation

### 5.7 Human-in-the-Loop (HITL)

Safety checks and clarification flow:

```
Agent encounters uncertain/risky action
        |
        v
Sends {"type": "safety_check", "prompt": "...", "screenshot": "base64"}
        |
        v
Session status -> "waiting_for_input"
        |
        v
Frontend shows prompt to user
        |
        v
User responds via POST /sessions/{id}/message
  {"type": "safety_response", "decision": "proceed" | "stop"}
        |
        v
Agent resumes or terminates
```

### 5.8 Post-Task Chat Loop

After task completion, sessions enter an interactive chat mode:

**Gemini path:** Uses `_post_task_chat_loop()` with function declarations for `browse_website` and `web_search`, maintaining full conversation context including screenshots.

**Ollama/OpenRouter path:** Uses `_post_task_ollama_chat_loop()` with text-based `[BROWSE: url]` and `[SEARCH: query]` tool patterns parsed via regex.

Chat messages are ephemeral — stored in memory only, cleared when session ends.

### 5.9 Product Context Auto-Discovery

When a session is created without `product_name`, `target_audience`, or `core_value`, every mode attempts to infer this context automatically before beginning its main task.

**How it runs:**

```
Session starts (product_context is None)
        |
        v
_discover_product_context() called in mode.run()
        |
        v
Navigate to start_url (browser already open)
Capture viewport screenshot
Extract page text (title + first 3000 chars)
        |
        v
Call LLM with PRODUCT_CONTEXT_DISCOVERY_PROMPT
(vision path: Gemini with screenshot + text)
(text path: Ollama/OpenRouter with text only)
        |
        v
Parse JSON response:
  {"product_name": "...", "target_audience": "...", "core_value": "..."}
        |
        v
Store in session.product_context
        |
        v
Emit SSE: {"type": "product_context_discovered",
           "product_name": "...", "target_audience": "...", "core_value": "..."}
        |
        v
Frontend sidebar fields auto-populate + Product Context panel expands
```

**If `product_context` is already set** (user filled fields manually), `_discover_product_context()` returns immediately without making any LLM call.

**Product context is then injected** into all mode prompts via `format_product_context()`, which renders a `## Product Context` markdown block prepended to the system prompt.

The `PRODUCT_CONTEXT_DISCOVERY_PROMPT` instructs the model to return exactly three JSON fields and nothing else. On JSON parse failure, `product_context` remains `None` and modes proceed without context enrichment.

**Standalone endpoint** — the same discovery logic is also available via `GET /api/v1/discover-context?url=...` for the frontend "Auto-Discover" button, which runs independently of any session.

### 5.10 SSE Streaming

Agent events flow: `mode -> send_queue -> SSE generator -> frontend`

Message types streamed:
```json
{"type": "state_change", "state": "RUNNING_ACTION"}
{"type": "text", "text": "Exploring site..."}
{"type": "thinking", "text": "Let me scroll down to find the pricing table"}
{"type": "screenshot", "data": "base64-encoded-png"}
{"type": "action", "id": "abc123", "name": "click_at", "args": {"x": 500, "y": 250}}
{"type": "action_result", "id": "abc123", "result": {"status": "ok", "url": "...", "tab_count": 1}}
{"type": "safety_check", "prompt": "Submit this form?", "screenshot": "base64"}
{"type": "product_context_discovered", "product_name": "Acme CRM", "target_audience": "B2B SaaS teams", "core_value": "Close deals faster"}
{"type": "chat_mode", "summary": "Task complete. Ask me anything."}
{"type": "done", "summary": "Found 3 UX issues...", "report": "..."}
{"type": "error", "text": "Connection refused"}
{"type": "stream_end"}
```

`product_context_discovered` is emitted once during the initialization phase when the agent successfully infers product context from the landing page. The frontend uses this to auto-populate the sidebar fields and expand the Product Context panel.

Keep-alive comments (`: keep-alive\n\n`) sent every 20s to prevent proxy timeouts.

---

## 6. Trace System

### 6.1 Trace Event Structure

Every operation in the system emits a structured trace event:

```json
{
  "trace_id": "a1b2c3d4",
  "session_id": "uuid-1234",
  "timestamp": "2026-04-12T22:18:00+00:00",
  "phase": "exploration",
  "category": "browser",
  "event": "click_executed",
  "data": {
    "action": "click_at",
    "x": 500,
    "y": 250,
    "text": "Sign up"
  },
  "duration_ms": 245,
  "parent_trace_id": "e5f6g7h8"
}
```

| Field | Type | Description |
|---|---|---|
| `trace_id` | string | 8-char hex UUID for this event |
| `session_id` | string | Full UUID of the parent session |
| `timestamp` | string | ISO 8601 UTC timestamp |
| `phase` | string | Pipeline phase (see below) |
| `category` | string | Event category (see below) |
| `event` | string | Specific event name |
| `data` | object | Event-specific payload |
| `duration_ms` | int (optional) | Operation duration in milliseconds |
| `parent_trace_id` | string (optional) | Links to a parent trace event |

### 6.2 Phases

| Phase | When |
|---|---|
| `initialization` | Session startup, browser launch |
| `exploration` | Agent navigating the site |
| `analysis` | AI processing (extraction, synthesis) |
| `validation` | Self-validation loop |
| `search` | Web search queries |
| `chat` | Post-task conversation |
| `lifecycle` | Session state changes |

### 6.3 Categories and Events

#### Category: `lifecycle`

| Event | Data Fields | When |
|---|---|---|
| `session_created` | mode, task (full text), start_url, model, provider, single_finding, enabled_skills, product_context | Session initialized |
| `session_config` | model, provider, active_skills, environment, enable_web_search, single_finding | Emitted immediately after session_created; lists the resolved active skill IDs |
| `session_state_changed` | from_state, to_state | Status transition |
| `state_change` | state, reason? | Agent state change (RUNNING_ACTION, DONE, etc.) |
| `product_context_discovered` | product_name, target_audience, core_value | Auto-discovery succeeded; context stored in session |
| `user_message_received` | message_length, wait_duration_ms | User responds to HITL prompt |
| `chat_mode_entered` | summary | Entering post-task chat |
| `chat_mode_sent` | summary | Chat mode message sent to frontend |
| `session_completed` | status, total_duration_ms | Session finished |
| `agent_cancelled` | summary | User cancelled the session |
| `agent_error` | error | Unhandled exception |
| `agent_done_error` | summary | Agent stopped due to error |
| `stream_end` | status | Final event before stream closes |

#### Category: `browser`

| Event | Data Fields | When |
|---|---|---|
| `navigate_requested` | url | About to navigate |
| `page_navigated` | url, title? | Navigation complete |
| `click_executed` | action, x, y, text? | Click action |
| `type_executed` | action, x, y, text, press_enter? | Type action |
| `scroll_executed` | direction, magnitude? | Scroll action |
| `screenshot_captured` | type (viewport/full_page), size_bytes, duration_ms? | Screenshot taken |
| `lazy_content_hydrated` | passes, final_height | Full-page scroll triggered |
| `tab_opened` | url, tab_count | New tab/popup detected |
| `tab_closed` | tab_count | Tab closed |
| `tab_switched` | index, url | Tab focus changed |

#### Category: `agent`

| Event | Data Fields | When |
|---|---|---|
| `text` | text | Agent's narrative/thinking output |
| `thinking` | text | Internal reasoning (Gemini thinking) |
| `action_dispatched` | name, args | Action queued for execution |
| `action_executed` | name, result, status | Ollama action result |
| `action_result` | name, result, screenshot_url?, url? | Gemini function result |
| `turn_completed` | turn_number, actions_taken, duration_ms | Agent turn finished |
| `agent_done` | summary, total_turns | Agent declared task complete |
| `safety_check_prompted` | prompt | Safety check sent to user |
| `safety_check_resolved` | decision, wait_duration_ms | User responded to safety check |

#### Category: `analysis`

| Event | Data Fields | When |
|---|---|---|
| `final_report` | content (full text), format | Emitted once per session after the main agent loop completes |

`format` values: `"email"` (UI Bug Finder), `"markdown"` (UX Reviewer, Extended Agent), `"comparison"` (Price Comparator).

#### Category: `llm`

| Event | Data Fields | When |
|---|---|---|
| `llm_request` | provider, model, prompt (full text), purpose | API call initiated |
| `llm_response` | response (full text), duration_ms | API call returned |
| `llm_error` | error, purpose | LLM call failed |

> **Note:** `llm_request.data.prompt` and `llm_response.data.response` contain the **full, untruncated** text of the prompt and model response respectively. There are no length-capped variants — integrations should be prepared to handle large strings (prompts can be 10,000+ chars when screenshots or page text are included).

#### Category: `search`

| Event | Data Fields | When |
|---|---|---|
| `web_search_query` | query, context ("validation" or "chat") | Search initiated |
| `web_search_results` | query, result_count, top_titles | Search returned results |
| `web_search_failed` | query, error, is_retry | Search API error |

#### Category: `validation`

| Event | Data Fields | When |
|---|---|---|
| `self_validation_started` | pass_number | Validation phase begins |
| `validation_passed` | pass_number | Output passed validation |
| `validation_verdict` | verdict, valid_count, rejected_count, reasons? | Full verdict details |
| `findings_rejected` | reasons, rejected_count | Findings failed validation |
| `revisit_triggered` | guidance, attempt_number | Failed validation, re-exploring |

### 6.4 Trace Collection Points

Traces are collected at three levels:

1. **Session Manager** (`session_manager.py`)
   - `Session.add_trace()` — appends to `session.traces[]` and queues for push
   - `Session.start_trace_pusher()` — spawns background push task
   - `Session.stop_trace_pusher()` — sends sentinel, waits for flush

2. **Mode Base Class** (`modes/base_mode.py`)
   - `BaseMode._trace()` — convenience wrapper around `session.add_trace()`
   - Called by all modes for phase transitions, agent events, validation, search

3. **Agent Functions** (`gemini_agent.py`, `ollama_agent.py`)
   - Accept optional `trace: Callable[[str, dict, int|None], None]`
   - Emit turn start/end, thinking, actions, results, safety checks

---

## 7. API Reference

### Session Lifecycle

#### `POST /api/v1/sessions`

Create a new agent session. Accepts `multipart/form-data`.

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `mode` | string | Yes | — | `ui_bug_finder`, `ux_reviewer`, `extended_agent`, `price_comparator` |
| `task` | string | No | `""` | User task description / focus area |
| `start_url` | string | No | `""` | Target website URL |
| `file` | binary | No | — | Image upload (max 20MB) |
| `model` | string | No | `""` | Model name (e.g., `gemini-2.5-pro`, `llama3.3`) |
| `provider` | string | No | `"gemini"` | `gemini`, `ollama`, `openrouter` |
| `environment` | string | No | `"local_headless"` | `local_headed`, `local_headless`, `docker_cdp`, `cloud` |
| `enable_web_search` | bool | No | `false` | Enable Google Search grounding (Gemini only, not with computer_use) |
| `providers_override` | string | No | `""` | JSON array of provider objects (price comparator) |
| `enabled_skills` | string | No | `""` | JSON array of skill IDs, or `"all"` |
| `single_finding` | bool | No | `false` | Single-finding outreach mode |
| `trace_push_url` | string | No | `""` | **Webhook URL for trace delivery** |
| `trace_push_mode` | string | No | `"webhook"` | `"webhook"` or `"realtime"` |
| `product_name` | string | No | `""` | Product name for context injection |
| `target_audience` | string | No | `""` | Target audience description |
| `core_value` | string | No | `""` | Core value proposition |
| `ollama_cloud` | bool | No | `false` | Use cloud Ollama API |
| `ollama_cloud_fallback` | bool | No | `false` | Use fallback cloud API key |

If any of `product_name`, `target_audience`, or `core_value` are non-empty, `session.product_context` is set and injected into all mode prompts. If all three are blank, auto-discovery runs at session startup (see Section 5.10).

**Response:** `{"session_id": "uuid", "status": "initializing"}`

---

#### `GET /api/v1/sessions/{session_id}/stream`

SSE stream of agent events. Yields `data: {json}\n\n` until `stream_end`.

---

#### `POST /api/v1/sessions/{session_id}/message`

Send HITL message to a waiting agent.

**Payloads:**
```json
{"type": "input_response", "value": "some text"}
{"type": "safety_response", "decision": "proceed"}
{"type": "safety_response", "decision": "stop"}
```

---

#### `GET /api/v1/sessions`

List all tracked sessions. Returns:
```json
{"sessions": [{"session_id": "...", "mode": "...", "status": "...", "task": "...", "provider": "...", "elapsed": 120}]}
```

---

#### `DELETE /api/v1/sessions/{session_id}`

Cancel a running session. Cancels asyncio task, closes browser, flushes traces.

---

#### `DELETE /api/v1/sessions`

Cancel ALL active sessions.

---

### Trace Endpoints

#### `GET /api/v1/sessions/{session_id}/traces`

Retrieve collected traces for a session.

**Query params:** `?category=browser&phase=exploration` (optional filters)

**Response:**
```json
{
  "session_id": "uuid",
  "count": 42,
  "traces": [
    {
      "trace_id": "a1b2c3d4",
      "session_id": "uuid",
      "timestamp": "2026-04-12T22:18:00+00:00",
      "phase": "exploration",
      "category": "browser",
      "event": "click_executed",
      "data": {"x": 500, "y": 250},
      "duration_ms": 245
    }
  ]
}
```

---

#### `GET /api/v1/sessions/{session_id}/traces/stream`

SSE stream of trace events for a single session. Real-time delivery as events occur. Ends with `{"event": "trace_stream_end", "session_id": "...", "status": "...", "total_traces": N}`.

**Query params:** `?category=browser&phase=exploration` (optional filters)

---

#### `GET /api/v1/traces/stream`

**Global SSE stream across ALL sessions.** Connects once, receives every trace event from every session as they happen.

**Query params:** `?category=browser&phase=exploration` (optional filters)

Emits a session completion marker when a session finishes:
```json
{"session_completed": true, "session_id": "...", "status": "done", "total_traces": 42}
```

---

### Configuration Endpoints

#### `GET /api/v1/providers/defaults`

Returns the default provider list from `config/providers.yaml`.

#### `GET /api/v1/skills`

Returns installed skills with metadata for frontend toggle UI.

#### `GET /api/v1/discover-context?url=<url>`

Stateless endpoint that navigates to a URL, scrapes the landing page, and calls the LLM to infer product context. Used by the frontend "Auto-Discover" button.

**Query params:** `url` (required) — the target URL.

**Success response (`200 OK`):**
```json
{
  "product_name": "Acme CRM",
  "target_audience": "B2B SaaS sales teams",
  "core_value": "Close deals 3x faster with AI-assisted pipeline management"
}
```

**Partial failure response (`200 OK` with warning):**
If the LLM returns malformed JSON, the endpoint returns empty strings with a `warning` field instead of an HTTP error:
```json
{
  "product_name": "",
  "target_audience": "",
  "core_value": "",
  "warning": "Could not parse LLM response — fill fields manually."
}
```

This endpoint spins up a temporary headless browser instance for scraping (independent of any session). It is not authenticated and has no rate limiting built in.

---

## 8. Configuration & Environment

### Environment Variables (`.env`)

```bash
# Gemini API (primary key + rotation pool)
GEMINI_API_KEY=your_key
GEMINI_API_KEYS=key1,key2,key3

# OpenRouter
OPENROUTER_API_KEY=sk-or-v1-...

# Ollama (local)
OLLAMA_HOST=http://localhost:11434

# Ollama Cloud (fallback for rate limits)
OLLAMA_CLOUD_HOST=https://ollama.com
OLLAMA_CLOUD_API_KEY=your_key
OLLAMA_CLOUD_API_KEY_FALLBACK=fallback_key

# Browser (Docker/Cloud)
CDP_URL=ws://browser:9222

# Server
MAX_CONCURRENT_SESSIONS=5
```

### Dependencies (`requirements.txt`)

```
google-genai>=1.0.0          # Gemini API
playwright>=1.40.0           # Browser automation
playwright-stealth>=2.0.0    # Anti-detection
ollama>=0.4.0                # Local Ollama client
python-dotenv>=1.0.0         # .env loading
termcolor>=2.4.0             # CLI colors
fastapi>=0.100.0             # Web framework
uvicorn[standard]>=0.23.0    # ASGI server
httpx>=0.27.0                # Async HTTP client
python-multipart>=0.0.9      # Form data parsing
duckduckgo-search>=6.0       # Web search fallback
pyyaml>=6.0                  # Provider config parsing
```

### Models Used

| Model | Purpose | Context |
|---|---|---|
| `gemini-2.5-computer-use-preview-10-2025` | Browser action loop | Sees screenshots, returns UI actions |
| `gemini-2.5-pro` | Static vision analysis | Screenshot analysis, synthesis, validation |
| Ollama models (e.g., `llama3.3`) | Text-based agent | Receives page text, returns JSON actions |
| OpenRouter models | Vision + chat | Alternative to Gemini/Ollama |

---

## 9. Browser Agent Trace Internals — Source Code Walkthrough

This section provides Emergent with complete context on how traces are created, stored, and pushed from the Browser Agent's codebase. Every code path, data shape, and edge case is documented so Emergent can build a receiver with zero ambiguity.

### 9.1 Where Traces Live in the Codebase

```
session_manager.py     # Session class (trace storage + push machinery)
                       # _trace_pusher() async function (webhook/realtime push)
                       # _push_batch() helper

modes/base_mode.py     # BaseMode._trace() convenience wrapper
                       # BaseMode._web_search() emits search traces
                       # BaseMode._analyze_image() emits llm traces
                       # BaseMode._recv() emits lifecycle traces

browser.py             # BrowserController._emit_trace() for browser-level events
                       # BrowserController.execute_action() emits per-action traces
                       # BrowserController.screenshot() emits screenshot traces
                       # BrowserController.trigger_lazy_content() emits hydration traces

gemini_agent.py        # Emits agent traces via trace callback function
ollama_agent.py        # Emits agent traces via trace callback function

modes/ui_bug_finder.py # Emits mode-specific lifecycle + analysis traces
modes/ux_reviewer.py   # Emits mode-specific lifecycle + analysis traces
modes/extended_agent.py # Emits mode-specific lifecycle + validation traces
modes/price_comparator.py # Emits mode-specific lifecycle + extraction traces

api.py                 # POST /sessions wires trace_push_url and starts pusher
                       # GET endpoints serve traces via SSE and JSON
```

### 9.2 Trace Creation — `Session.add_trace()`

This is the single function through which **every trace event in the entire system** passes. Source: `session_manager.py`.

```python
def add_trace(
    self,
    *,
    phase: str,
    category: str,
    event: str,
    data: dict,
    duration_ms: Optional[int] = None,
    parent_trace_id: Optional[str] = None,
) -> str:
    """Create a trace event, append to local list, and queue for push.
    Returns the trace_id."""
    trace_id = uuid.uuid4().hex[:8]
    entry = {
        "trace_id": trace_id,
        "session_id": self.session_id,
        "timestamp": datetime.now(timezone.utc).isoformat(),
        "phase": phase,
        "category": category,
        "event": event,
        "data": data,
    }
    if duration_ms is not None:
        entry["duration_ms"] = duration_ms
    if parent_trace_id:
        entry["parent_trace_id"] = parent_trace_id
    self.traces.append(entry)        # 1. Stored in-memory list
    try:
        self.trace_queue.put_nowait(entry)  # 2. Queued for async push
    except asyncio.QueueFull:
        pass                         # Dropped silently if queue full
    return trace_id
```

**Critical details for Emergent:**

- `trace_id` is an **8-character hex string** (first 8 chars of uuid4 hex). Not a full UUID.
- `session_id` is a **full UUID v4 string** (36 chars with hyphens, e.g. `"f47ac10b-58cc-4372-a567-0e02b2c3d479"`).
- `timestamp` is **ISO 8601 UTC with timezone** — generated via `datetime.now(timezone.utc).isoformat()`. Example: `"2026-04-13T14:30:00.123456+00:00"`. Note: includes microseconds and `+00:00` suffix (not `Z`).
- `duration_ms` is **optional** — only present on events that measure a timed operation. When present, it's an `int` (never float).
- `parent_trace_id` is **optional** — only present when an event is logically nested under another. When present, it's an 8-char hex string matching another trace's `trace_id`.
- `data` is **always a dict** but its shape varies per event (documented in Section 6.3). It is never `None` or a non-dict type.
- The `entry` dict has **6 guaranteed keys** (`trace_id`, `session_id`, `timestamp`, `phase`, `category`, `event`, `data`) and **2 conditional keys** (`duration_ms`, `parent_trace_id`).

### 9.3 Dual Storage: In-Memory List + Async Queue

Every trace event is written to **two places simultaneously**:

```
add_trace() called
     |
     ├──> self.traces.append(entry)        # Python list — survives for the session lifetime
     |                                      # Used by GET /sessions/{id}/traces
     |                                      # Used by SSE /traces/stream (cursor-based polling)
     |                                      # Used by webhook mode (reads all at end)
     |
     └──> self.trace_queue.put_nowait(entry) # asyncio.Queue — drained by _trace_pusher()
                                             # Used by realtime mode (micro-batch push)
                                             # If queue is full, event is SILENTLY DROPPED
                                             #   from push queue only — still in traces list
```

**Implication for Emergent:** If using realtime mode, some events may be missing from POSTed batches if the push queue overflows. The `GET /sessions/{id}/traces` endpoint always has the complete set. Emergent should use the GET endpoint as the source of truth if completeness matters.

### 9.4 The Trace Push Machinery — `_trace_pusher()`

This is the background `asyncio.Task` that delivers traces to Emergent's endpoint. It runs for the lifetime of a session.

#### Lifecycle

```
POST /api/v1/sessions (with trace_push_url set)
     |
     v
api.py: session.trace_push_url = "http://emergent:5000/api/traces/ingest"
api.py: session.trace_push_mode = "webhook"  # or "realtime"
api.py: session.start_trace_pusher()
     |
     v
Session.start_trace_pusher():
    self._trace_pusher_task = asyncio.create_task(_trace_pusher(self))
     |
     v
_trace_pusher(session) runs as background coroutine
    - Creates httpx.AsyncClient(timeout=30.0)
    - Enters mode-specific loop (realtime or webhook)
    - Runs until it receives None sentinel or is cancelled
     |
     v
Session ends (done / error / cancelled):
    Session.stop_trace_pusher():
        await self.trace_queue.put(None)   # None = sentinel = "stop"
        await asyncio.wait_for(self._trace_pusher_task, timeout=10.0)
```

#### Webhook Mode — Full Source

```python
# webhook mode — wait for sentinel then push everything
while True:
    try:
        event = await session.trace_queue.get()
        if event is None:       # sentinel — session is ending
            break
    except asyncio.CancelledError:
        break

# Push ALL accumulated traces in one POST
if session.traces:
    payload = {
        "session_id": session.session_id,
        "status": session.status,
        "total_duration_ms": int((time.monotonic() - session.created_at) * 1000),
        "total_events": len(session.traces),
        "events": session.traces,  # <-- THE ENTIRE traces[] list
    }
    try:
        await client.post(url, json=payload)
    except Exception as exc:
        log.warning("Trace webhook POST failed: %s", exc)
```

**Webhook mode behavior for Emergent:**
- The pusher sits idle during the entire session, draining `trace_queue` but not sending anything.
- When the session ends, `stop_trace_pusher()` pushes `None` into the queue.
- The pusher breaks out of its loop and makes **exactly one POST** with **all traces**.
- It reads from `session.traces` (the in-memory list), NOT from the queue. This means the payload is always **complete** even if queue overflows happened.
- `status` will be the session's terminal status: `"done"`, `"error"`, or `"cancelled"`.
- `total_duration_ms` is wall-clock time since session creation (monotonic clock, not UTC).
- If the POST fails, it logs a warning and **does not retry**. The traces are lost from the push perspective (but still available via GET).

#### Realtime Mode — Full Source

```python
batch: list[dict] = []
while True:
    try:
        event = await asyncio.wait_for(session.trace_queue.get(), timeout=0.2)
        if event is None:          # sentinel — session ending
            if batch:
                batch_seq += 1
                await _push_batch(client, url, session.session_id, batch_seq, batch)
            return
        batch.append(event)
        if len(batch) >= 10:       # flush every 10 events
            batch_seq += 1
            await _push_batch(client, url, session.session_id, batch_seq, batch)
            batch = []
    except asyncio.TimeoutError:   # 200ms elapsed, no new event
        if batch:
            batch_seq += 1
            await _push_batch(client, url, session.session_id, batch_seq, batch)
            batch = []
    except asyncio.CancelledError: # task force-cancelled
        if batch:
            batch_seq += 1
            try:
                await _push_batch(client, url, session.session_id, batch_seq, batch)
            except Exception:
                pass
        return
```

```python
async def _push_batch(client, url, session_id, batch_seq, events):
    try:
        await client.post(url, json={
            "session_id": session_id,
            "batch_seq": batch_seq,
            "events": events,
        })
    except Exception as exc:
        log.warning("Trace push (batch %d) failed: %s", batch_seq, exc)
```

**Realtime mode behavior for Emergent:**
- Flushes a batch when **either** 10 events accumulate **or** 200ms passes with no new event — whichever comes first.
- `batch_seq` starts at 0, increments by 1 per POST. It is **monotonically increasing** and **never resets** within a session.
- Each batch POST contains `session_id`, `batch_seq`, and `events` (array of trace dicts).
- **There is no final summary POST.** The last batch just happens to be the last one. Emergent must detect session end via the `session_completed` event inside the `events` array, or by observing no new batches for a timeout period.
- If a POST fails, the batch is **lost** — no retry, no re-queue. The events still exist in `session.traces` and can be fetched via GET.
- On `CancelledError` (force-cancel), it attempts one last flush before exiting.

### 9.5 Exact HTTP Request the Agent Sends

The agent uses `httpx.AsyncClient` with a **30-second timeout** for all push requests.

#### Webhook Mode — Single Request

```http
POST {trace_push_url} HTTP/1.1
Content-Type: application/json
Content-Length: {varies}

{
  "session_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "status": "done",
  "total_duration_ms": 45230,
  "total_events": 90,
  "events": [
    {
      "trace_id": "a1b2c3d4",
      "session_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "timestamp": "2026-04-13T14:30:00.123456+00:00",
      "phase": "initialization",
      "category": "lifecycle",
      "event": "session_created",
      "data": {
        "mode": "ux_reviewer",
        "task": "Find UX issues on this site that hurt conversion",
        "start_url": "https://example.com",
        "model": "",
        "provider": "gemini",
        "single_finding": false,
        "enabled_skills": null,
        "product_context": null
      }
    },
    {
      "trace_id": "b2c3d4e5",
      "session_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "timestamp": "2026-04-13T14:30:00.234567+00:00",
      "phase": "initialization",
      "category": "lifecycle",
      "event": "session_config",
      "data": {
        "model": "gemini-2.5-pro",
        "provider": "gemini",
        "active_skills": ["ux-designer", "product-designer", "ux-audit"],
        "environment": "local_headless",
        "enable_web_search": false,
        "single_finding": false
      }
    },
    {
      "trace_id": "c3d4e5f6",
      "session_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "timestamp": "2026-04-13T14:30:01.345678+00:00",
      "phase": "initialization",
      "category": "lifecycle",
      "event": "product_context_discovered",
      "data": {
        "product_name": "Example Corp",
        "target_audience": "SMB marketing teams",
        "core_value": "Launch campaigns in minutes without a developer"
      }
    },
    {
      "trace_id": "e5f6g7h8",
      "session_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "timestamp": "2026-04-13T14:30:02.456789+00:00",
      "phase": "exploration",
      "category": "browser",
      "event": "page_navigated",
      "data": {
        "action": "navigate",
        "url": "https://example.com",
        "status": "ok"
      },
      "duration_ms": 1823
    },
    {
      "trace_id": "i9j0k1l2",
      "session_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "timestamp": "2026-04-13T14:30:04.789012+00:00",
      "phase": "exploration",
      "category": "browser",
      "event": "screenshot_captured",
      "data": {
        "type": "viewport",
        "size_bytes": 284573
      },
      "duration_ms": 89
    },
    {
      "trace_id": "m3n4o5p6",
      "session_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "timestamp": "2026-04-13T14:30:05.012345+00:00",
      "phase": "exploration",
      "category": "browser",
      "event": "click_executed",
      "data": {
        "action": "click_at",
        "x": 723,
        "y": 45,
        "status": "ok"
      },
      "duration_ms": 312
    },
    {
      "trace_id": "q7r8s9t0",
      "session_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "timestamp": "2026-04-13T14:30:10.345678+00:00",
      "phase": "exploration",
      "category": "browser",
      "event": "scroll_executed",
      "data": {
        "action": "scroll_document",
        "direction": "down",
        "status": "ok"
      },
      "duration_ms": 156
    },
    {
      "trace_id": "u1v2w3x4",
      "session_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "timestamp": "2026-04-13T14:31:00.678901+00:00",
      "phase": "analysis",
      "category": "llm",
      "event": "llm_request",
      "data": {
        "provider": "gemini",
        "model": "gemini-2.5-pro",
        "prompt": "## Product Context\n**Product**: Example Corp\n...\n\nYou are an elite UX analyst...",
        "purpose": "vision_analysis"
      }
    },
    {
      "trace_id": "y5z6a7b8",
      "session_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "timestamp": "2026-04-13T14:31:15.901234+00:00",
      "phase": "validation",
      "category": "search",
      "event": "web_search_query",
      "data": {
        "query": "is email gate before pricing standard in B2B SaaS",
        "context": "validation"
      }
    },
    {
      "trace_id": "c9d0e1f2",
      "session_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "timestamp": "2026-04-13T14:31:16.234567+00:00",
      "phase": "validation",
      "category": "search",
      "event": "web_search_results",
      "data": {
        "query": "is email gate before pricing standard in B2B SaaS",
        "result_count": 5,
        "top_titles": ["Why SaaS companies gate pricing...", "B2B pricing page best practices", "Should you show pricing?"]
      },
      "duration_ms": 1340
    },
    {
      "trace_id": "g3h4i5j6",
      "session_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "timestamp": "2026-04-13T14:31:30.567890+00:00",
      "phase": "validation",
      "category": "validation",
      "event": "validation_passed",
      "data": {
        "pass_number": 1
      }
    },
    {
      "trace_id": "k7l8m9n0",
      "session_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "timestamp": "2026-04-13T14:31:31.890123+00:00",
      "phase": "lifecycle",
      "category": "lifecycle",
      "event": "session_completed",
      "data": {
        "status": "done",
        "total_duration_ms": 91890
      }
    }
  ]
}
```

#### Realtime Mode — Repeated Requests

```http
POST {trace_push_url} HTTP/1.1
Content-Type: application/json

{
  "session_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "batch_seq": 1,
  "events": [
    {"trace_id": "a1b2c3d4", "session_id": "...", "timestamp": "...", "phase": "initialization", "category": "lifecycle", "event": "session_created", "data": {...}},
    {"trace_id": "e5f6g7h8", "session_id": "...", "timestamp": "...", "phase": "exploration", "category": "browser", "event": "page_navigated", "data": {...}, "duration_ms": 1823}
  ]
}
```

Then 200ms later (or when 10 events accumulate):

```http
POST {trace_push_url} HTTP/1.1
Content-Type: application/json

{
  "session_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "batch_seq": 2,
  "events": [
    {"trace_id": "i9j0k1l2", ...},
    {"trace_id": "m3n4o5p6", ...},
    ...
  ]
}
```

### 9.6 The `data` Field — Exact Shapes per Event

The `data` dict is the most variable part of each trace. Here is the **exact shape** the agent produces for every event type, derived from the source code. Emergent should validate/store against these schemas.

#### `lifecycle` category

```jsonc
// event: "session_created"
{
  "mode": "ux_reviewer",
  "task": "<full task text — untruncated>",
  "start_url": "https://...",
  "model": "",
  "provider": "gemini",
  "single_finding": false,
  "enabled_skills": null,
  "product_context": {"product_name": "Acme CRM", "target_audience": "B2B teams", "core_value": "..."}
}
// enabled_skills is null (all active) or ["skill-id-1", "skill-id-2"]
// product_context is null if not provided at session creation time

// event: "session_config"
{
  "model": "gemini-2.5-pro",
  "provider": "gemini",
  "active_skills": ["ux-designer", "product-designer", "ux-audit"],
  "environment": "local_headless",
  "enable_web_search": false,
  "single_finding": false
}
// active_skills is the RESOLVED list of active skill IDs (never null; empty list if no skills active)

// event: "product_context_discovered"
{"product_name": "Acme CRM", "target_audience": "B2B SaaS sales teams", "core_value": "Close deals 3x faster"}
// Emitted after auto-discovery succeeds (only if product_context was None at session start)

// event: "session_state_changed"
{"from_state": "running", "to_state": "waiting_for_input"}
// states: "initializing", "running", "waiting_for_input", "done", "error", "cancelled"

// event: "state_change"
{"state": "RUNNING_ACTION"}
// or with reason:
{"state": "DONE", "reason": "safety_declined"}

// event: "user_message_received"
{"message_length": 42, "wait_duration_ms": 5230}

// event: "chat_mode_entered"
{"summary": "Task complete."}

// event: "chat_mode_sent"
{"summary": "Task complete. Ask me anything about what I did."}

// event: "session_completed"
{"status": "done", "total_duration_ms": 91890}

// event: "agent_cancelled"
{"summary": "Agent cancelled by user."}

// event: "agent_error"
{"error": "Connection refused"}

// event: "agent_done_error"
{"summary": "Agent stopped due to error."}

// event: "stream_end"
{"status": "done"}

// event: "done"
{"summary": "Prospecting email drafted."}
```

#### `browser` category

```jsonc
// event: "navigate_requested"
{"url": "https://example.com/pricing"}

// event: "page_navigated"
{"action": "navigate", "url": "https://example.com/pricing", "status": "ok"}
// or on error:
{"action": "navigate", "url": "https://example.com/pricing", "error": "Timeout 15000ms exceeded"}

// event: "click_executed"
{"action": "click_at", "x": 723, "y": 45, "status": "ok"}
// x, y are Gemini's NORMALIZED coordinates (0-999), NOT pixel values
// optional "text" field if the agent included it:
{"action": "click_at", "x": 723, "y": 45, "text": "Sign Up", "status": "ok"}

// event: "type_executed"
{"action": "type_text_at", "x": 400, "y": 300, "text": "hello@test.com", "press_enter": true, "status": "ok"}

// event: "hover_executed"
{"action": "hover_at", "x": 500, "y": 200, "status": "ok"}

// event: "scroll_executed"
{"action": "scroll_document", "direction": "down", "status": "ok"}
// or for scroll_at with coordinates:
{"action": "scroll_at", "direction": "down", "x": 500, "y": 400, "status": "ok"}

// event: "key_combination_executed"
{"action": "key_combination", "keys": "Meta+A", "status": "ok"}

// event: "drag_drop_executed"
{"action": "drag_and_drop", "from_x": 100, "from_y": 200, "to_x": 500, "to_y": 200, "status": "ok"}

// event: "screenshot_captured"
{"type": "viewport", "size_bytes": 284573}
// or:
{"type": "full_page", "size_bytes": 1284573}

// event: "lazy_content_hydrated"
{"scroll_steps": 12}

// event: "tab_opened"
{"url": "https://example.com/popup", "tab_count": 2}

// event: "tab_closed"
{"tab_count": 1}
```

#### `agent` category

```jsonc
// event: "text"
{"text": "Navigating to pricing page..."}

// event: "thinking"
{"text": "Let me scroll down to find the pricing table"}

// event: "action_dispatched"
{"name": "click_at", "args": {"x": 500, "y": 250}}

// event: "action_executed" (Ollama agent)
{"name": "click_at_text", "result": {"status": "ok"}, "status": "success"}

// event: "action_result" (Gemini agent)
{"name": "click_at", "result": {"status": "ok", "url": "https://...", "tab_count": 1}}

// event: "turn_completed"
{"turn_number": 3, "actions_taken": 2, "duration_ms": 4521}

// event: "agent_done"
{"summary": "Found 3 issues on the site", "total_turns": 8}

// event: "safety_check_prompted"
{"prompt": "This action will submit a payment form. Proceed?"}

// event: "safety_check_resolved"
{"decision": "proceed", "wait_duration_ms": 3200}
// decision is "proceed" or "stop"
```

#### `analysis` category

```jsonc
// event: "final_report"
{"content": "<full report text — untruncated>", "format": "markdown"}
// format: "email" | "markdown" | "comparison"
// This is the terminal output of the agent's main task.
// "email" = UI Bug Finder (cold outreach email or NO_VALID_FINDING)
// "markdown" = UX Reviewer, Extended Agent (structured report)
// "comparison" = Price Comparator (comparison insights)
```

#### `llm` category

```jsonc
// event: "llm_request"
{"provider": "gemini", "model": "gemini-2.5-pro", "prompt": "<full prompt text>", "purpose": "vision_analysis"}
// provider: "gemini" | "ollama" | "openrouter"
// purpose: "vision_analysis" | "synthesis" | "extraction" | "validation" | "chat" | "text_call"
// "prompt" is the complete, untruncated string sent to the model (can be 10,000+ chars)

// event: "llm_response"
{"response": "<full response text>", "duration_ms": 8432}
// "response" is the complete, untruncated text returned by the model

// event: "llm_error"
{"error": "ResourceExhausted: 429 quota exceeded", "purpose": "vision_analysis"}
```

#### `search` category

```jsonc
// event: "web_search_query"
{"query": "is email gate before pricing standard in B2B SaaS", "context": "validation"}
// context: "validation" | "chat" | "industry_context"

// event: "web_search_results"
{"query": "is email gate before pricing standard in B2B SaaS", "result_count": 5, "top_titles": ["Title 1", "Title 2", "Title 3"]}
// top_titles is always max 3 items (sliced from results[:3])

// event: "web_search_failed"
{"query": "...", "error": "HTTPStatusError: 429 Too Many Requests", "is_retry": false}
```

#### `validation` category

```jsonc
// event: "self_validation_started"
{"pass_number": 1}

// event: "validation_passed"
{"pass_number": 1}

// event: "validation_verdict"
{"verdict": "FAIL", "valid_count": 0, "rejected_count": 3, "reasons": "..."}

// event: "findings_rejected"
{"reasons": "Email gate: standard B2B SaaS practice; Form length: standard for insurance", "rejected_count": 2}

// event: "revisit_triggered"
{"guidance": "Visit the checkout flow and test the search functionality", "attempt_number": 1}
```

### 9.7 How the Agent Wires Traces from Browser to Session

The browser controller emits raw traces via a callback. Each mode wires this callback to the session trace system at startup. This is how browser-level events become session traces:

```python
# In every mode class (ui_bug_finder.py, ux_reviewer.py, extended_agent.py):
def _wire_browser_trace(self) -> None:
    """Connect browser trace events to the session trace system."""
    if self.session.browser:
        def _cb(event: str, data: dict, duration_ms: int | None = None) -> None:
            self._trace(phase=self._current_phase, category="browser",
                        event=event, data=data, duration_ms=duration_ms)
        self.session.browser.trace_callback = _cb
```

```python
# In browser.py — BrowserController:
def _emit_trace(self, event: str, data: dict, duration_ms: int | None = None) -> None:
    if self.trace_callback:
        try:
            self.trace_callback(event, data, duration_ms)
        except Exception:
            pass  # Never let trace failures crash the browser
```

**Flow:**
```
browser.execute_action("click_at", {x: 500, y: 250})
    |
    v
browser._emit_trace("click_executed", {action: "click_at", x: 500, y: 250, status: "ok"}, 312)
    |
    v
_cb(event, data, duration_ms)  [the lambda set by _wire_browser_trace]
    |
    v
BaseMode._trace(phase="exploration", category="browser", event="click_executed", data={...}, duration_ms=312)
    |
    v
Session.add_trace(phase="exploration", category="browser", event="click_executed", data={...}, duration_ms=312)
    |
    ├──> self.traces.append(entry)         # Stored
    └──> self.trace_queue.put_nowait(entry) # Queued for push
```

Similarly, agent-level traces are wired via a callback:

```python
# In every mode class:
def _agent_trace_cb(self, event: str, data: dict, duration_ms: int | None = None) -> None:
    self._trace(phase=self._current_phase, category="agent",
                event=event, data=data, duration_ms=duration_ms)

# Passed to agent functions:
contents = await run_gemini_agent(
    task=task,
    browser=self.session.browser,
    send=self._send,
    recv=self._recv,
    trace=self._agent_trace_cb,   # <-- agent events flow through here
)
```

### 9.8 Trace Event Ordering Guarantees

- **Within a session:** Events in `session.traces[]` are in **strict chronological order** (appended sequentially, single-threaded asyncio).
- **Within a webhook payload:** `events` array preserves insertion order — it IS `session.traces` directly.
- **Within a realtime batch:** Events within a single `events` array are in order.
- **Across realtime batches:** `batch_seq` is monotonically increasing. Batches are sent sequentially (one at a time, never concurrent). However, if a batch POST is slow, the next batch waits.
- **Timestamps:** Always UTC ISO 8601 with microsecond precision. Monotonically increasing within a session (same asyncio loop, same machine clock).

### 9.9 Session Status Values That Appear in Payloads

The `status` field in the webhook payload (and in `session_completed` trace events) will be exactly one of:

| Status | Meaning | When |
|---|---|---|
| `"done"` | Session completed successfully | Agent declared task complete, all phases finished |
| `"error"` | Unhandled exception crashed the session | API call failure, browser crash, etc. |
| `"cancelled"` | User or system cancelled the session | DELETE /sessions/{id} called, or force-cancel |

The intermediate statuses (`"initializing"`, `"running"`, `"waiting_for_input"`) will **never** appear in the webhook payload's top-level `status` because the webhook only fires after the session ends.

### 9.10 Edge Cases Emergent Must Handle

| Edge Case | What Happens | Emergent Should |
|---|---|---|
| **Session with 0 traces** | Webhook: `total_events: 0, events: []`. Realtime: no POSTs at all. | Accept empty events arrays gracefully |
| **Very large session (1000+ events)** | Webhook: single POST with large JSON body (could be 5-10MB). Realtime: ~100+ batches. | Set request body limit to at least 50MB. Consider streaming JSON parsing. |
| **Agent crashes mid-session** | `status: "error"`. Traces up to the crash are included. Last event is usually `agent_error`. | Don't assume `session_completed` is always present |
| **User cancels mid-session** | `status: "cancelled"`. Traces up to cancellation are included. May include partial batches in realtime mode. | Treat cancelled as a valid terminal state |
| **Webhook POST times out (>30s)** | Agent logs warning and moves on. No retry. | If you need guaranteed delivery, use realtime mode + your own retry/buffering |
| **Realtime batch POST fails** | Events in that batch are lost from push. Next batch starts fresh. | Use `batch_seq` to detect gaps. Back-fill via GET /sessions/{id}/traces if needed |
| **Duplicate events** | Should not happen under normal conditions. But if `trace_queue` races with shutdown, theoretically possible. | Make ingestion idempotent on `trace_id` |
| **`data` contains nested objects** | Some events have nested dicts (e.g., `action_result` with nested `result`). | Use a flexible/schemaless store for `data`, or flatten on ingest |
| **`llm_request.data.prompt` is very large** | Full prompt text can be 10,000–50,000+ chars when page text or screenshots are included. `llm_response.data.response` can similarly be large. | Don't truncate or index these fields inline — store as text blobs if needed |
| **`enabled_skills` is null vs array** | `null` means all skills active. `[]` means no skills. Both are valid. | Handle both null and array in JSON parsing |
| **`product_context` is null vs dict** | `null` in `session_created` means no context was provided AND auto-discovery hasn't run yet. After discovery, look for the `product_context_discovered` lifecycle event. | Check for `product_context_discovered` event rather than `session_created.data.product_context` for the inferred context |
| **`duration_ms` absent** | Many events don't have it (lifecycle, text, thinking). | Don't require it in your schema — make it optional/nullable |
| **`parent_trace_id` absent** | Most events don't have it. Only used for nested relationships. | Optional/nullable in schema |
| **Request Content-Type** | Always `application/json`. httpx sets this automatically. | Parse as JSON, reject other content types |
| **No auth headers** | The agent sends plain POST with no Authorization header. | If Emergent needs auth, add it in the agent's `.env` or accept unauthenticated from known IPs |

### 9.11 Response the Agent Expects

The agent **does not inspect the response body**. It only checks for HTTP-level success/failure:

- **2xx** → success, batch delivered
- **4xx/5xx** → logged as warning, batch dropped, no retry
- **Timeout (>30s)** → logged as warning, batch dropped, no retry

Emergent's endpoint should:
- Return `200 OK` (or any 2xx) as fast as possible
- Process/store traces asynchronously if heavy processing is needed
- Avoid response times >5s to prevent backing up the agent's push loop in realtime mode

Recommended minimal response:
```json
{"status": "ok"}
```

---

## 10. Sending Traces to an External Vibe-Coded Project (Emergent)

This section documents how to receive and process trace events from the Browser Automation Agent in a separate project running on a different virtual environment.

### 10.1 Overview

The Browser Automation Agent has two built-in mechanisms for sending traces externally:

1. **Webhook Push** — The agent POSTs traces to your endpoint (push model)
2. **SSE Stream** — Your project connects to the agent's SSE endpoint (pull model)

Both can be consumed by any backend (Flask, FastAPI, Django, Express, etc.) running in its own venv/container.

### 10.2 Option A: Webhook Push (Recommended for Decoupled Architectures)

The agent pushes traces to your project's endpoint. Your project just needs an HTTP endpoint that accepts POST requests with JSON payloads.

#### How to Configure

When creating a session, pass `trace_push_url` and `trace_push_mode`:

```bash
curl -X POST http://localhost:8000/api/v1/sessions \
  -F "mode=ux_reviewer" \
  -F "start_url=https://example.com" \
  -F "trace_push_url=http://localhost:5000/api/traces/ingest" \
  -F "trace_push_mode=webhook"
```

Or from Python:

```python
import httpx

resp = httpx.post("http://localhost:8000/api/v1/sessions", data={
    "mode": "ux_reviewer",
    "start_url": "https://example.com",
    "trace_push_url": "http://your-vibe-project:5000/api/traces/ingest",
    "trace_push_mode": "webhook",  # or "realtime"
})
session_id = resp.json()["session_id"]
```

#### Webhook Mode Payload (Single POST at Session End)

When `trace_push_mode="webhook"`, the agent accumulates all traces in memory and sends **one POST** when the session completes:

```json
{
  "session_id": "abc-123-def",
  "status": "done",
  "total_duration_ms": 45230,
  "total_events": 87,
  "events": [
    {
      "trace_id": "a1b2c3d4",
      "session_id": "abc-123-def",
      "timestamp": "2026-04-12T22:18:00+00:00",
      "phase": "initialization",
      "category": "lifecycle",
      "event": "session_created",
      "data": {"mode": "ux_reviewer", "task": "...", "start_url": "..."}
    },
    {
      "trace_id": "e5f6g7h8",
      "session_id": "abc-123-def",
      "timestamp": "2026-04-12T22:18:05+00:00",
      "phase": "exploration",
      "category": "browser",
      "event": "click_executed",
      "data": {"action": "click_at", "x": 500, "y": 250},
      "duration_ms": 245
    }
  ]
}
```

#### Realtime Mode Payload (Micro-Batch POSTs Every 200ms)

When `trace_push_mode="realtime"`, the agent sends batches of up to 10 events every 200ms:

```json
{
  "session_id": "abc-123-def",
  "batch_seq": 1,
  "events": [
    {"trace_id": "...", "session_id": "...", "timestamp": "...", ...},
    {"trace_id": "...", "session_id": "...", "timestamp": "...", ...}
  ]
}
```

#### Sample Receiver Endpoint (FastAPI)

```python
# your_vibe_project/trace_receiver.py
from fastapi import FastAPI, Request
from datetime import datetime

app = FastAPI()

# In-memory store (replace with your database)
trace_store = {}

@app.post("/api/traces/ingest")
async def ingest_traces(request: Request):
    payload = await request.json()
    session_id = payload["session_id"]

    # Webhook mode: full session payload
    if "total_events" in payload:
        trace_store[session_id] = {
            "status": payload["status"],
            "total_duration_ms": payload["total_duration_ms"],
            "events": payload["events"],
            "received_at": datetime.utcnow().isoformat(),
        }
        print(f"[webhook] Session {session_id}: {payload['total_events']} events, "
              f"status={payload['status']}, duration={payload['total_duration_ms']}ms")

    # Realtime mode: batch of events
    elif "batch_seq" in payload:
        if session_id not in trace_store:
            trace_store[session_id] = {"events": [], "batches_received": 0}
        trace_store[session_id]["events"].extend(payload["events"])
        trace_store[session_id]["batches_received"] = payload["batch_seq"]
        print(f"[realtime] Session {session_id}: batch #{payload['batch_seq']}, "
              f"{len(payload['events'])} events")

    return {"status": "ok"}


@app.get("/api/traces/{session_id}")
async def get_traces(session_id: str):
    if session_id not in trace_store:
        return {"error": "not found"}, 404
    return trace_store[session_id]
```

Run it in your separate venv:

```bash
cd /path/to/your-vibe-project
source .venv/bin/activate
pip install fastapi uvicorn
uvicorn trace_receiver:app --host 0.0.0.0 --port 5000
```

---

### 10.3 Option B: SSE Pull (Recommended for Real-Time Dashboards)

Your project connects to the agent's SSE endpoint and consumes events as they stream.

#### Global Stream (All Sessions)

```python
# your_vibe_project/sse_consumer.py
import httpx
import json

AGENT_BASE = "http://localhost:8000"

def consume_global_traces():
    """Connect to the global trace stream and process events from all sessions."""
    with httpx.stream("GET", f"{AGENT_BASE}/api/v1/traces/stream", timeout=None) as resp:
        for line in resp.iter_lines():
            if not line.startswith("data: "):
                continue
            event = json.loads(line[6:])

            # Session completion marker
            if event.get("session_completed"):
                print(f"Session {event['session_id']} completed: {event['status']} "
                      f"({event['total_traces']} traces)")
                continue

            # Regular trace event
            print(f"[{event['phase']}:{event['category']}] {event['event']} "
                  f"| session={event['session_id'][:8]} "
                  f"| data={json.dumps(event.get('data', {}))[:100]}")

            # Process/store as needed
            store_trace(event)

def store_trace(event: dict):
    """Store trace in your database, analytics pipeline, etc."""
    pass

if __name__ == "__main__":
    consume_global_traces()
```

#### Per-Session Stream

```python
def consume_session_traces(session_id: str):
    """Connect to a specific session's trace stream."""
    url = f"{AGENT_BASE}/api/v1/sessions/{session_id}/traces/stream"
    with httpx.stream("GET", url, timeout=None) as resp:
        for line in resp.iter_lines():
            if not line.startswith("data: "):
                continue
            event = json.loads(line[6:])
            if event.get("event") == "trace_stream_end":
                print(f"Stream ended: {event['total_traces']} traces")
                break
            store_trace(event)
```

#### Filtered Stream

Add query parameters to filter events:

```python
# Only browser events during exploration phase
url = f"{AGENT_BASE}/api/v1/traces/stream?category=browser&phase=exploration"

# Only validation events
url = f"{AGENT_BASE}/api/v1/traces/stream?category=validation"

# Only LLM calls
url = f"{AGENT_BASE}/api/v1/traces/stream?category=llm"
```

---

### 10.4 Option C: Polling (Simplest, for Batch Processing)

After a session completes, fetch all traces at once:

```python
import httpx

def fetch_session_traces(session_id: str, base_url: str = "http://localhost:8000"):
    resp = httpx.get(f"{base_url}/api/v1/sessions/{session_id}/traces")
    data = resp.json()
    print(f"Session {session_id}: {data['count']} traces")
    return data["traces"]

# With filters
def fetch_browser_traces(session_id: str):
    resp = httpx.get(
        f"http://localhost:8000/api/v1/sessions/{session_id}/traces",
        params={"category": "browser", "phase": "exploration"}
    )
    return resp.json()["traces"]
```

---

### 10.5 Cross-Environment Network Configuration

Since the vibe-coded project runs in a separate virtual environment (different venv, possibly different machine):

#### Same Machine, Different Venvs

Both projects share `localhost`. The agent runs on port 8000, your project on any other port (e.g., 5000).

```
Browser Automation Agent (venv1) -- localhost:8000
         |
         | HTTP POST (webhook) or SSE (pull)
         v
Your Vibe Project (venv2) -- localhost:5000
```

- **Webhook:** `trace_push_url=http://localhost:5000/api/traces/ingest`
- **SSE:** Connect to `http://localhost:8000/api/v1/traces/stream`

#### Different Machines / Docker

Use the actual IP or hostname:

```
Browser Automation Agent -- 192.168.1.10:8000
         |
         | HTTP over LAN / VPN / tunnel
         v
Your Vibe Project -- 192.168.1.20:5000
```

- **Webhook:** `trace_push_url=http://192.168.1.20:5000/api/traces/ingest`
- **SSE:** Connect to `http://192.168.1.10:8000/api/v1/traces/stream`

For Docker Compose, use service names:
```yaml
services:
  agent:
    build: ./browser-automation
    ports: ["8000:8000"]
  vibe-project:
    build: ./your-vibe-project
    ports: ["5000:5000"]
```

Webhook URL: `http://vibe-project:5000/api/traces/ingest`

---

### 10.6 Trace Processing Patterns

#### Pattern 1: Session Timeline Reconstruction

```python
def build_timeline(traces: list) -> list:
    """Sort traces chronologically and build a session timeline."""
    sorted_traces = sorted(traces, key=lambda t: t["timestamp"])
    timeline = []
    for t in sorted_traces:
        timeline.append({
            "time": t["timestamp"],
            "phase": t["phase"],
            "what": f"{t['category']}.{t['event']}",
            "details": t["data"],
            "duration_ms": t.get("duration_ms"),
        })
    return timeline
```

#### Pattern 2: Performance Metrics Extraction

```python
def extract_metrics(traces: list) -> dict:
    """Extract key performance metrics from trace events."""
    llm_calls = [t for t in traces if t["category"] == "llm"]
    browser_actions = [t for t in traces if t["category"] == "browser"]
    validations = [t for t in traces if t["category"] == "validation"]

    total_llm_time = sum(t.get("duration_ms", 0) for t in llm_calls)
    total_browser_time = sum(t.get("duration_ms", 0) for t in browser_actions)

    return {
        "total_traces": len(traces),
        "llm_calls": len(llm_calls),
        "llm_total_ms": total_llm_time,
        "browser_actions": len(browser_actions),
        "browser_total_ms": total_browser_time,
        "validation_passes": len([
            t for t in validations if t["event"] == "validation_passed"
        ]),
        "findings_rejected": len([
            t for t in validations if t["event"] == "findings_rejected"
        ]),
        "web_searches": len([
            t for t in traces if t["event"] == "web_search_query"
        ]),
    }
```

#### Pattern 3: Filtering by Phase

```python
def get_exploration_flow(traces: list) -> list:
    """Get only the browser actions during exploration."""
    return [
        t for t in traces
        if t["phase"] == "exploration" and t["category"] == "browser"
    ]

def get_validation_results(traces: list) -> list:
    """Get validation verdicts and rejected findings."""
    return [
        t for t in traces
        if t["category"] == "validation"
        and t["event"] in ("validation_passed", "validation_verdict", "findings_rejected")
    ]
```

---

### 10.7 Reliability Considerations

| Concern | How It's Handled |
|---|---|
| **Receiver is down** | Webhook POSTs fail silently (logged as warnings). Traces are still stored in `session.traces[]` and can be fetched via GET after receiver recovers. |
| **Slow receiver** | `httpx` timeout is 30 seconds per push. Realtime mode batches prevent flooding. |
| **Large sessions** | Webhook mode sends all traces in one POST. For very long sessions (1000+ events), consider realtime mode to spread the load. |
| **Network partition** | SSE stream auto-reconnects on client side. Webhook traces are fire-and-forget (no retry). Build retry logic in your receiver if needed. |
| **Concurrent sessions** | Global SSE stream multiplexes all sessions. Each event includes `session_id` for demuxing. |

---

### 10.8 Quick Start Checklist

1. **Choose your integration pattern:**
   - Webhook push (easiest for batch processing)
   - SSE pull (best for real-time dashboards)
   - Polling (simplest for ad-hoc analysis)

2. **Set up your receiver endpoint** in your vibe-coded project's venv

3. **Create a session with trace config:**
   ```bash
   curl -X POST http://localhost:8000/api/v1/sessions \
     -F "mode=ux_reviewer" \
     -F "start_url=https://example.com" \
     -F "trace_push_url=http://localhost:5000/api/traces/ingest" \
     -F "trace_push_mode=realtime"
   ```

4. **Process incoming traces** — store, analyze, visualize

5. **Monitor** via the global SSE stream for a live overview of all sessions
