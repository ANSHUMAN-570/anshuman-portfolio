# Anshuman Pandey — Portfolio

A clone of the portfolio template (originally from `personal-portfolio-w-r05m.bolt.host`), fully personalized with **Anshuman Pandey**'s information.

**Domain:** `anshumanpandey.co.in`

## Content already in place

- **Name:** Anshuman Pandey
- **Role:** Developer, AI Enthusiast & Community Builder
- **Tagline:** I build technology, explore AI, and bring people together through communities and hackathons.
- **Location:** Bhopal, India
- **Email:** hello@anshumanpandey.co.in (change if you use a different one)
- **Socials:** GitHub / LinkedIn / X (@anshumanpandey placeholders — update with real links)
- **About:** bio paragraphs + stats including the SIRT College 6-hour hackathon
- **Skills:** Technical Skills, Community Skills, Soft Skills
- **Projects:** Core Collegium, SIRT College Hackathon, Technical Meetups & Workshops
- **Experience:** Event Organizer & Community Lead (SIRT College, Bhopal), Technical Meetups & Workshops Organizer

## Files

```
portfolio-clone/
├── index.html                 # entry page (title updated)
├── assets/
│   ├── index-pqJ8UJpD.js      # site code + Anshuman's content
│   └── index-C-S75dbN.css     # styles
├── vite.svg                   # favicon
├── portrait.svg               # avatar placeholder (gradient + "AP")
├── project-dashboard.svg      # Core Collegium placeholder image
├── project-mobile.svg         # SIRT Hackathon placeholder image
├── project-web.svg            # Technical Meetups placeholder image
└── README.md
```

## Quick edits (before deploying)

1. **Email** — in `assets/index-pqJ8UJpD.js`, search for `hello@anshumanpandey.co.in` and replace with your real email.
2. **Social links** — search for `@anshumanpandey` and replace the URLs with your real GitHub / LinkedIn / X profiles.
3. **Photos** — replace `portrait.svg`, `project-dashboard.svg`, `project-mobile.svg`, `project-web.svg` with your real images (keep the same filenames, or update the paths in the JS).
4. **Header logo** — currently `anshuman.dev` (in the JS: `children:["anshuman", ... ".dev"]`). Change it if you prefer something else.

## Run locally

```powershell
cd portfolio-clone
python -m http.server 8000
# open http://localhost:8000
```

Or just double-click `index.html` (some browsers block module scripts from file://, so a local server is safer).

## Deploy to your domain `anshumanpandey.co.in`

This is a 100% static site — no build step.

**Option A — Netlify (easiest)**
1. Go to https://app.netlify.com/drop and drag the `portfolio-clone` folder in.
2. Site settings → Domain management → Add custom domain → `anshumanpandey.co.in`.
3. At your domain registrar, point DNS as Netlify shows (either nameservers, or an `A` record to Netlify's load balancer for the root + `CNAME www` to your site).
4. HTTPS is issued automatically.

**Option B — Vercel**
1. Push the folder to a GitHub repo, import it at vercel.com (framework: "Other", no build command, output dir: `.`).
2. Add `anshumanpandey.co.in` under Project → Domains and follow the DNS instructions.

**Option C — Cloudflare Pages**
1. Push to GitHub, connect repo in Cloudflare Pages (no build command, output dir `.`).
2. Add custom domain `anshumanpandey.co.in`, Cloudflare handles DNS + HTTPS.

> Note: I can't access your registrar/email, so DNS and domain linking need to be done by you in your registrar dashboard.
