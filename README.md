# EcoVision Conservation

**Website for EcoVision Conservation — [ecovisionconservation.org](https://ecovisionconservation.org)**

> Conservation seen from every angle — EcoVision integrates diverse tools, disciplines, and community perspectives to monitor, protect, and sustain wildlife and the ecosystems we share.

---

## What this site is

A single-page website for EcoVision Conservation, a 501(c)(3) nonprofit based in Phoenix, AZ. Built with vanilla HTML, CSS, and JavaScript — no frameworks, no build tools, no dependencies except Three.js (loaded from CDN).

---

## How to edit

Everything lives in `index.html`. Open it in any text editor or use the GitHub web editor (press `.` on this repo to open VS Code in the browser).

### Common edits — search for these:

| What you want to change | Search for |
|---|---|
| Mission statement | `manifesto-quote` |
| Partner names | `partners-list` |
| Project descriptions | `Project · 01` |
| Contact email | `hello@ecovisionconservation.org` |
| Primary teal color | `#1D9E75` |
| Violet accent | `#7F77DD` |
| Coral accent | `#D4537E` |
| Wave speed | `uTime * 0.62` |
| Wave height | `* 0.30` (in vertex shader) |
| Ripple strength | `uRipple` |
| Rainbow animation speed | `ecoProgress + 0.010` |

### Sections (in order)
1. **Hero** — Three.js spectral mesh + prism interaction (ECO → VISION → CONSERVATION)
2. **Manifesto** — mission quote
3. **About** — three pillars + stats
4. **Projects** — four active projects
5. **Partners** — partner network
6. **Get Involved** — three pathways
7. **Footer**

---

## How to deploy

This site is hosted on **GitHub Pages** — it deploys automatically when you push to `main`.

Live URL: `https://[your-username].github.io/ecovision-site`
Custom domain: set in `Settings → Pages → Custom domain`

To connect `ecovisionconservation.org`:
1. Buy the domain (Namecheap, Google Domains, etc.)
2. Go to repo `Settings → Pages → Custom domain` → enter your domain
3. In your domain registrar, add these DNS records:
   ```
   A     @     185.199.108.153
   A     @     185.199.109.153
   A     @     185.199.110.153
   A     @     185.199.111.153
   CNAME www   [your-username].github.io
   ```
4. Check "Enforce HTTPS" in GitHub Pages settings

---

## Tech stack

- **Three.js r128** — 3D spectral mesh (WebGL, custom GLSL shaders)
- **Canvas 2D API** — prism, beam, rainbow cascade overlay
- **Google Fonts** — Nunito 900 (wordmark), IBM Plex Mono 200 (labels)
- **Vanilla JS** — scroll reveal, nav, cursor, animation loops
- **GitHub Pages** — free hosting, auto-deploys on push

---

## File structure

```
ecovision-site/
├── index.html          ← entire site (HTML + CSS + JS)
├── CNAME               ← custom domain (add when ready)
├── _config.yml         ← GitHub Pages config
└── README.md           ← this file
```

---

## Team

- **Reilly Hammond** — Co-Founder · M.S. Biology, Arizona State University
- EcoVision Conservation Inc. · Phoenix, Arizona · 2026

---

*Built with care for the animals no one's tracking.*
