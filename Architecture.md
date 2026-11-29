# Architecture

The repository is structured as a monorepo with two Cloudflare Workers (`apps/web` and `apps/api`), Spec-Kit feature documentation (`specs/`), and local orchestration scripts (`scripts/`).

---

## Repository Structure

```text
my-personal-website/
├── .github/workflows/deploy.yml   # CI/CD: test, D1 migrate, deploy api + web on push to main
├── apps/
│   ├── api/                       # FastAPI Python Worker (D1, R2, Email Sending)
│   │   ├── alembic/               # Alembic migration scripts
│   │   ├── migrations_d1/         # Exported SQL migrations applied by Wrangler D1
│   │   ├── scripts/               # export_d1_migration.py, seed_posts.py, seed_admin.py
│   │   ├── src/                   # FastAPI app, routers, models, auth, storage, email
│   │   └── tests/                 # pytest test suite
│   └── web/                       # Astro 5 SSR + React + Tailwind Worker
│       ├── public/                # Static assets & fonts
│       └── src/                   # Pages, layouts, components, BFF API routes, lib
├── scripts/
│   └── dev.mjs                    # Runs [api] and [web] dev servers concurrently
├── specs/                         # Spec-Kit specs, plans, and task checklists
├── DESIGN.md                      # Visual design system & typography tokens
└── package.json                   # Root npm workspace & task scripts
```

---

## Worker-to-Worker Communication

In production, `apps/web` communicates with `apps/api` over a **Cloudflare Service Binding** (`env.API` -> `my-personal-website-api`, configured in `apps/web/wrangler.json`). In local development, `apps/web/src/lib/api.ts` falls back to `API_URL` (defaulting to `http://127.0.0.1:8787`).

```mermaid
sequenceDiagram
    participant U as Browser
    participant W as apps/web (Astro SSR + BFF)
    participant A as apps/api (FastAPI Worker)
    participant D as D1 / R2

    U->>W: Request /admin or /api/cms/posts
    W->>W: Read HTTP-only cookie "apolonsoft_session"
    W->>A: apiFetch(locals, path, Authorization: Bearer <jwt>)
    A->>A: Verify HS256 JWT / API_ADMIN_TOKEN
    A->>D: Query D1 (SQLModel) or R2 (IMAGES_BUCKET)
    D-->>A: Result
    A-->>W: JSON / Image stream
    W-->>U: Rendered HTML or JSON response
```

---

## Cloudflare Bindings

| Worker | Binding | Type | Resource / Target |
| :--- | :--- | :--- | :--- |
| `my-personal-website` (`apps/web`) | `ASSETS` | Static Assets | `./dist` |
| `my-personal-website` (`apps/web`) | `API` | Service Binding | `my-personal-website-api` |
| `my-personal-website-api` (`apps/api`) | `DB` | D1 Database | `personal-website-db` |
| `my-personal-website-api` (`apps/api`) | `IMAGES_BUCKET` | R2 Bucket | `personal-website-images` |
| `my-personal-website-api` (`apps/api`) | `EMAIL` | Email Sending | `noreply@apolonsoft.dev` |
