# Kerage Trade AI — Deployment Guide

## What's in this folder
- `server.js` — the proxy server (handles API calls)
- `package.json` — dependencies
- `public/index.html` — your app (already updated to use the proxy)

---

## How to deploy FREE on Railway (recommended — takes ~5 mins)

1. Go to https://railway.app and sign up (free)
2. Click "New Project" → "Deploy from GitHub"
3. Upload this folder to a GitHub repo first:
   - Go to https://github.com/new and create a repo
   - Upload all files (server.js, package.json, and the public folder)
4. Connect the repo to Railway
5. Railway auto-detects Node.js and deploys it
6. You'll get a live URL like: `https://kerage-ai-xxxx.railway.app`
7. Share that link — works on any phone or browser

---

## Alternative: Deploy on Render (also free)

1. Go to https://render.com and sign up
2. New → Web Service → Connect your GitHub repo
3. Build Command: `npm install`
4. Start Command: `node server.js`
5. Deploy — you get a free URL

---

## Run locally (just on your own PC)

1. Install Node.js from https://nodejs.org (LTS version)
2. Open terminal/command prompt in this folder
3. Run: `npm install`
4. Run: `npm start`
5. Open browser at: `http://localhost:3000`

---

## How it works now

Before:  Browser → Anthropic API (BLOCKED by CORS)
After:   Browser → Your Server → Anthropic API (WORKS)

Users still enter their own API key in Settings — it's passed securely
through your server to Anthropic. Nothing is stored on the server.
