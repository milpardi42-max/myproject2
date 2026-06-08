# Capital Network — Vite + React + Express

## Development

```bash
npm install
npm run dev
```

- Frontend: http://localhost:5173
- API: http://localhost:4001

Run API only:

```bash
npm run dev:api
```

## Production (Node.js)

```bash
npm run build
npm run start:prod
```

Serves the Vite build and API from the same Express server when `NODE_ENV=production`.

## Environment

Copy `.env.example` to `.env.local` and set JWT secrets and admin credentials.
