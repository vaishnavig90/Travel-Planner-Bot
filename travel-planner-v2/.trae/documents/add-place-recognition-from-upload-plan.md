# Plan: Add photo-based place recognition in chat

## Goal
Enable users to upload a photo in the chat window and let the AI chatbot identify which place it is (best guess), then return a structured, chat-friendly response.

## Scope
- Frontend: chat UI upload control + upload/send flow + message rendering.
- Backend: authenticated image-upload endpoint + AI vision analysis service + normalized response.
- Non-goal: full image gallery/storage product or long-term media CDN pipeline.

## Implementation steps

### 1) Define API contract and response format
1. Add a new authenticated endpoint under chat API:
   - `POST /api/chat/recognize-place`
   - Content-Type: `multipart/form-data`
   - Fields:
     - `image` (required file)
     - `sessionId` (optional string, for chat continuity)
     - `message` (optional text like “what place is this?”)
2. Standardize success response JSON:
   - `reply` (chat-ready sentence)
   - `place` object:
     - `name`
     - `city`
     - `country`
     - `landmark_type`
     - `confidence` (0–1)
   - `suggestions` (array of next actions, e.g., “plan trip here”)
3. Standardize error response JSON:
   - `error` code + `message` for invalid file type/size or analysis failure.

### 2) Backend upload handling and validation
1. Add upload middleware dependency for multipart parsing (e.g., `multer`) in backend.
2. In `backend/routes/chat.js`:
   - Add new route handler for `/recognize-place`.
   - Enforce `requireAuth` (already mounted globally for `/api/chat`).
   - Validate:
     - file exists
     - MIME type is image (`jpeg/png/webp`)
     - max size limit (e.g., 5 MB)
3. Use memory storage (buffer-based) to avoid persistent temp files.
4. Return clear 4xx responses for validation failures.

### 3) Backend vision analysis service (Gemini)
1. Create `backend/services/placeRecognitionService.js`.
2. Implement `recognizePlaceFromImage({ imageBuffer, mimeType, userPrompt, sessionId })`:
   - Send image + prompt to Gemini vision-capable API using the project’s Gemini API key.
   - Ask model for strict JSON output with required fields (`name/city/country/type/confidence`).
3. Add robust parsing + fallback:
   - If model output is malformed, normalize to safe default:
     - unknown name with low confidence + human-friendly uncertainty statement.
4. Create a formatter helper to generate `reply` text used directly by chat UI.
5. Add configuration requirements:
   - Use `GEMINI_API_KEY` from backend environment.
   - Add clear startup warning/error when key is missing.

### 4) Wire route to new service
1. In `backend/routes/chat.js`:
   - Import place recognition service.
   - On successful recognition, return the standardized response.
2. Keep endpoint independent from existing text-intent flow so current `/api/chat` behavior is not broken.

### 5) Frontend chat upload UX
1. Update `frontend/src/pages/ChatPage.jsx` input/composer area:
   - Add an image upload button (`input type="file" accept="image/*"`).
   - Show selected file chip/preview state before sending.
2. Add upload-send action:
   - Send multipart request to `/api/chat/recognize-place` with axios.
   - Include active conversation `sessionId`.
3. Conversation rendering:
   - Insert user message indicating uploaded image.
   - Insert bot response using returned `reply`.
   - Optionally render compact place card (name/city/country/confidence).
4. Add loading/error states specifically for image recognition.

### 6) Security and resilience checks
1. Reject unsupported MIME types and oversized files at backend.
2. Ensure no secrets or raw binary are logged.
3. Keep response size controlled and sanitized.
4. Prevent frontend double-submit while upload is in progress.

### 7) Validation plan
1. Manual flow tests:
   - upload known landmark image (expected high confidence)
   - upload generic/unclear image (expected uncertain but graceful reply)
   - invalid file type (expected 400)
   - oversized image (expected 400)
2. Regression checks:
   - existing text-only chat still works
   - flight/hotel intent flows remain unchanged
3. Build verification:
   - frontend production build passes
   - backend runs without route errors.

## File-level change plan
- `backend/package.json` (add upload dependency)
- `backend/routes/chat.js` (new recognize-place route)
- `backend/services/placeRecognitionService.js` (new)
- `backend/services/geminiService.js` (new/extend for image-capable helper)
- `backend/.env` usage (read-only at runtime; no key hardcoding in source)
- `frontend/src/pages/ChatPage.jsx` (upload UI + request + render)

## Acceptance criteria
- User can upload one image directly from chat composer.
- Bot responds with place identification guess in chat within same conversation.
- Response includes place metadata + confidence.
- Validation errors are user-friendly.
- Existing chat behavior remains stable.
