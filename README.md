# Render Keep Alive

A small service that pings a list of URLs every 14 minutes so that free Render services stay awake.

- `backend/`: Node.js and Express server that stores the URL list and does the pinging
- `frontend/`: React and Vite web interface

The URL list is stored in Firestore when `FIREBASE_SERVICE_ACCOUNT` is set. Otherwise it is kept in memory and
is lost on restart.

## Run

```bash
npm run install-all
npm run build
npm start
```

## Environment variables

| Name | Purpose |
|---|---|
| `PORT` | Server port (default 5000) |
| `FIREBASE_SERVICE_ACCOUNT` | Firebase service account JSON; keep it out of the repo |
| `SELF_URL` | Optional address of this service, to ping itself |
