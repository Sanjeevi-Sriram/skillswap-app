# SkillSwap App ⇄ — deployable version

This repository holds the **SkillSwap app** running online on Render.

- 🚀 **Live app: https://skillswap-app-yhco.onrender.com** (free plan: first visit after idling takes ~1 minute)

- 🌐 Project website: https://sanjeevi-sriram.github.io/skillswap/
- 📘 Project code, guide PDF & website: https://github.com/Sanjeevi-Sriram/skillswap

SkillSwap is a MERN app (MongoDB, Express, React, Node.js) where people trade skills instead of money:
list what you can teach and what you want to learn, get two-way matches, send swap requests and rate each other.

## Demo mode (used online)
With `USE_MEMORY_DB=true` (or no `MONGO_URI`), the server starts a temporary in-memory MongoDB
and fills it with 6 demo users on every start. Data resets when the server restarts.
Log in with `arjun@demo.com` / `password123` (also kavya, rahul, sneha, imran, divya @demo.com).

## Deploy on Render
`render.yaml` describes the service. Build: `npm run install-all && npm run build && npm run download-db --prefix server`, start: `npm start`.

## Run locally
```bash
npm run install-all
npm run build
npm start          # http://localhost:5000
```
Set `MONGO_URI` in `server/.env` to use a real MongoDB instead of demo mode.
