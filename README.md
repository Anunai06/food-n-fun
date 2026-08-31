# Food 'n' Fun — Website

Static one-page site (single `index.html`, no build step needed).

## Deploy to Vercel

**Option A — Vercel dashboard (no CLI needed)**
1. Unzip this folder.
2. Go to https://vercel.com/new
3. Choose "Deploy" and drag-and-drop this folder onto the upload area (or "Import" it if you push it to a GitHub repo first).
4. Leave Framework Preset as "Other" — Vercel will detect the static `index.html` automatically.
5. Click Deploy. You'll get a live `*.vercel.app` URL in under a minute.

**Option B — Vercel CLI**
```bash
npm install -g vercel
cd food-n-fun-site
vercel        # first deploy, follow the prompts
vercel --prod # promote to production URL
```

## Custom domain
After deploying, go to your project on vercel.com → Settings → Domains → add your domain (e.g. foodnfuntanuku.com) and follow the DNS instructions shown there.

## Editing content
Everything — menu items, prices, phone number, address, hours — lives in plain HTML/CSS inside `index.html`. Open it in any text editor, edit the text between the tags, save, and redeploy (`vercel --prod` or push again if using Git).
