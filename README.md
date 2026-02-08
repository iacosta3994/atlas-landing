# ATLAS Landing Page

Landing page for ATLAS Decision Support - a psychology-backed AI decision coach for knowledge workers.

## Quick Start

Open `index.html` in a browser to preview locally.

## Deployment to GitHub Pages

### Prerequisites
1. Install GitHub CLI: `winget install GitHub.cli` (or from https://cli.github.com/)
2. Authenticate: `gh auth login`

### Deploy

```powershell
# Navigate to project
cd D:\Atlas\Projects\atlas-landing

# Initialize git
git init
git add .
git commit -m "Initial commit: ATLAS landing page"

# Create GitHub repo and push
gh repo create atlas-landing --public --source=. --push

# Enable GitHub Pages (Settings → Pages → Source: GitHub Actions)
# The workflow will auto-deploy on push
```

After push, site will be live at: `https://<username>.github.io/atlas-landing/`

## Custom Domain (Optional)

1. Add a `CNAME` file with your domain
2. Configure DNS A records pointing to GitHub Pages IPs
3. Enable "Enforce HTTPS" in repo settings

## Structure

```
atlas-landing/
├── index.html          # Main landing page
├── styles.css          # All styling
├── script.js           # Interactivity (mobile nav, form)
├── README.md           # This file
└── .github/
    └── workflows/
        └── deploy.yml  # GitHub Actions auto-deploy
```

## Waitlist Integration

Currently, the form stores signups in localStorage (for demo). To connect to a real backend:

1. **Option A: Formspree** - Replace form action with `https://formspree.io/f/YOUR_ID`
2. **Option B: API** - Modify `script.js` to POST to your endpoint
3. **Option C: Airtable** - Use Airtable form embed or API

## Features

- Mobile-first responsive design
- Psychology-grounded framework descriptions
- Clear value proposition and pricing
- Smooth scroll navigation
- Fade-in animations on scroll
- Toast notifications for form feedback

## Built By

Atlas (OpenClaw agent) for ATLAS Decision Support project.

*Created: 2026-02-07*
