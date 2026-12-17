# SSMCstrangers — Real-Human Anonymous Chat

Real-time 1-on-1 anonymous chat modeled after **Two Strangers**, styled with a **Royal & Medical** theme in English. **Zero bots** — only real humans connected to the server are paired together.

## Key Features
- **Exact Hero Tagline:** `"Talk to the Salimullahr nati-puti roaming around you, completely anonymously."`
- **No Popular & No Hashtag Sections**
- **Real 2-Human Pairing:** Uses Node.js + Express + Socket.IO FIFO matchmaking queue so two actual users talk live.
- **Server-Side 3-Strike / 24-Hour Auto-Ban:** Every message is checked on the server before relaying (English, Banglish, and Bengali sexual/profanity filter). 3 violations within a rolling 24-hour window suspend the user's device/IP for **24 hours**, persisted in `data/moderation.json`.
- **Contact Masking:** Phone numbers, emails, and URLs are automatically masked with `***` before delivery.
- **Live Controls:** Typing indicator, quick reactions, report & next, block, download transcript, and dark/light Royal theme.

## Run Locally
1. Install Node.js 18+
2. Open a terminal inside this folder and run:
   ```bash
   npm install
   npm start
   ```
3. Open `http://localhost:3000` in **two different browser tabs or devices** on the same network, click **Start Chatting** on both, and chat live!

## Free Hosting / Live Deployment
You can deploy this exact folder directly to any Node.js host:
- **Render:** Create a **New Web Service**, connect your repo, set Build Command to `npm install`, Start Command to `npm start`.
- **Railway / Fly.io / VPS:** Same `npm install` + `npm start`. It automatically binds to `process.env.PORT`.
