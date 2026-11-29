# Frontend & Admin UI (`apps/web`)

`apps/web` is an **Astro 5** SSR application (`@astrojs/cloudflare`) with **React** interactive islands and **Tailwind CSS v4** (`@tailwindcss/vite`).

---

## Public Pages

| Route | File | Purpose |
| :--- | :--- | :--- |
| `/` | `apps/web/src/pages/index.astro` | Landing page |
| `/about` | `apps/web/src/pages/about.astro` | Author / profile page |
| `/blog` | `apps/web/src/pages/blog/index.astro` | Blog post index |
| `/blog/[...slug]` | `apps/web/src/pages/blog/[...slug].astro` | Individual blog post view |
| `/rss.xml` | `apps/web/src/pages/rss.xml.js` | RSS feed |

---

## Auth, Onboarding & Admin Pages

| Route | File | Purpose |
| :--- | :--- | :--- |
| `/onboarding` | `apps/web/src/pages/onboarding.astro` | First-time admin account setup |
| `/login` | `apps/web/src/pages/login.astro` | Admin login |
| `/forgot-password` | `apps/web/src/pages/forgot-password.astro` | Request password reset email |
| `/reset-password` | `apps/web/src/pages/reset-password.astro` | Complete password reset with token |
| `/admin` | `apps/web/src/pages/admin/index.astro` | Authenticated Admin Dashboard (posts, images, profile) |

Interactive React components live in:
- `apps/web/src/components/auth/AuthForm.tsx`
- `apps/web/src/components/admin/AdminDashboard.tsx`
- `apps/web/src/components/admin/PostEditorModal.tsx`
- `apps/web/src/components/admin/ProfileEditor.tsx`

---

## Astro BFF (Backend-for-Frontend) & Session Layer

To keep JWTs out of client-side JavaScript (`localStorage`), `apps/web/src/lib/session.ts` stores the token in an HTTP-only cookie named `apolonsoft_session` (`sameSite: "lax"`, `httpOnly: true`, `secure: !import.meta.env.DEV`).

### Session BFF Routes (`apps/web/src/pages/api/session/`)
- `POST /api/session/onboarding` — Calls backend `/api/auth/onboarding` and sets `apolonsoft_session`.
- `POST /api/session/login` — Calls backend `/api/auth/login` and sets `apolonsoft_session`.
- `POST /api/session/logout` — Clears `apolonsoft_session`.
- `POST /api/session/forgot-password` — Proxies to `/api/auth/forgot-password`.
- `POST /api/session/reset-password` — Proxies to `/api/auth/reset-password`.

### CMS & Image Proxy Routes (`apps/web/src/pages/api/`)
- `/api/cms/posts` & `/api/cms/posts/[slug]` — Authenticated proxy (`proxyAuthenticatedRequest`) to `/api/posts`.
- `/api/cms/images` — Authenticated image upload proxy to `/api/images`.
- `/api/cms/profile` — Authenticated profile proxy to `/api/profile/me`.
- `/api/images/[...key]` — Public image proxy streaming R2 images from the backend `/api/images/{key}`.

---

## Design System

Visual design tokens, typography scale, spacing, and layout principles are documented in `DESIGN.md` at the repository root and implemented in `apps/web/src/styles/global.css`.
