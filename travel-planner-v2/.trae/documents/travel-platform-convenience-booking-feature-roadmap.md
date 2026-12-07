# Plan: Convenience & Booking Feature Roadmap

## Objective
Define a practical feature roadmap to make the travel platform significantly more convenient for users and closer to full booking capability.

## Current baseline (from codebase)
- AI chat planning with intent parsing and place recognition upload.
- Flight/hotel exploration with live providers + fallback estimates.
- External booking links (Google Flights/Skyscanner/Booking/Agoda).
- Auth and protected routes.
- Trip and preference data currently not durable (in-memory in backend; static trips UI).

## Prioritized feature set

### Phase 1 — High-impact convenience (fastest user value)
1. **Saved Trips (real persistence + editable itinerary)**
   - Replace static Trips page with API-backed data.
   - Persist trip title, dates, city, budget, notes, selected flights/hotels.
   - Add create/edit/delete/duplicate trip actions.
2. **User Preferences Profile**
   - Persist travel preferences (budget style, cabin class, pace, hotel type, dietary/mobility constraints).
   - Auto-apply preferences to chat/explore suggestions.
3. **Shareable Trip Links**
   - Generate read-only public trip link.
   - Optional collaborator mode with invite token.
4. **Calendar Export**
   - Export itinerary as `.ics` for Google/Apple/Outlook calendars.
5. **Document Vault**
   - Secure upload for passport/visa/insurance PDFs + checklist status.

### Phase 2 — Smart planning automation
1. **Price Watch & Alerts**
   - Track selected routes/hotels over time.
   - Notify by email/in-app when price drops below threshold.
2. **Best-time & Weather-Risk Advisor**
   - Add seasonal crowd/weather risk scoring for destination/date options.
3. **Daily Auto-Itinerary Generator**
   - Build day-by-day plan from user interests, pace, opening hours, and route optimization.
4. **Nearby Logistics Helper**
   - Airport transfer options, local SIM/eSIM guidance, transport passes, emergency numbers.
5. **Trip Cost Splitter**
   - Group trip expenses and equal-split recommendations.

### Phase 3 — Booking depth
1. **Native booking checkout**
   - Add booking intent flow: traveler details, policy terms, final price breakdown.
   - Integrate payment provider and booking confirmation flow.
2. **Booking lifecycle management**
   - Confirmation page, voucher download, cancellation/refund status.
   - “My bookings” dashboard with timeline updates.
3. **Post-booking support assistant**
   - Rebooking alternatives, delay handling, and support triage.

## Technical implementation plan

### A) Data model & persistence
1. Move trips and user preference data from in-memory storage to persistent DB tables.
2. Add entities:
   - `trips`, `trip_days`, `trip_items` (flight/hotel/activity), `shared_links`
   - `price_watch_rules`, `price_watch_events`, `notifications`
   - `documents`, `bookings`, `booking_payments`
3. Add migration scripts and seed fixtures for dev.

### B) API layer
1. Expand `/api/trips` for full CRUD + nested itinerary items.
2. Add `/api/users/preferences` persistence endpoints.
3. Add `/api/trips/:id/share` for link creation/permissions.
4. Add `/api/travel/price-watch/*` for watch rules + history.
5. Add `/api/bookings/*` for checkout, status, cancel, vouchers.
6. Add `/api/trips/:id/export-ics` endpoint.

### C) Frontend UX
1. Replace static Trips page with API-driven cards/details.
2. Add preference settings panel and “apply to search” toggles.
3. Add share dialog, calendar export button, document upload drawer.
4. Add price watch controls in Explore and Chat result cards.
5. Add booking flow UI:
   - traveler form → payment → success/failure → booking summary.

### D) AI integration
1. Feed stored preferences and active trip context into chat prompt generation.
2. Add recommendation explanations (“why this suggestion”) for trust.
3. Add uncertainty handling and confidence labels for place and itinerary suggestions.

### E) Security, compliance, and reliability
1. Encrypt sensitive documents and redact secrets from logs.
2. Role-based access for shared trips.
3. Rate-limit booking/payment endpoints and add idempotency keys.
4. Add audit logs for booking state changes.

## Suggested delivery order (recommended)
1. **Sprint 1:** Trips persistence + Preferences persistence + Trips UI replacement.
2. **Sprint 2:** Share links + Calendar export + Document vault.
3. **Sprint 3:** Price watch backend jobs + notifications + Explore UI watch controls.
4. **Sprint 4+:** Native booking checkout + booking lifecycle.

## Acceptance criteria by milestone

### Milestone 1 (Convenience Core)
- User can save, edit, and reopen trips after server restarts.
- Preferences influence chat and explore recommendations.
- User can export trip calendar and share a read-only trip URL.

### Milestone 2 (Smart Automation)
- User can create price-watch rules and receive alerts.
- Itinerary can be auto-generated with day-wise structure and budget estimate.

### Milestone 3 (Booking)
- User can complete in-app booking flow and view booking history.
- Confirmation and cancellation states are visible and auditable.

## Risks and mitigations
- **Provider/API instability:** keep fallback providers and robust error normalization.
- **Data consistency for bookings:** use transactional writes and idempotency keys.
- **Security concerns for docs/payments:** encrypt at rest, strict access checks, minimal retention.
