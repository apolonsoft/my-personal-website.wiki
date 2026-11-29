# Deployment & CI/CD

---

## Automated Pipeline (`.github/workflows/deploy.yml`)

Every push or pull request targeting `main` runs CI checks, and pushes to `main` deploy both Workers to Cloudflare:

1. **`test-api`**: Sets up `uv` + Python 3.12, runs `uv sync --frozen` and `uv run pytest -v` in `apps/api`.
2. **`test-web`**: Sets up Node 22, runs `npm ci` and `npm run check --workspace=apps/web`.
3. **`deploy`** *(only on `push` to `main`, after both test jobs pass)*:
   - Applies remote D1 migrations: `npx wrangler d1 migrations apply personal-website-db --remote`
   - Deploys FastAPI Python Worker: `uv run pywrangler deploy`
   - Deploys Astro frontend Worker (`apps/web`)

---

## Required Secrets & Cloudflare Resources

### GitHub Repository Secrets
Add under **Settings -> Secrets and variables -> Actions**:
- `CLOUDFLARE_API_TOKEN` (Workers Scripts Edit, D1 Edit, Workers R2 Storage Edit)
- `CLOUDFLARE_ACCOUNT_ID`

### Production Worker Secrets (`apps/api`)
```bash
cd apps/api
npx wrangler secret put API_ADMIN_TOKEN
npx wrangler secret put JWT_SECRET
```

### Cloudflare Resources
- **D1 Database**: `personal-website-db` (`database_id` configured in `apps/api/wrangler.jsonc`)
- **R2 Bucket**: `personal-website-images`
- **Email Sending**: `npx wrangler email sending enable apolonsoft.dev`

---

## Updating & Pushing This GitHub Wiki (`.wiki/` Worktree)

This Wiki lives in a `git worktree` at `.wiki/` (ignored by `main` via `/.wiki/` in `.gitignore`) and targets the `wiki` remote (`https://github.com/apolonsoft/my-personal-website.wiki.git`).

### First-Time GitHub Wiki Push
1. Ensure the Wiki is initialized on GitHub by creating at least one page at `https://github.com/apolonsoft/my-personal-website/wiki` (if not already done).
2. If you created a placeholder page on GitHub first, pull with unrelated histories or force-push from `.wiki/`:
   ```bash
   git -C .wiki pull wiki master --allow-unrelated-histories
   git -C .wiki push -u wiki wiki:master
   ```
   *(Or if `.wiki/` should replace the placeholder page directly: `git -C .wiki push -u --force wiki wiki:master`.)*

### Subsequent Wiki Updates
```bash
# Edit files in .wiki/
git -C .wiki add -A
git -C .wiki commit -m "docs(wiki): update documentation"
git -C .wiki push wiki wiki:master
```
