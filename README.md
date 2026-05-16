# CalmPath

CalmPath is a simple, calm job search tracker for Prat and Lubna.

It tracks:

- Daily application goal of 5
- Easy Apply, Tailored, and Cold Apply counts
- Extra wins: Cold Emails, Interview Prep, and Upskill
- Weekly totals, streak, notes, and recent activity

## Run Locally

Open `index.html` in a browser, or run a small static server:

```bash
python3 -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## Deploy On Vercel

This is a static HTML app, so Vercel can deploy it directly from GitHub. No build step is required.

Recommended Vercel settings:

- Framework Preset: `Other`
- Build Command: leave empty
- Output Directory: leave empty
- Install Command: leave empty

