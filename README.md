# Module 7 Prototype – Polished v2.6

**What’s included**
- Floating **Ask Trainer** button (always visible)
- **Inline “Ask trainer about this”** beside every exercise
- Side-panel chat with quick prompts
- **Live trainer mode (optional)** via `/api/chat` (uses environment variables)
- **Polished scenic “window view”** hero imagery
- **Export / Import** notes to move progress between devices

## Deploy on Vercel
1. New empty GitHub repo → upload **all files** (root + `/src` + `/public` + `/api`).
2. Vercel → **Add New → Project** → select repo.
   - Framework Preset: **Vite**
   - Package Manager: **npm**
   - Build Command: `npm run build`
   - Output Directory: `dist`

### Enable Live Trainer (optional)
Add these in Vercel → Project → **Settings → Environment Variables**:
- `OPENAI_API_KEY` = your key
- `OPENAI_MODEL` = *(optional)* e.g. `gpt-4o-mini`
- `VITE_USE_LIVE_AI` = `true`

Redeploy. The header shows **Live trainer enabled** when active. Without these, it runs in **Demo** mode with built‑in sample replies.

## Export / Import
- **Export** downloads `module7-notes.json` (your typed notes + chat history).
- **Import** reloads that file to restore progress.

## Run locally
```bash
npm install
npm run dev
```
