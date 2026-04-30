# Vision Talk

Vision Talk is a simple image chatbot that describes images and answers follow-up questions about them.

## Project Structure

- `Backend/`
  - `server.js` - Express backend that handles image uploads and forwards requests to the Groq API.
  - `.env` - API key and port configuration.
  - `package.json` - backend dependencies and scripts.
- `frontend/`
  - `index.html` - static UI.
  - `style.css` - styles for chat interface.
  - `script.js` - client app logic for uploading images and sending chat messages.

## Quick Start

1. Open a terminal.
2. Navigate to the backend folder:
   ```sh
   cd Backend
   ```
3. Install dependencies:
   ```sh
   npm install
   ```
4. Start the server:
   ```sh
   npm start
   ```
5. Open the app in your browser:
   ```sh
   http://localhost:3000
   ```

## Environment

Create a `.env` file in `Backend/` with:

```env
GROQ_API_KEY=your_groq_api_key_here
PORT=3000
```

## Features

- Upload image files: JPEG, PNG, GIF, WEBP
- Automatic image preview
- Image description and conversational follow-up
- Clear chat history
- Plain-browser frontend with no build step

## Notes

- The frontend is served directly by the backend.
- Maximum image upload size is 10MB.
- No separate frontend build is required.
