# Club Starter (Simple)

Simple starter for a live-stream site (frontend + backend) with Docker.

## What's included
- `backend/` — Node.js + Express API (auth, streams)
- `frontend/` — Next.js simple UI
- `docker-compose.yml` — mongo + backend + frontend
- `.gitignore` and a simple GitHub Actions workflow

## Quick (Docker) setup
1. unzip and `cd club-starter-github-ready`
2. (optional) copy `backend/.env.example` to `backend/.env` and edit secrets
3. `docker-compose build`
4. `docker-compose up`

- Frontend: http://localhost:3000
- Backend: http://localhost:4000

## Run locally without Docker
- Backend:
  ```
  cd backend
  npm install
  cp .env.example .env
  npm run dev
  ```
- Frontend:
  ```
  cd frontend
  npm install
  cp .env.local.example .env.local
  npm run dev
  ```

## Notes
- This is a simple starter — not production-ready.
- For WebRTC in real apps, you'll need a TURN server and better signaling.
- Add proper KYC, moderation, and legal pages before launching.

## License
MIT
