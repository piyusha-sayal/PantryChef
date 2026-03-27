# PantryChef

PantryChef is a React + Vite frontend with a Cloudflare Worker + D1 backend.

## Frontend

```bash
npm install
npm run dev
```

The frontend runs on `http://localhost:8080`.

## Cloudflare Worker API

```bash
cd worker
npm install
cp .dev.vars.example .dev.vars
```

Create a D1 database, copy the returned `database_id` into `worker/wrangler.jsonc`, then apply migrations:

```bash
npx wrangler d1 create pantrychef-db
npx wrangler d1 migrations apply DB --local
npm run dev
```

The worker runs on `http://127.0.0.1:8787`.

## Local flow

1. Run the worker in `worker/`
2. Run the frontend in the project root
3. The Vite dev server proxies `/api` to the worker

If `SPOONACULAR_API_KEY=xyz`, the backend falls back to a local seed catalog so the UI still works.
