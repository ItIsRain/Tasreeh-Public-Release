# Tasreeh & Mustashar — Feature Inventory (A → Z)

> Federal-grade strategic-intelligence platform for the UAE Ministry of Energy & Infrastructure. Two cohabiting products under one roof, sharing a sidebar, an auth layer, and a federated agent mesh.

---

## 0. Identity & Login

- **UAE Pass OIDC single sign-on** — staging (`stg-id.uaepass.ae/idshub`) and production (`id.uaepass.ae/idshub`) endpoints supported; `/login` is the entry point.
- **Officer allowlist** (env `OFFICER_ALLOWLIST`) — Emirates IDs / emails that may sign in (empty = any authenticated UAE Pass account allowed in POC mode).
- **Signed session cookie** (HS256, JOSE) — `AUTH_SESSION_SECRET` >= 32 chars, default 8h TTL, configurable via `AUTH_SESSION_TTL`.
- **Origin pinning** for production behind nginx/Cloudflare via `AUTH_FORCE_ORIGIN`, so the OIDC `redirect_uri` is always the registered host.
- **PKCE-protected auth flow** — `/api/auth/uaepass/login` (challenge) → UAE Pass → `/api/auth/uaepass/callback` (token exchange) → session.
- **Logout** at `/api/auth/uaepass/logout` (revokes the session + redirects to UAE Pass IdP logout).
- **Session probe** at `/api/auth/me` for client-side gating.
- **Sandbox shortcut** — staging defaults (`sandbox_stage`) baked into the code so the demo runs without secrets.

---

## 1. Brand & Shell

- **Brand identity** — Deep teal `#0B3D3F`, Emerald `#2E8B6F`, Sand Gold `#C9A24E`, Sapphire (Mustashar mark), Soft Blue-Gray `#A8B6C8`, Warm Cream `#F7F4ED`, Navy `#0A1F33`.
- **Bilingual EN/AR everywhere** — fonts swap to IBM Plex Sans Arabic for Arabic; RTL/LTR mirrored layouts; numbers always Western.
- **Dark/Light theme** with `next-themes`.
- **Persistent left sidebar** (`Sidebar.tsx`) grouped by Public / Agent / Officer.
- **Federal-grade visual rules** — borders not shadows, generous whitespace, status pills as colored dot + label, `tabular-nums` everywhere, no gradients/glassmorphism.

---

## 2. Tasreeh — Federal Housing-Arrears Officer

### 2.1 Citizen-facing

- **Marketing landing** `/` — federal-formal hero, three feature cards, "Request a Pilot" CTA.
- **Citizen application form** `/citizen` — voice note + text description, document upload zones (Emirates ID, salary cert, bank statement, explanation letter), bilingual.
- **Citizen status timeline** `/citizen/status/[caseId]` — vertical timeline (received → review → decision → delivered) with live pulse on the active step.
- **One-time secure upload page** `/upload/[token]` — branded mobile-optimized, single-use 15-minute token, file picker (image/PDF), success state confirms the document and tells the citizen to expect a call.

### 2.2 Officer-facing

- **Officer console** `/officer` — pending decisions queue, KPIs (cases today, avg time, override rate, fairness flags), drill-down sheet with reasoning chain.
- **Arrears case detail** `/officer/arrears-cases/[caseId]` — full Mohamed Al Mehairbi-style case workflow:
  - Persisted **step sequencer** (briefing call → request EID → salary cert → bank statement → decision), state survives page refresh.
  - Per-document **Call** + **WhatsApp** request buttons; the WhatsApp button shows a **green "Sent · 12s ago" pill** with a resend control after first send.
  - Live-polling document inbox tied to the citizen's phone number.
  - Document validation + officer review (verify / reject).
  - **Skip-briefing** path: jumps straight to the Emirates-ID call.
- **Decision sign-off** — bilingual decision draft (EN/AR tabs), reasoning chain accordion, rules-fired panel, counterfactuals, signature canvas (finger/pencil), Sign / Override / Escalate.
- **Live calls log** `/officer/calls` + drill-down `/officer/calls/[callId]` — 6-stage process grid (Greeting → Intent → Document request → Document confirm → Resume loop → Wrap up), bilingual transcript with sentiment dots, animated waveform on live calls, audio player + AI summary + quality flags on completed calls. "Initiate live call" dialog triggers a real ElevenLabs outbound call.
- **Governance rules editor** `/officer/rules` — grouped tree (Eligibility, Duration, Amount, Escalation, Special Cases), plain-Arabic descriptions, YAML definition, "fired this month" count, test panel (paste a case profile → see firing decision), "Tasreeh-proposed rule amendments" banner.
- **Fairness self-audit** `/officer/fairness` — decisions by gender, by emirate, override-rate trend, risk-band × approval-rate heatmap, self-detected pattern flags (e.g. "Slight bias detected in handwritten document cases").
- **Live fairness panel** (`/api/fairness/live`) for real-time monitoring.
- **Decision-audit panel** (per case) — every recommendation logged with timestamp + model version + source chain.
- **New case creation** form for ad-hoc imports.

### 2.3 Khalifa voice agent (ElevenLabs)

- **Emirati-Arabic persona** named **خليفة** — warm, respectful, patient, idiomatic.
- **Hang up after request_upload_link** — hard rule baked into the system prompt (Rule -1 / Rule 0).
- **Document_type discipline** — always passes `{{document_type}}` from dynamic variables on callback; never defaults to emirates_id silently.
- **Two-call architecture** — first call sends the SMS/WhatsApp link and hangs up; backend dials back after the upload arrives.
- **Five callback flavours**: `document_uploaded`, `document_request`, `decision_ready`, `plan_selection`, `decision_confirmed`.
- **Dynamic variables**: `{{citizen_phone}}`, `{{document_type}}`, `{{validation_summary_*}}`, `{{decision_summary_*}}`, `{{plan_options_*}}`, `{{first_message_*}}`.
- **Plan-selection mode** — reads EMI options to citizen, records `record_plan_choice`.
- **Outbound call API** `/api/elevenlabs/call` with caller-id resolution fallback chain (conversation binding → ElevenLabs lookup → Twilio call lookup → body → call store).
- **Conversation initialiser** `/api/elevenlabs/conversation-init` binds caller-id to the current case.
- **Phone-number discovery** `/api/elevenlabs/phone-numbers`.
- **WhatsApp companion agent** at `+1 555 984 4717` for media-receipt acknowledgement.

### 2.4 Document pipeline

- **Token store** with per-`(phone, document_type)` invalidation — minting a new token kills any stale token for the same slot so the citizen can't accidentally upload to the wrong place.
- **`/api/tools/request-upload-link`** — mints token, sends SMS via Twilio or WhatsApp via UltraMsg with branded copy.
- **`/api/tools/check-documents`** — polled by Khalifa to verify a doc has arrived.
- **`/api/tools/validate-document`** — Claude Opus 4.7 vision; bilingual structured outputs; cross-checks claimed-by-citizen vs extracted values; rule R-115 freshness gate (docs < 90 days); composes `agent_should_say` for the callback.
- **`/api/tools/verify-identity`** stub — returns case + missing_documents.
- **`/api/tools/escalate-to-officer`** — logs the handoff + emits agent_should_say.
- **`/api/tools/record-plan-choice`** / **`record-decision-response`** — capture the citizen's reply to a plan/decision.
- **WhatsApp media webhook** `/api/twilio/whatsapp` (Twilio sandbox) — receives media + body, persists to the case-state inbox.
- **WhatsApp agent bridge** `/api/elevenlabs/whatsapp-tool` — cross-agent (voice → WhatsApp) document notification.
- **Officer-side document review** `/api/officer/verify-document`, `/api/officer/revalidate-document`.
- **Document viewer** `/api/calls/document/[id]` — auth-gated serving of stored uploads.

### 2.5 Decision delivery

- **Plan offer** `/api/officer/offer-plans` — officer offers EMI options.
- **Decision sign-off** `/api/officer/sign-decision` — federal e-signature.
- **Decision delivery** `/api/officer/deliver-decision` — outbound Khalifa call carrying the verbatim decision.
- **Case action log** `/api/officer/case-action` — every officer click recorded with audit metadata.
- **Decision register** `/api/decisions` — searchable history of all signed decisions.

### 2.6 Federal Agent Mesh

- **Mesh visualization** `/mesh` — hub-and-spoke diagram with Tasreeh (housing decisions) + Hisaab (payments) + seven future-slot agents (Tawthiq notarization, Rukhsa licensing, Tashghil labour, Sakaneh housing alloc, Siha health, Amn identity, Wifaq foreign).
- **Live A2A conversation log** — Tasreeh ↔ Hisaab handoff messages stream in real time.

### 2.7 Admin & demo

- **Demo seeding** `/api/admin/seed-demo` — loads Mohamed's hero case + 14 filler cases.
- **Demo reset** `/api/admin/reset` — wipes all session state for a clean pitch.
- **Dashboard** `/dashboard` — three-column live "agent mode": scrolling thought stream, live case card with stopwatch, Hisaab mesh panel slides in on handoff. Hit "Run demo" → 90-second scripted simulation plays.

---

## 3. Mustashar — Strategic Country Intelligence

### 3.1 Customizable dashboard

- **`/intel` landing** rendered widget-by-widget in user-controlled order.
- **9 widgets** (toggle on/off, drag-reorder, reset): Hero, **Opportunities**, **News Pulse**, **Commodities**, **Country Spotlight**, **Ask Mustashar console**, **Country profiles grid**, **Case-file peek**, **Session-questions peek**.
- **Customize sheet** with HTML5 drag-and-drop, eye-icon visibility toggle, up/down arrows, Reset-to-defaults.
- **Persistence** via Zustand + localStorage (`tasreeh.intel.dashboard.v1`).

### 3.2 Ask Mustashar console

- **Live-streaming bilingual brief** — SSE typewriter with "Grounded with N live web signals" badge.
- **Three providers**: Perplexity Sonar (primary), Anthropic Claude (fallback + final formatter), OpenRouter (fallback when Anthropic missing).
- **Rich markdown rendering** — bold lead sentence, bullets, headers, inline `[n]` citation markers via custom `MarkdownLite`.
- **Auto-generated charts** when the data warrants — bar / line / area / pie / donut / radar / timeline.
- **One-tap "Add to case file"** with feedback animation.
- **Copy / Export PDF** of the answer.
- **Follow-up chips** — Mustashar suggests next questions; click to auto-submit.
- **Auto-submit from URL** — voice agent navigates to `/intel?ask=…` → console auto-fills + submits.

### 3.3 Demo killers (the federal-trust + judge-wow features)

- **Citation drill-down** — hover any `[1]` marker → portaled hover-card with the extracted quote (italicized blockquote), source-type badge, 5-dot confidence, "posted 4h ago" age, click-through to source. Renders via `MarkdownLite.renderCitation`.
- **Provenance badges** — every Sources row shows source type (News / Web / Profile / UAE baseline / Vision / Officer), confidence dots, relative age. Federal-audit-ready in one glance.
- **Diplomatic ↔ Balanced ↔ Direct tone slider** — live above the brief. Tap a tone → same facts re-stream in a new register (hedge density, imperative count, sentence length all shift).
- **Daily Brief** — composed from tracked countries + the live Relationship Memory: top overdue commitments, freshest alert, strongest opportunity on the table. Spoken aloud by Mike on command.
- **Relationship Memory** — per-country commitments (title, due, status) and signal history; "what's overdue" voice query reads them back.
- **Commitment Tracker** envoy view.

### 3.4 News Pulse widget

- **Per-country news cards** for up to 10 tracked countries (chip selector with `+ Add country`).
- **Live auto-refresh** every 90 s + on window focus.
- **"X new this hour" pulse badge** when fresh items arrive.
- **Each card**: country header with code, last 5 headlines with source + relative timestamp, hover-to-reveal external-link icon.
- **Persistence** — both the country list AND the last-fetched cache survive page reloads so the widget never blanks.
- **Batch endpoint** `/api/intel/news?codes=…` keeps NewsAPI quota minimal.

### 3.5 Commodities widget

- **Spot prices** for WTI, Brent, Natural Gas, Gold, Silver, Platinum, Palladium, Copper, Aluminum, AED/USD.
- **Auto-refresh** every 60 s + on focus.
- **Tile flash on tick** — green when price ticked up since last poll, red on tick down.
- **"Live / Mixed / Indicative" status badge** — falls back to indicative data if Yahoo Finance is unreachable so the widget always renders.
- **Grouped by category** — Energy / Precious / Industrial metals / Currency.
- **Endpoint** `/api/intel/commodities` (Yahoo Finance public quote API, no key required).

### 3.6 Country profiles

- **Profile pages** `/intel/country/[code]` — overview, government, economy, energy mix, infrastructure, priorities, UAE relations, opportunities, risks, monitoring feed, leaders.
- **Live news refresh per country** `/api/intel/profile/[code]/news` — Claude formats real NewsAPI articles into Mustashar's dated monitoring feed.
- **Profile refine** `/api/intel/profile/[code]/refine` — conversational editing of any profile section.
- **Country grid** with score chips (economy / energy / infra) and "Researched" badge for generated profiles.
- **Country Spotlight widget** — snap pages: key stat + top opportunity + one risk per country, rotating.

### 3.7 Research, Brief, Dossier, Compare

- **Live research** `/intel/research?q=…` — streams a whole new country profile as it's written, then opens the finished page. Powered by `/api/intel/research`.
- **Executive brief** `/intel/brief/[code]` — 15-minute test format, executive summary + talking points + slide-ready outline. `/api/intel/brief`.
- **Dossier** view via `/api/intel/dossier`.
- **Compare** `/intel/compare` — benchmark any two countries against the UAE across 6 strategic dimensions. Radar chart + side-by-side scorecards.
- **Portfolio of opportunities** `/intel/portfolio` — ranked global opportunities (partnership / investment / knowledge / trade) by horizon and confidence. Powered by `/api/intel/portfolio`.
- **Opportunities widget** on the dashboard — top global plays ranked by confidence dots.

### 3.8 Case file

- **Live case-file builder** `/intel/casefile` — Q&As, notes, charts, profiles, and briefings stacked into a single document.
- **Conversational refinement** — `CaseFileTalk` panel: dictate "tighten the second section" / "add a chart of trade volume" / "translate the opening paragraph".
- **Streamed drafting + refining** via `/api/intel/casefile/draft` and `/api/intel/casefile/refine`.
- **Saved library** `/intel/casefiles` — every case file you've kept; click to reopen.
- **Smart add** — voice can pick a question by position ("the first one"), topic ("the one about Egypt"), or set ("all of them") and add to the active case file.
- **Smart remove** with the same selection grammar.
- **One-click PDF export**, "Copy markdown", suggested-action chips.

### 3.9 Markets view

- **`/intel/markets`** — dedicated full-page commodity / FX terminal (Bloomberg-style).
- **`/intel/news`** — full-page news room view.

### 3.10 Mike — the voice agent

- **Web Speech API** voice recognition + ElevenLabs TTS playback (Flash v2.5 by default).
- **English greeting** *"Hello, this is Mike from Country Intelligence — how can I help?"*; Arabic equivalent on toggle.
- **Mic sensitivity tuning** — `maxAlternatives = 3`, picks the longest non-empty transcript across alternatives; 30 ms restart delay on `onend` / `onerror`; explicit recovery on network errors.
- **Final-flush buffer** (500 ms) — merges pause-split utterances into one before processing.
- **Vignette overlay** — page dims with "Mike is doing the work" caption while processing.
- **Cleaned chat turn** — shows *"I'm asking …"* instead of raw ASR text.
- **Voice answers are short** (1–3 spoken sentences) when called via the voice mode; rich brief shown on screen when the question is routed to Ask Mustashar.
- **Hand-off to Ask console** — any strategic question auto-navigates to `/intel?ask=…` so the rich brief renders live on screen.

### 3.11 Smart command surface (LLM-routed)

Intents currently routed by `/api/intel/voice-command`:

- `ask` (strategic question — meta wrappers like "ask Mustashar about X" stripped)
- `clarify` (vague topic → Mike asks back with 2–4 concrete angles)
- `research` (new country)
- `open_country` (existing profile)
- `navigate` (compare / portfolio / case file / case files / research / home) — STRICT: requires a nav verb
- `count` (case-file rows, ask history, tracked countries, saved case-files, opportunities for a country)
- `add_to_casefile` / `remove_from_casefile` / `clear_casefile` — with smart selection over recent questions & case-file rows
- `read_back` (re-speak the last answer)
- `brief_me` (Daily Brief speech)
- `whats_overdue` (Relationship Memory: overdue commitments)
- `log_commitment` (capture a new commitment)

ASR-tolerance built into the prompt: "case fine / case foal" → case file; "Mustafa / Mr sure" → Mustashar; "Golf Britain" → Gulf region; "petrol / petrolium" → petroleum; country-name garbles fixed.

### 3.12 Mustashar workspace stores

- **Ask History** (`useAskHistory`) — every Q&A this session for smart-add resolution.
- **Case File** (`useCaseFile`) — current document with streaming drafting state.
- **Dashboard layout** (`useDashboard`) — widget order + hidden set, persisted.
- **Tracked News** (`useTrackedNews`) — country chips + cached news snapshot, persisted.
- **Relationship Memory** (`useRelationship`) — per-country commitments + signals.
- **Workspace** (`useWorkspace`) — top-bar context (active focus country, mode).

### 3.13 Other Mustashar bits

- **Command palette** (`CommandPalette.tsx`) — ⌘K-style quick switcher.
- **Briefing doc** for executive presentations.
- **Leader one-pager** view.
- **Profile chat** (`ProfileTalk.tsx`) — chat with the country profile.
- **Risk panel + monitoring feed** per profile.
- **Score radar** + indicator rows.
- **Envoy mode** (`/envoy`) — Daily Brief + Pulse Board + Commitment Tracker.

---

## 4. Cross-cutting infrastructure

### 4.1 LLM stack

- **Anthropic Claude Opus 4.7** primary — strict tool-use for structured outputs, adaptive thinking, prompt caching (`shared/prompt-caching.md` patterns).
- **OpenRouter** fallback when Anthropic is unset.
- **Perplexity Sonar** primary for live-web Ask + Research; deeper `sonar-pro` for research gathering.
- **NewsAPI** for country news monitoring + cross-cited in Ask + Daily Brief.
- **Model overrides** via env (`MUSTASHAR_MODEL`, `MUSTASHAR_SMART_MODEL`, `OPENROUTER_*`, `PERPLEXITY_*`).

### 4.2 Voice + comms

- **ElevenLabs Conversational AI** for Khalifa (Arabic federal) + Mike (Mustashar TTS).
- **Twilio** voice (Khalifa phone), WhatsApp Sandbox webhook, SMS upload-link delivery.
- **UltraMsg** WhatsApp gateway (production WhatsApp channel for upload links).
- **`TOOL_SHARED_SECRET`** Bearer-auth for the ElevenLabs → backend tool callbacks.

### 4.3 Streaming + SSE

- **Server-Sent Events** for every live surface (Ask, research, case-file drafting/refining, dashboard events).
- **`consumeSSE`** client helper for ergonomic event handling.
- **Partial-JSON streaming** (`stream-json.ts`) — partial answer extracted from a streaming tool-input buffer for typewriter UX.

### 4.4 Operational

- **Standalone Next 14.2.35 build** — PM2 deployment via `deploy.sh`:
  - `git reset --hard origin/main`
  - `npm install`
  - `next build`
  - copies `.next/static`, `public/`, **`.next/server/pages`** (the legacy `_error.js` fallback the standalone tracer misses), `.env.local` into `.next/standalone/`
  - restarts PM2.
- **Post-build copy script** `scripts/post-build-copy.js` + `npm run build:deploy` for non-shell environments.
- **postcss override** to `^8.5.10` to clear the XSS advisory inside Next's bundled deps.

### 4.5 Mock + simulation

- **12 mock arrears cases** with hero case `AH-2847` (Ahmed) for the Tasreeh demo flow.
- **18 governance rules** with EN + AR descriptions.
- **5 mock voice calls** with full transcripts for the calls drill-down.
- **9-agent mesh** definition for the federal-mesh page.
- **90-second scripted timeline** for the `/dashboard` showpiece simulation.

### 4.6 Diagnostics & dev

- **Inbox viewer** `/api/tools/inbox` (dev-only) — peek at the WhatsApp / upload inbox.
- **Verbose logs** on `[request-upload-link]` showing caller-id resolution source.
- **Action queue** `/api/officer/queue` — pending officer actions.
- **Decision test** `/api/rules/test` — try a rule against a case JSON.
- **Conversation init** `/api/elevenlabs/conversation-init` — binds `conversation_id` to a phone.

---

## 5. Reference of every route

### App pages
- `/` marketing landing
- `/login` UAE Pass sign-in
- `/citizen` application form
- `/citizen/status/[caseId]` citizen status timeline
- `/dashboard` agent-mode showpiece
- `/officer` officer console
- `/officer/arrears-cases/[caseId]` per-case cockpit
- `/officer/calls` + `/officer/calls/[callId]` live calls
- `/officer/rules` governance rules editor
- `/officer/fairness` self-audit dashboard
- `/intel` Mustashar customizable dashboard
- `/intel/country/[code]` country profile
- `/intel/research` live research stream
- `/intel/brief/[code]` executive brief
- `/intel/compare` country comparison
- `/intel/portfolio` opportunity portfolio
- `/intel/casefile` + `/intel/casefiles` case file builder + library
- `/intel/markets` commodities terminal
- `/intel/news` news room
- `/mesh` federal agent mesh
- `/upload/[token]` citizen secure upload page

### API
- `auth/uaepass/{login, callback, logout}` + `auth/me`
- `elevenlabs/{call, conversation-init, phone-numbers, whatsapp-tool}`
- `tools/{request-upload-link, check-documents, validate-document, verify-identity, escalate-to-officer, request-document, record-plan-choice, record-decision-response, inbox}`
- `twilio/whatsapp`
- `upload/[token]` + `upload/[token]/meta`
- `officer/{queue, case-action, create-case, log-call, nl-command, offer-plans, deliver-decision, sign-decision, verify-document, revalidate-document, send-whatsapp}`
- `officer/arrears/{case, request-link}`
- `calls/[callId]` + `calls/document/[id]`
- `decisions`
- `fairness/live`
- `rules` + `rules/[id]` + `rules/test`
- `admin/{seed-demo, reset}`
- `intel/{ask, brief, casefile, casefiles, commodities, countries, dossier, news, portfolio, research, voice-command, voice-tts}`
- `intel/casefile/{draft, refine}`
- `intel/profile/[code]/{route, news, refine}`

---

## 6. Required env vars (production)

```
# Auth
UAEPASS_CLIENT_ID                         (production: id.uaepass.ae app id)
UAEPASS_CLIENT_SECRET
UAEPASS_AUTHORIZE_URL / TOKEN_URL / USERINFO_URL / LOGOUT_URL
UAEPASS_SCOPE                             (urn:uae:digitalid:profile:general)
UAEPASS_ACR_VALUES
AUTH_SESSION_SECRET                       (>=32 chars)
AUTH_SESSION_TTL                          (seconds; default 28800)
AUTH_FORCE_ORIGIN                         (pinned production origin)
OFFICER_ALLOWLIST                         (CSV; empty = any UAE Pass user)

# Voice
ELEVENLABS_API_KEY / AGENT_ID / AGENT_PHONE_NUMBER_ID
ELEVENLABS_WHATSAPP_AGENT_ID / PHONE_NUMBER_ID
ELEVENLABS_TTS_MODEL                      (default eleven_flash_v2_5)
ELEVENLABS_MUSTASHAR_VOICE_ID

# Comms
TWILIO_ACCOUNT_SID / AUTH_TOKEN / SMS_FROM / WHATSAPP_FROM
ULTRAMSG_INSTANCE / TOKEN

# AI
ANTHROPIC_API_KEY                         (required for vision + Ask)
MUSTASHAR_MODEL / MUSTASHAR_SMART_MODEL   (overrides)
OPENROUTER_API_KEY (+ overrides)          (fallback path)
PERPLEXITY_API_KEY (+ overrides)          (live web)
NEWSAPI_KEY                               (News Pulse + per-country news)

# App
PUBLIC_BASE_URL                           (public origin for SMS links)
INTERNAL_BASE_URL                         (internal callbacks)
TOOL_SHARED_SECRET                        (Bearer for tool endpoints)
```

---

## 7. What is NOT yet built (roadmap)

- "Call me back, Excellency" — live phone-briefing on stage button.
- "Catch Me Up" — 30-second voice digest of overnight changes.
- Stress-test / Devil's advocate mode on any brief.
- Oil-shock what-if simulator on the Commodities widget.
- Hisaab payment-scheduling agent (currently a placeholder on `/mesh`).
- Cross-country sentiment overlay on the country grid (news sentiment chips).
- Meeting-driven pre-meeting briefer (calendar integration).
- Officer pattern-recognition (*"You've asked about hydrogen 8 times — want a watchlist?"*).
- Full Next 16 security patch (currently keeping Next 14.2.35 for pilot stability).

---

*Document generated 2026-06-11. For deeper architectural reference, see `PROJECT_CONTEXT.md`.*
