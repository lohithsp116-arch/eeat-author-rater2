# EEAT Author Rater

A tool for SEO & HR teams to score and track content author candidates using Google's EEAT framework.

## What's included

- `index.html` — the entire app (one file, no install needed)
- `vercel.json` — tells Vercel how to serve the app
- `README.md` — this file

## How to deploy (no coding needed)

### Step 1 — Upload to GitHub
1. Go to github.com and sign in
2. Click **+** → **New repository** → name it `eeat-author-rater` → click **Create**
3. Click **"uploading an existing file"**
4. Drag and drop `index.html` and `vercel.json` into the upload area
5. Click **Commit changes**

### Step 2 — Deploy on Vercel
1. Go to vercel.com → sign in with GitHub
2. Click **Add New Project** → select `eeat-author-rater`
3. Click **Deploy** — done in ~60 seconds
4. Share the live URL with your HR team

## How to use

- **Dashboard** — see all rated authors, scores, and tiers at a glance
- **Rate an Author** — click the button, fill in the author name, score all 6 pillars, save
- **Author Profile** — view the full breakdown, print as PDF, or re-rate
- Data is saved in the browser (localStorage) — each team member's ratings are stored locally

## Scoring pillars

| Pillar | Max Points |
|--------|-----------|
| First-hand experience | 20 |
| Subject matter expertise | 10 |
| Reputation & search traction | 30 |
| Social signals | 10 |
| Reputable brand bylines | 20 |
| Knowledge graph presence | 10 |
| **Total** | **100** |

## Tier thresholds

| Score | Tier |
|-------|------|
| 80–100 | Senior / YMYL-ready |
| 60–79 | Mid-level hire |
| 40–59 | Junior / trainable |
| 0–39 | No hire |
