# MockMate AI
Don't practice questions. Practice interviews.

## Run locally (Windows / VS Code)
Install Node.js 22 or newer. Extract this folder, open it in VS Code, and run `npm start` in the terminal. Open http://localhost:3000. No dependencies required.

Demo candidate: demo@mockmate.ai / demo123. Admin: admin@mockmate.ai / admin123. These public demo credentials are for local testing only.

Optional AI: copy `.env.example` to `.env`, supply your Gemini API key and a model ID available to your account, then restart. Otherwise keyword-based scoring is used. Browser voice input and speech synthesis depend on browser support and microphone permission; Chrome or Edge on localhost is recommended. Browser speech services may process audio remotely.

## Features
Animated SVG personas, five interview modes, adaptive follow-ups, microphone and text answers, code submission as text, score reports, history, progress, account creation, simulated verification, profiles, trial limits, simulated plan activation and admin settings. Local JSON data persists in `data/db.json`.

## Architecture and limitations
This is an independent runnable MVP based on the supplied specification, using native Node.js HTTP and vanilla HTML/CSS/JavaScript instead of React/TypeScript/Express. It does not execute submitted code, process real payments, send real emails, support password recovery, provide Gemini TTS, or implement full competency diagnostics. Scoring is a practice heuristic unless Gemini is configured; it is not a validated hiring assessment. Adaptive follow-ups use fixed templates. No real payment data is requested. Plan activation is simulated and does not expire. Do not deploy publicly as-is: remove seeded accounts, add HTTPS, rate limits, token expiry for verification, CSRF protection, session cleanup, robust database and production payment/email integration. Avoid uploading sensitive personal information.
