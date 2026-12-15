# Deployment

TrackSpec Studio uses a React/Vite frontend and an Express backend. The backend requires `GEMINI_API_KEY` as a server-side secret. Do not expose it in frontend environment variables.

## Build

```bash
npm ci
npm run build
```

## Start

```bash
npm start
```

Configure the host to use Node.js 20 or newer and set `GEMINI_API_KEY` in its secret manager. Health check: `/api/health`.
