## Goal
Extend the existing multi-language support to add **Hindi (hi)**, **Marathi (mr)**, and **Kannada (kn)** across:
- Frontend UI (language switch + translated copy)
- Backend locale handling and localized auth/errors
- Chat template responses (the template intents handled by `responseEngine`)

## Assumptions
- Locale codes will be: `en`, `fr`, `hi`, `mr`, `kn`.
- Initial scope is **UI + template chat** localization (not perfect translation of arbitrary Claude fallback text).

## Phase 1 — Frontend: add locales + switcher options
1) Add new locale JSON files:
   - `frontend/src/i18n/locales/hi.json`
   - `frontend/src/i18n/locales/mr.json`
   - `frontend/src/i18n/locales/kn.json`
2) Update i18n configuration:
   - Expand `SUPPORTED_LOCALES` and resources map in `frontend/src/i18n/i18n.js` to include `hi/mr/kn`.
   - Keep `X-Locale` header propagation unchanged (it already exists).
3) Update language switcher:
   - Add options for `HI`, `MR`, `KN` in `frontend/src/components/Layout.jsx`.
4) Verify UI coverage:
   - Ensure keys used by Login/Register/Forgot/Reset/Chat/Trips/Explore exist in all new locale files.
   - Fix any missing keys by falling back to English or adding translations.

## Phase 2 — Backend: enable locales + localized auth/errors
1) Expand supported locales:
   - Update `backend/i18n/index.js` to add `hi`, `mr`, `kn` message catalogs.
   - Add these locales to `SUPPORTED_LOCALES`.
2) Locale detection:
   - Update `backend/middleware/localeMiddleware.js` to map Accept-Language prefixes:
     - `hi*` → `hi`, `mr*` → `mr`, `kn*` → `kn`.
3) Auth route localization:
   - Ensure `backend/routes/auth.js` error mapping continues to work for new locales.
4) Smoke verify:
   - Call `/api/auth/*` endpoints with `X-Locale: hi|mr|kn` and confirm error strings return localized messages.

## Phase 3 — Chat templates: add hi/mr/kn for template intents
Current state: `backend/services/responseEngine.js` uses an `isFrench()` branch for translations.
We will refactor to support multiple locales safely:
1) Replace the single `isFrench()` branching with a `locale` switch:
   - Create helpers like `getLang(locale)` returning `en|fr|hi|mr|kn`.
2) Add translated templates for:
   - `welcome`, `tripPlan`, `itinerary`, `budget`, `flights`, `hotels`, `packing`, `weather`, `recommend`, `preferences`
3) Keep fallback behavior:
   - If locale is not supported or a template is missing, fall back to English.
4) Ensure chat message metadata keeps `meta.locale` (already implemented) so history rendering remains consistent.

## Phase 4 — Verification
1) Frontend build:
   - Run `npm run build` in `frontend` to ensure JSON locales are valid and bundle succeeds.
2) Runtime sanity:
   - Start NLP (5001), backend (3000), frontend (5173).
   - Switch UI language to HI/MR/KN and confirm:
     - Navbar + auth pages strings change
     - Chat welcome + quick prompts change
     - Chat template intents return localized replies
3) Backend checks:
   - Confirm `/health` still works.
   - Confirm localized 401/500 and auth error messages are localized.

## Files Expected to Change (after approval)
- Frontend:
  - `frontend/src/i18n/i18n.js`
  - `frontend/src/i18n/locales/{hi,mr,kn}.json` (new)
  - `frontend/src/components/Layout.jsx`
- Backend:
  - `backend/i18n/index.js`
  - `backend/middleware/localeMiddleware.js`
  - `backend/services/responseEngine.js`

## Acceptance Criteria
1) Language dropdown offers EN/FR/HI/MR/KN, persists selection, and sends `X-Locale`.
2) Main UI pages render fully translated for hi/mr/kn (no missing-key raw output).
3) Auth error messages and auth route messages are localized for hi/mr/kn.
4) Template chat intents produce localized replies for hi/mr/kn with English fallback.

