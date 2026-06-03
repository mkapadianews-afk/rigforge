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
- **AI assistant ("Ask AI"):** to make it work on your live site, get an API key at
  console.anthropic.com, then in Vercel add an environment variable
  `ANTHROPIC_API_KEY` = your key and redeploy. The key stays server-side in
  `api/chat.js` (never in the browser). It's pay-per-use and very cheap (the app
  asks for short answers). Optional: set `ANTHROPIC_MODEL` to a specific model id.
- Saved builds currently live in the browser session. To persist them across devices,
  wire the save/load to localStorage or a database like Supabase.
