# Local Development

---

## Prerequisites

- **Node.js** `>= 22` and `npm`
- **Python** `3.12` and [`uv`](https://docs.astral.sh/uv/)
- **Wrangler** (installed via workspace `node_modules`)

---

## 1. First-Time Local Setup

From the repository root:

```bash
npm install
cd apps/api && cp .dev.vars.example .dev.vars && uv sync && cd ../..
npm run db:migrate:local
```

This installs Node workspace dependencies, creates `apps/api/.dev.vars`, syncs Python dependencies, and applies local D1 SQL migrations (`apps/api/migrations_d1/`).

---

## 2. Running Both Workers (`npm run dev`)

```bash
npm run dev
```

`scripts/dev.mjs` spawns both services concurrently with prefixed logs:
- **`[api]`** (`uv run pywrangler dev --port 8787`) -> `http://127.0.0.1:8787`
- **`[web]`** (`npm run dev --workspace=apps/web`) -> `http://localhost:4321`

You can also run them individually:
- `npm run dev:api`
- `npm run dev:web`

---

## 3. Seeding Data & Admin User

With `npm run dev` running in another terminal:

```bash
npm run seed:local
npm run seed:admin:local
```

- `seed:local` runs `apps/api/scripts/seed_posts.py` using `API_ADMIN_TOKEN=dev-secret-token` against `http://127.0.0.1:8787`.
- `seed:admin:local` runs `apps/api/scripts/seed_admin.py` to initialize the default admin user.

---

## 4. Running Tests & Checks

- **Backend (`pytest`)**:
  ```bash
  cd apps/api && uv run pytest -v
  ```
- **Frontend (Astro build + TypeScript check + Wrangler dry-run)**:
  ```bash
  npm run check
  ```
  *(Runs `npm run check --workspace=apps/web`.)*
