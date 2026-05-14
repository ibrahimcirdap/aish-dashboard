# AISH Caseload Dashboard

Interactive dashboard for Alberta AISH caseload data (Apr 2008 – Dec 2025).

## Deploy to Vercel

### Option A — Drag & drop (easiest, ~30 seconds)

1. Go to https://vercel.com/new
2. Log in (free account works)
3. Click **"Browse all templates"** is not needed — instead, look for the **"Import Project"** flow, or simply:
4. Drag the entire `aish-dashboard-vercel` folder onto the Vercel dashboard page (or use the upload area)
5. Click **Deploy** — you'll get a live URL like `https://aish-dashboard-xxxx.vercel.app`

### Option B — Vercel CLI

```bash
npm install -g vercel
cd aish-dashboard-vercel
vercel
```

Follow the prompts (log in, confirm project name, deploy). Done.

### Option C — Via GitHub

1. Create a new GitHub repo and push the contents of this folder
2. Go to https://vercel.com/new
3. Import the GitHub repo → Deploy

## What's in this folder

- `index.html` — the dashboard (data inlined, no external dependencies except Chart.js CDN)
- `vercel.json` — Vercel configuration
- `package.json` — project metadata

No build step required — it's a static site.
