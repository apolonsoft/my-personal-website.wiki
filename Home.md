# Personal Website Monorepo Wiki

Welcome to the developer wiki for **`apolonsoft/my-personal-website`** — a Cloudflare-native personal website and Blog CMS monorepo built with **Astro 5**, **React**, **Tailwind CSS**, and **FastAPI** on **Cloudflare Workers**, backed by **Cloudflare D1** and **Cloudflare R2**.

---

## Quick Navigation

| Page | Description |
| :--- | :--- |
| **[Architecture](Architecture)** | Monorepo layout, Cloudflare Service Bindings (`env.API`), D1, R2, Email Sending, and request flows |
| **[Backend API](Backend-API)** | FastAPI Python Worker, lazy ASGI entrypoint, routers, SQLModel schemas, and Alembic-to-D1 migrations |
| **[Frontend & Admin UI](Frontend-and-Admin-UI)** | Astro 5 SSR pages, BFF `/api/session/*` & `/api/cms/*` routes, cookie auth, and Admin Dashboard |
| **[Local Development](Local-Development)** | First-time setup, `npm run dev`, local D1 migrations, seeding, and test/check commands |
| **[Deployment & CI/CD](Deployment-and-CI-CD)** | GitHub Actions pipeline, Cloudflare production setup, and updating this Wiki via `.wiki/` |

---

## High-Level System Overview

```mermaid
flowchart LR
    Browser["Browser / Visitor / Admin"] --> Web["apps/web (Astro 5 SSR + React Worker)"]
    Web -- "Service Binding (env.API) / Local HTTP" --> API["apps/api (FastAPI Python Worker)"]
    API --> D1["Cloudflare D1 (SQLite)"]
    API --> R2["Cloudflare R2 (Images Bucket)"]
    API --> Email["Cloudflare Email Sending (env.EMAIL)"]
```

---

## Tech Stack Summary

- **Frontend (`apps/web`)**: Astro 5 (`@astrojs/cloudflare`), React, Tailwind CSS v4 (`@tailwindcss/vite`), MDX, Sitemap, RSS.
- **Backend (`apps/api`)**: Python 3.12, FastAPI, SQLModel, Alembic, `uv`, `pywrangler` (Cloudflare Python Workers ASGI).
- **Data & Storage**: Cloudflare D1 (`personal-website-db`), Cloudflare R2 (`personal-website-images`).
- **Auth & Email**: `HS256` JWTs + `API_ADMIN_TOKEN` Bearer auth, HTTP-only session cookie (`apolonsoft_session`), Cloudflare `send_email` for password resets.
- **CI/CD**: GitHub Actions (`.github/workflows/deploy.yml`) running `pytest`, `npm run check --workspace=apps/web`, remote D1 migrations, and Worker deployments on push to `main`.
