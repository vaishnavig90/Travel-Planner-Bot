## Goal

Add multi-language (i18n) support across the platform:

* Frontend UI language switch + translated UI copy

* Backend locale handling so API can return localized text where applicable

* Chat responses localized (at least for template-based intents), with a safe fallback strategy

## Non-Goals (initial release)

* Fully re-training the custom NLP model for every language

* Automatic, perfect translation of arbitrary free-form AI responses without configured providers

* Translating user-generated content already stored in the database

## Current Architecture Snapshot

* Frontend: React + Vite + Tailwind, calls backend via `/api` proxy with cookies

* Backend: Node/Express with cookie-based sessions + SQLite

* NLP: Python/Flask intent+entity service; backend calls it

## Target Behavior

1. Users can pick a language in the UI (persisted locally; optionally synced to backend profile later).
2. Every API call carries locale (e.g., `Accept-Language: fr-FR` or `X-Locale: fr`).
3. Backend selects locale per-request and:

   * Returns localized validation/errors where feasible

   * Returns localized chat replies for template-driven intents
4. If a translation is missing:

   * UI falls back to English

   * Backend/chat falls back to English
5. If user chooses a non-English locale, the chat pipeline still works:

   * Intent routing remains functional (best-effort) via either (A) language-specific NLP, or (B) translate-to-English before NLP, then translate reply back.

## Implementation Plan

### Phase 0 — Inventory & Decisions (read-only)

1. Identify all user-facing strings in frontend pages/components and backend responses that should be localized.
2. Confirm which languages to support for v1 (recommended: en + 2–4 languages).
3. Decide locale propagation mechanism:

   * Preferred: `Accept-Language` header (standard)

   * Supplement: `X-Locale` header from UI selection for deterministic behavior

### Phase 1 — Frontend i18n (UI)

1. Add an i18n library and wiring

   * Use an established React i18n solution (e.g., i18next + react-i18next) if not already present.

   * Initialize i18n at app bootstrap and provide a `t()` translation hook to pages/components.
2. Create translation resources

   * `frontend/src/i18n/locales/en.json`

   * `frontend/src/i18n/locales/<lang>.json` (one per supported language)

   * Keep keys stable and namespaced (e.g., `auth.login.title`, `chat.quickPrompts.*`).
3. Language switcher

   * Add a small UI control in the global layout (likely \[Layout.jsx]) to select language.

   * Persist selection in `localStorage`.

   * On change, update i18n language and update axios headers (`Accept-Language` or `X-Locale`).
4. Migrate UI strings

   * Replace hardcoded copy in pages (Login/Register/Forgot/Reset, Chat, Explore, Trips, Trip details) with translation keys.

   * Ensure date/number formatting respects locale (Intl APIs) for prices/times.
5. Verification

   * Manual check: switch languages and confirm UI updates without reload.

   * Confirm API calls include locale header.

### Phase 2 — Backend locale resolution + localized responses

1. Add locale middleware

   * Determine locale from `X-Locale` (if present), else `Accept-Language`, else default `en`.

   * Normalize to a supported set (e.g., `en`, `fr`, `es`, `hi`).

   * Attach `req.locale`.
2. Add a tiny i18n utility for backend

   * A `t(locale, key, params?)` function with message catalogs per language.

   * Start with backend errors/validation messages that appear in the UI (auth errors, “required” messages, “not found”, etc.).
3. Apply to routes

   * Auth endpoints: return localized `error` messages.

   * Other endpoints: at minimum localize common errors (401, 404, validation).
4. Verification

   * Unit-like smoke checks by calling endpoints with different locale headers and verifying error messages.

### Phase 3 — Localized Chat Responses (template intents)

1. Extend response generation to be locale-aware

   * Update response engine to accept `(entities, locale)` or `(req.locale)` and return localized templates.

   * Store chat templates per locale (same keys across languages).
2. Ensure chat persistence keeps metadata

   * Store `locale` in `meta_json` for each bot message so history renders consistently even if user later changes language.
3. Fallback policy

   * If locale template missing, fall back to English template.

### Phase 4 — NLP + Multi-language Strategy (best-effort)

Because the current NLP model is custom and likely trained on English, add a pragmatic v1 strategy:
Option A (recommended for v1): Translate user text → English → run NLP → generate reply in English templates → translate reply back
Option B: Train separate models per language and route by locale

Proposed v1 execution (Option A):

1. Add a `translate(text, from, to)` service in backend with pluggable providers:

   * If an AI key exists (Gemini/Claude/Kimi), use it for translation

   * Otherwise, for unsupported translation, skip translation and run English NLP (fallback)
2. In `/api/chat`:

   * If `req.locale !== 'en'`, translate incoming message to English before calling NLP.

   * Keep original message stored as-is; store `meta.originalLocale`.

   * After selecting template reply, translate reply back to `req.locale` if needed.
3. Verification

   * Confirm non-English UI + chat works end-to-end with and without translation keys configured.

## Files / Modules Expected to Change (after approval)

* Frontend

  * `frontend/src/main.jsx` (i18n init)

  * `frontend/src/components/Layout.jsx` (language switcher)

  * `frontend/src/pages/*.jsx` (replace strings with `t()`)

  * `frontend/src/i18n/**` (new)

* Backend

  * `backend/server.js` (locale middleware registration)

  * `backend/routes/*.js` (localized errors where needed)

  * `backend/services/responseEngine.js` (locale-aware templates)

  * `backend/services/*` (optional translation service)

  * `backend/services/nlpClient.js` (unchanged unless we add parameters)

## Acceptance Criteria

1. UI language toggle exists and persists selection.
2. At least two languages fully translate the main UI surfaces: Auth pages, Chat, Explore, Trips.
3. Backend respects locale headers for common error messages.
4. Chat template intents (welcome/itinerary/budget/flights/hotels/packing/weather/recommend/preferences) return localized text for supported languages, with English fallback.
5. No breaking changes to existing English behavior.

