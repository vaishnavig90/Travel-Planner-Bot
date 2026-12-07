# Plan: Chat Persistence + Trip Open Flow + Trip Details Page

## Goal
Implement three connected improvements:
1. Save chat history per logged-in user so it is visible after re-login.
2. Fix Trip module **Open** button so it opens chatbot with selected trip context and starts trip-based conversation.
3. Add a **Details** button in Trip module that opens a full trip details page (explore-like) with map, route, flights, hotels, trip summary, and chat history for that trip.

---

## Current issues confirmed
- Chat history currently persists only in browser local storage; not user-account persistent.
- Trip **Open** only selects local card state and does not navigate or hydrate chatbot context.
- No dedicated trip details page route exists; explore-style data is only shown in generic `/explore`.

---

## Implementation Plan

## Phase 1 — Backend data model and APIs

### 1) Add persistent chat tables
- Extend DB schema with:
  - `chat_conversations` (id, user_id, trip_id nullable, title, created_at, updated_at, last_message_at)
  - `chat_messages` (id, conversation_id, role, content, meta_json, created_at)
- Add indexes:
  - conversations by `(user_id, updated_at desc)`
  - messages by `(conversation_id, created_at asc)`
- Keep foreign keys to users/trips with cascade behavior.

### 2) Add chat persistence endpoints
- Create new route module (e.g., `/api/chat-history`) with auth required:
  - `GET /api/chat-history` → list user conversations
  - `GET /api/chat-history/:conversationId/messages` → full message stream
  - `POST /api/chat-history` → create conversation (optional `tripId`)
  - `POST /api/chat-history/:conversationId/messages` → append user/bot messages
  - `PATCH /api/chat-history/:conversationId` → update title / attach trip
  - `DELETE /api/chat-history/:conversationId` → delete conversation

### 3) Integrate `/api/chat` with persistence
- Update chat route flow:
  - accept `conversationId` and optional `tripId`
  - store incoming user message + generated assistant reply
  - when `conversationId` not provided, auto-create conversation
  - return `conversationId` in response payload.
- Keep existing NLP + fallback behavior unchanged.

### 4) Add trip details aggregate API
- Add endpoint:
  - `GET /api/trips/:id/details`
- Response includes:
  - base trip record
  - computed route/map payload
  - related flights and hotels (from selected data and/or fresh travel service fetch)
  - linked chat conversation summary + latest messages
  - documents list and booking summary.

---

## Phase 2 — Frontend chat persistence and trip-open handoff

### 5) Replace local-only chat storage with server-backed conversations
- In `ChatPage`:
  - fetch conversation list from backend on load
  - load selected conversation messages from API
  - persist each send/receive via chat-history endpoints
  - keep local cache only as optional UI optimization, not source of truth.

### 6) Wire trip context into chatbot
- Add navigation contract from Trips to Chat:
  - pass `tripId`, `tripTitle`, destination, dates, budget, and existing `conversationId` (if any).
- In ChatPage:
  - detect incoming trip context via route state/query
  - select/create conversation linked to that trip
  - auto-send a starter system/user prompt like:
    - “Continue planning this trip: {destination, dates, budget}”
  - render clear “Planning for: {trip title}” context badge.

### 7) Fix Trip **Open** button behavior
- Change **Open** action:
  - navigate to `/chat` with selected trip context (instead of only local selection).
- Keep card-selection behavior optional but not primary action.

---

## Phase 3 — Trip Details page (explore-style)

### 8) Create new route/page
- Add route: `/trips/:id/details`
- Build `TripDetailsPage` with sections:
  - trip header (title, destination, dates, budget, status)
  - map + route panel
  - flights and hotels panels
  - itinerary and notes
  - booking summary
  - document vault summary
  - chat timeline block for that trip.

### 9) Add **Details** button in Trips module
- Add `Details` CTA on each trip card.
- Navigate to `/trips/:id/details`.

### 10) Reuse existing Explore components/patterns
- Extract reusable map/results components from Explore page to avoid duplication.
- Keep styling consistent with current cards/tabs and responsive layout.

---

## Phase 4 — Reliability and UX polishing

### 11) Session and context continuity
- Ensure conversation reconnect after logout/login:
  - user sees historical conversations from backend immediately.
- Add graceful handling for missing/deleted conversation/trip links.

### 12) Validation and permissions
- Enforce ownership checks for all conversation and trip detail endpoints.
- Validate `tripId ↔ conversation.user_id` mapping before linking.

### 13) Migration safety
- Non-breaking migration for existing users:
  - if no server conversations, create first conversation on first message.
- Keep backward compatibility for old chat payloads (without `conversationId`).

---

## Verification Plan

### Backend verification
- API tests for:
  - create/list/get/delete conversations
  - append and order messages
  - `/api/chat` persistence behavior with and without `conversationId`
  - `/api/trips/:id/details` shape and auth checks.

### Frontend verification
- Functional flow tests:
  - create trip → Open → chat loaded with trip context
  - send messages → logout/login → history still visible
  - trip **Details** button opens full details page with map/flights/hotels/chat block.

### Regression checks
- Existing chat fallback, image recognition, trips CRUD, and explore search still work.
- Frontend production build and backend startup pass cleanly.

---

## Deliverables
- DB migration/schema updates for chat persistence.
- New chat-history backend routes + trip details aggregate endpoint.
- Updated Chat page with server-backed history and trip-context chat continuity.
- Updated Trips page with working Open behavior and new Details button.
- New TripDetails page integrating map, travel data, and trip-linked chat.
