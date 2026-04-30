# Vision Talk User Guide

## What is Vision Talk?

Vision Talk lets you upload an image and get an AI-powered description and follow-up answers about the image.

## How to Use

1. Start the backend server:
   - Open a terminal
   - `cd Backend`
   - `npm install` (first time only)
   - `npm start`
2. Open a browser and go to:
   - `http://localhost:3000`

## Upload an Image

- Click the upload button
- Choose a supported image:
  - JPEG
  - PNG
  - GIF
  - WEBP
- The image preview appears before sending

## Ask a Question

- Type your question in the text area
- Press `Enter` to send
- Use `Shift + Enter` to insert a new line
- You can send a question without an image or follow up after an image description

## Clear Conversation

- Click the `Clear` button to reset the chat and remove history

## Supported File Limits

- Maximum image size: 10MB
- Supported image formats: JPEG, PNG, GIF, WEBP

## Tips

- Upload an image first to get an initial description
- Then ask questions like:
  - "What is the setting?"
  - "How many people are there?"
  - "What colors stand out?"
- If you want a fresh conversation, click `Clear`

## Troubleshooting

- If nothing happens:
  - Make sure the backend server is running
  - Refresh the page
- If the image fails:
  - Use a supported format
  - Keep the image under 10MB
- If the app shows an error:
  - Wait a moment and try again
  - Check the backend console for API errors

## Notes

- The frontend and backend run together at `http://localhost:3000`
- The app uses AI to describe images and answer questions conversationally

```// filepath: USER_GUIDE.md
# Vision Talk User Guide

## What is Vision Talk?

Vision Talk lets you upload an image and get an AI-powered description and follow-up answers about the image.

## How to Use

1. Start the backend server:
   - Open a terminal
   - `cd Backend`
   - `npm install` (first time only)
   - `npm start`
2. Open a browser and go to:
   - `http://localhost:3000`

## Upload an Image

- Click the upload button
- Choose a supported image:
  - JPEG
  - PNG
  - GIF
  - WEBP
- The image preview appears before sending

## Ask a Question

- Type your question in the text area
- Press `Enter` to send
- Use `Shift + Enter` to insert a new line
- You can send a question without an image or follow up after an image description

## Clear Conversation

- Click the `Clear` button to reset the chat and remove history

## Supported File Limits

- Maximum image size: 10MB
- Supported image formats: JPEG, PNG, GIF, WEBP

## Tips

- Upload an image first to get an initial description
- Then ask questions like:
  - "What is the setting?"
  - "How many people are there?"
  - "What colors stand out?"
- If you want a fresh conversation, click `Clear`

## Troubleshooting

- If nothing happens:
  - Make sure the backend server is running
  - Refresh the page
- If the image fails:
  - Use a supported format
  - Keep the image under 10MB
- If the app shows an error:
  - Wait a moment and try again
  - Check the backend console for API errors

## Notes

- The frontend and backend run together at `http://localhost:3000`
- The app uses AI to describe images and answer questions conversationally
