# Chat Privado

## Overview
A private, ephemeral real-time chat between exactly two people. Protected by a shared password, with no message persistence - everything disappears on page reload.

## Features
- Password-protected access (stored in CHAT_PASSWORD secret)
- Real-time messaging via Socket.io
- Maximum 2 users at a time
- Typing indicator
- Dark theme (#0b0b0d)
- Ephemeral messages (no storage)
- Send with Enter key

## Tech Stack
- **Frontend**: React, TypeScript, Tailwind CSS, Socket.io-client
- **Backend**: Express.js, Socket.io

## Required Environment Variables
- `CHAT_PASSWORD`: The shared password for chat access (required)

## Project Structure
```
client/src/
  pages/chat.tsx    - Main chat component with password modal
  index.css         - Dark theme styles
server/
  routes.ts         - Socket.io server with authentication
  index.ts          - Express server setup
```

## Running
The app runs on port 5000. Users need the password to access the chat.
