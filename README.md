# Rachad's Vault

Personal media tracker (movies, anime/TV, manga, music, games) — a curated digital vault built with React, Vite, Tailwind, and React Router. All data is stored in your browser's localStorage (no backend, no account).

## Run locally

```bash
pnpm install
pnpm --filter @workspace/media-tracker run dev
```

Then open the printed URL.

## Deploy to GitHub Pages (automatic)

This repo includes a GitHub Actions workflow at `.github/workflows/deploy.yml` that builds the app and publishes it to GitHub Pages on every push to `main`.

### One-time setup

1. Push this repo to GitHub.
2. In your repo, open **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **GitHub Actions**.
4. Push to `main` (or run the workflow manually from the Actions tab).

Your site will be live at:

```
https://<your-username>.github.io/<your-repo-name>/
```

The workflow automatically uses your repo name as the base path, copies `index.html` to `404.html` so SPA routes work on refresh, and adds `.nojekyll` so Vite's hashed asset filenames are served correctly.

## Deploy elsewhere

- **Netlify**: drag-and-drop the `artifacts/media-tracker/dist` folder onto [app.netlify.com/drop](https://app.netlify.com/drop), or connect the repo (config is in `artifacts/media-tracker/netlify.toml`).
- **Vercel / Cloudflare Pages**: build command `pnpm --filter @workspace/media-tracker run build`, output directory `artifacts/media-tracker/dist`.

## Tech

- React 19 + Vite 7
- React Router v7
- Tailwind CSS v4
- Framer Motion
- localStorage with Zod validation
