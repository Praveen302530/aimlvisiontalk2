# Vision Talk Developer Guide

## Overview

Vision Talk is built as a lightweight web app with:

- Backend: Node.js, Express, Multer, Axios
- Frontend: plain HTML, CSS, vanilla JavaScript
- API: `/api/chat` handles multipart form data containing optional `message`, `image`, and `history`

## File Structure

- `Backend/server.js`
- `Backend/.env`
- `Backend/package.json`
- `frontend/index.html`
- `frontend/style.css`
- `frontend/script.js`

## Backend Architecture

### `server.js`

- Uses `express` to serve static frontend content from `../frontend`
- Adds `cors`, `express.json()`, and file upload support via `multer`
- Accepts `POST /api/chat`
  - `message` field: text prompt
  - `image` field: optional image file
  - `history` field: JSON string of previous user/assistant messages
- Builds a chat payload for Groq
- Converts uploaded image to base64
- Sends request to `https://api.groq.com/openai/v1/chat/completions`
- Returns `{ reply }` JSON

### Upload Behavior

- Saves uploaded file temporarily to `Backend/uploads`
- Removes temp file after reading
- Validates MIME types: `image/jpeg`, `image/png`, `image/gif`, `image/webp`
- Limits uploads to 10MB

## Frontend Architecture

### `frontend/index.html`

- Chat UI with sidebar, header, chat window, preview bar, input area
- Uses `script.js` for behavior

### `frontend/script.js`

- Maintains:
  - `conversationHistory`
  - `selectedImageFile`
  - `isLoading`
- Handles:
  - image selection and preview
  - message input auto-resize
  - Enter to send, Shift+Enter for newline
  - sending `FormData` to backend
  - rendering user and AI bubbles
  - error handling and toast notifications

### API Request Contract

Request:
- `message`: optional text
- `image`: optional file
- `history`: JSON string of previous turns

Response:
- JSON `{ reply: string }`

## Running Locally

From `Backend/`:
- `npm install`
- `npm start`
- For development auto-reload:
  - `npm run dev`

## Extending the App

Possible enhancements:
- Add drag-and-drop image support
- Persist history in localStorage
- Add audio input or voice responses
- Add image thumbnails for previous uploads
- Add loading state or retry button
- Add backend logging and more robust validation

## Debugging

- Check backend logs in terminal
- Confirm `.env` contains `GROQ_API_KEY`
- Confirm server is reachable at `http://localhost:3000`
- If API returns 401/429, check key or rate limit
- Use browser devtools Network tab for request details

## Notes

- The frontend has no npm dependencies; all logic is client-side browser JS.
- The backend is the only Node.js component.
