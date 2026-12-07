# Plan: Replace Landing Page with `index.php` + Full Authentication + Access Control

## 1) Scope and target behavior

1. Replace the current root landing page (`index.html`) with a PHP-based landing/auth entry (`index.php`).
2. Implement complete authentication: registration, login, logout, remember me, password reset.
3. Enforce access control so chat and all existing product features are only available to authenticated users.
4. Add secure password hashing, session lifecycle management, strict validation, SQL injection protection, and robust auth error handling.
5. Verify responsive behavior and cross-browser compatibility for auth and guarded flows.
6. Test full auth lifecycle, including session timeout and post-timeout access restriction.

## 2) Architecture decision for this repository

Current app is React (frontend) + Node/Express (API) + Python NLP.  
To satisfy `index.php` requirement without rewriting core features, use this split:

1. `index.php` becomes the public landing + auth shell page.
2. Authentication remains API-driven in Node/Express (secure, centralized, reusable by existing routes).
3. PHP page submits auth requests to backend API and redirects authenticated users into the existing app.
4. Existing frontend routes/features remain in React, but are guarded by API-backed auth state.

This preserves existing functionality while introducing PHP landing/auth entry.

## 3) Backend implementation plan (security-first)

### 3.1 Persistent auth storage and schema

1. Add a real SQL-backed auth store (SQLite for local-first implementation, upgrade-ready to Postgres/MySQL via adapter pattern).
2. Create schema/migration files for:
   - `users` (id, name, email unique, password_hash, created_at, updated_at)
   - `sessions` (id, user_id, token_hash, user_agent, ip, expires_at, last_seen_at, revoked_at)
   - `password_reset_tokens` (id, user_id, token_hash, expires_at, used_at, created_at)
3. Ensure all queries use parameterized statements/prepared queries only (no string interpolation).

### 3.2 Auth service and middleware

1. Build auth service layer for:
   - register user
   - verify credentials
   - create/revoke session
   - validate active session
   - issue/verify password reset tokens
2. Use `bcrypt`/`bcryptjs` with strong cost factor for password hashing.
3. Implement cookie-based session token (opaque token):
   - `HttpOnly`, `Secure` (prod), `SameSite=Lax` (or Strict where possible)
   - server stores only token hash
4. Add inactivity timeout + absolute timeout checks in session validation middleware.
5. Add middleware:
   - `requireAuth` for protected routes
   - `optionalAuth` for mixed endpoints
   - centralized auth error mapping (`401`, `403`, `429`, validation errors)

### 3.3 Auth routes and validation

1. Replace/extend current `/api/auth` with:
   - `POST /api/auth/register`
   - `POST /api/auth/login`
   - `POST /api/auth/logout`
   - `POST /api/auth/logout-all` (optional but recommended)
   - `GET /api/auth/me`
   - `POST /api/auth/forgot-password`
   - `POST /api/auth/reset-password`
2. Add strict input validation and normalization:
   - name length/charset
   - RFC-compliant email format + normalization
   - password policy (length/entropy/rules)
   - reset token format and expiry checks
3. Add anti-abuse controls:
   - auth route rate limiting
   - generic login failure messages to prevent account enumeration
   - constant-time comparisons for sensitive token checks

### 3.4 Protect existing feature routes

1. Apply `requireAuth` to:
   - `/api/chat`
   - `/api/travel`
   - `/api/trips`
   - `/api/users`
2. Keep only health/basic status endpoints public (`/health`, NLP health if needed).
3. Ensure all protected handlers use authenticated user identity (remove hardcoded `'demo'` usage in trips flow).

## 4) Frontend and access-control implementation plan

### 4.1 React auth state and guarded navigation

1. Add auth state provider (context/hook) that calls `/api/auth/me` on app load.
2. Add guarded route component for all feature pages:
   - Home (if considered feature area)
   - Chat
   - Explore
   - Trips
3. Redirect unauthenticated users to auth entry (`index.php` or dedicated `/login` route depending runtime wiring).
4. Update layout/nav to show authenticated user state and logout action.

### 4.2 Auth UI pages/components

1. Create/refresh login and registration forms with inline validation feedback.
2. Add remember me checkbox in login UI and wire to backend session duration policy.
3. Add forgot-password + reset-password forms with success/error states.
4. Add standardized, user-safe error messaging for auth failures and expired sessions.

### 4.3 HTTP client behavior

1. Configure axios/fetch to send credentials (cookie-based session).
2. Add global `401` interceptor behavior:
   - clear local auth state
   - redirect to login/landing
   - preserve intended destination for post-login return.

## 5) Landing replacement (`index.php`) plan

1. Replace root landing entry with `index.php` as canonical public page.
2. Port current visual sections from `index.html` into `index.php` and keep responsive behavior.
3. Add auth CTAs/forms in `index.php` (login/register entry points).
4. If an active session exists, redirect to app area directly.
5. Keep semantic HTML, accessible forms, keyboard focus handling, and mobile-first layout.

## 6) Password reset implementation details

1. Forgot-password flow:
   - accept email
   - always return generic success response
   - create short-lived reset token record
2. Reset-password flow:
   - validate token, expiry, and unused status
   - hash new password
   - invalidate token after use
   - revoke existing sessions (recommended security default)
3. Delivery mode:
   - development: log reset link/token safely to dev channel
   - production-ready hook: pluggable email provider adapter

## 7) Session timeout + remember me behavior

1. Default session TTL (shorter) for standard login.
2. Extended TTL for remember me sessions.
3. Idle timeout policy:
   - expire if inactive beyond configured threshold
4. Middleware checks timeout and returns controlled `401 Session expired`.
5. Frontend handles timeout by redirecting to login and showing session-expired message.

## 8) Error handling and observability

1. Add centralized error handler for auth-related failures with consistent response format.
2. Log security-relevant events (login success/failure, reset requests, session revocations) without leaking secrets.
3. Ensure no plaintext passwords/tokens are ever logged.

## 9) Responsive design and cross-browser compatibility

1. Validate auth and landing views across:
   - Chrome, Edge, Firefox (desktop)
   - Chrome Android / Safari iOS viewport behavior (responsive checks)
2. Verify form controls, focus states, cookie/session behavior, and route redirects across browsers.
3. Keep existing Tailwind-based responsive patterns consistent with current UI.

## 10) Testing and verification plan

### 10.1 Automated tests

1. Add backend integration tests for:
   - registration validation and duplicate email
   - login success/failure
   - SQL injection payload rejection via parameterized queries
   - protected route access (`401` before auth, `200` after auth)
   - remember me session duration policy
   - forgot/reset password lifecycle
   - session timeout behavior
2. Add frontend tests (or focused E2E) for:
   - route guard redirect
   - login/register UX and error rendering
   - logout and post-logout access denial

### 10.2 Manual end-to-end checklist

1. Register new user → redirected to authenticated area.
2. Logout → protected pages blocked.
3. Login with remember me checked → persistent session across browser restart simulation.
4. Login without remember me → shorter session behavior verified.
5. Trigger forgot password → reset token flow works.
6. Reset password → old password invalid, new password valid.
7. Session timeout simulation → automatic redirect and blocked feature access.
8. Attempt direct API calls to protected endpoints unauthenticated → `401`.

## 11) File-level change map (implementation phase)

1. `index.html` (replace/deprecate) and add `index.php`.
2. `backend/routes/auth.js` (major rewrite/extension).
3. Add backend auth/session/db layers (new modules under `backend/services` and `backend/middleware` + db schema/migrations).
4. `backend/server.js` (cookie parser, auth middleware wiring, protected route wiring).
5. `backend/routes/{chat,travel,trips,users}.js` (enforce authenticated user context).
6. `frontend/src/App.jsx` + new route-guard/auth context files.
7. `frontend/src/components/Layout.jsx` and auth-related pages/components.
8. HTTP client setup in frontend for credentialed requests and auth failure handling.
9. Add test files for backend and frontend auth/access workflows.

## 12) Definition of done

1. `index.php` is the active landing entry and renders correctly on mobile/desktop.
2. Registration/login/logout/remember me/password reset work end-to-end.
3. All feature endpoints/pages require authentication.
4. Passwords are hashed securely; no SQL injection path exists in auth/data access.
5. Session timeout and expiry behaviors are enforced and user-visible.
6. Full test matrix (automated + manual checklist) passes.
