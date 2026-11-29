# Backend API (`apps/api`)

`apps/api` is a Python 3.12 **FastAPI** application running on **Cloudflare Python Workers** via `workers.asgi`.

---

## ASGI Entrypoint & Lazy Initialization

In `apps/api/src/main.py`:
- `create_app()` constructs the FastAPI instance, configures CORS (`allow_origins=["*"]`), and registers routers: `health`, `auth`, `profile`, `posts`, and `images`.
- `Default(WorkerEntrypoint)` defers heavy imports and app creation until the first incoming `fetch` via `_get_app()`.
- When imported outside the Workers runtime (e.g., `pytest` or `uvicorn`), `Default` is `None` and `app = create_app()` is exposed directly.

---

## Authentication Model (`apps/api/src/auth.py`)

Admin endpoints support dual Bearer authentication via `is_admin_authenticated`:
1. **`API_ADMIN_TOKEN`**: Constant-time comparison (`hmac.compare_digest`) for CLI scripts and seeding.
2. **Admin `HS256` JWT**: Signed with `JWT_SECRET` and carrying `role == "admin"`, issued by `/api/auth/login` or `/api/auth/onboarding`.

User-scoped profile endpoints (`GET /api/profile/me`, `PATCH /api/profile/me`) require an active `User` record resolved by `get_current_user`.

---

## API Endpoints

### Health (`apps/api/src/routers/health.py`)
- `GET /api/health` — Service health check.

### Auth & Onboarding (`apps/api/src/routers/auth.py`)
- `GET /api/auth/onboarding/status` — Returns `{ initialized: bool }` indicating whether an admin user exists.
- `POST /api/auth/onboarding` — One-time creation of the default admin user; returns `AuthTokenResponse`.
- `POST /api/auth/login` — Authenticates email + password; returns `AuthTokenResponse` (`access_token`, `expires_in`, `user`).
- `POST /api/auth/forgot-password` — Generates a single-use expiring `PasswordResetToken` (stored as SHA-256 hex digest) and sends a reset email via Cloudflare `send_email` (or logs in local dev).
- `POST /api/auth/reset-password` — Validates token and updates the user's password hash.

### Profile (`apps/api/src/routers/profile.py`)
- `GET /api/profile` — Public profile (`full_name`, `headline`, `bio`, `avatar_url`, `social_links`).
- `GET /api/profile/me` — Full authenticated admin profile (`ProfileRead`).
- `PATCH /api/profile/me` — Partial update of profile fields (`ProfileUpdate`).

### Posts (`apps/api/src/routers/posts.py`)
- `GET /api/posts` — List blog posts.
- `GET /api/posts/{slug}` — Fetch a single post by URL-safe slug (`^[a-z0-9]+(?:-[a-z0-9]+)*$`).
- `POST /api/posts` — Create a post (admin auth required).
- `PATCH /api/posts/{slug}` — Partially update a post (admin auth required).
- `DELETE /api/posts/{slug}` — Delete a post (admin auth required).

### Images (`apps/api/src/routers/images.py`)
- `POST /api/images` — Upload image binary to Cloudflare R2 (`IMAGES_BUCKET`) and record metadata in `image_assets` (admin auth required).
- `GET /api/images/{key:path}` — Stream image object from R2.
- `DELETE /api/images/{key:path}` — Delete image from R2 and `image_assets` (admin auth required).

---

## Database Schema & Migrations

SQLModel tables in `apps/api/src/models.py`:
- `image_assets` (`ImageAsset`) — R2 `object_key`, `filename`, `content_type`, `size_bytes`, `alt_text`.
- `posts` (`Post`) — `slug`, `title`, `description`, `content`, `category`, `hero_image_key` (FK -> `image_assets.object_key`), `hero_image_url`, `published`, `pub_date`, `updated_date`.
- `users` (`User`) — `email`, `password_hash`, `role`, `is_active`, `full_name`, `headline`, `bio`, `avatar_key`, `avatar_url`, `social_links_json`.
- `password_reset_tokens` (`PasswordResetToken`) — `user_id` (FK -> `users.id`), `token_hash`, `expires_at`, `used_at`.

### Alembic -> Cloudflare D1 Workflow
1. Edit `apps/api/src/models.py`.
2. Generate an Alembic revision:
   ```bash
   cd apps/api
   uv run alembic revision --autogenerate -m "describe change"
   ```
3. Export SQL for Wrangler D1:
   ```bash
   uv run python scripts/export_d1_migration.py --revision head --output migrations_d1/0003_change.sql
   ```
4. Apply locally or remotely:
   ```bash
   npx wrangler d1 migrations apply personal-website-db --local
   npx wrangler d1 migrations apply personal-website-db --remote
   ```
