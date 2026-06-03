# RigForge

A PC part-picker web app: pick a use case and budget, get a scored, compatibility-checked,
auto-assembled build. Includes a built-in catalog with real GPU board-partner variants and
optional live Best Buy pricing.

## Deploy from your browser (no terminal needed)

1. **Upload to GitHub**
   - On github.com click **New** to create a repository (name it `rigforge`, keep it Public or Private).
   - On the new repo page, click **uploading an existing file**.
   - Drag in *all* the files and folders from this project (`src/`, `api/`, `data/`,
     `package.json`, `index.html`, `vite.config.js`, `vercel.json`, `.gitignore`).
   - Click **Commit changes**.

2. **Deploy on Vercel**
   - Go to vercel.com and sign up **with GitHub**.
   - Click **Add New → Project**, find your `rigforge` repo, click **Import**.
   - Vercel auto-detects Vite. Leave everything default and click **Deploy**.
   - ~30 seconds later you get a live URL like `rigforge.vercel.app`.

3. **(Optional) Turn on live Best Buy prices**
   - Get a free key at developer.bestbuy.com (use a domain email, not Gmail).
   - In Vercel: **Project → Settings → Environment Variables** → add
     `BESTBUY_API_KEY` = your key.
   - Redeploy (Deployments tab → ⋯ → Redeploy). The home screen will show
     "Live Best Buy prices" when it works. Until then it shows accurate sample prices.

## Run locally (optional)
```
npm install
npm run dev
```

## Notes
- The AI assistant needs your own Anthropic API key and a small backend to work once
  deployed; the rest of the app (picker, scoring, compatibility, pricing) works without it.
- Saved builds currently live in the browser session. To persist them across devices,
  wire the save/load to localStorage or a database like Supabase.
- See `PRICING_SETUP.md` notes inside this README's pricing section for more.
