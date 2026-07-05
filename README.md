# Curated4You — Phase 1 site

A static site (plain HTML/CSS/JS — no build step, no framework) covering five
launch categories: health & wellbeing, WFH tech, cleaning tech, international
snacks, and pantry staples.

## What's in here

```
curated4you/
├── index.html                 ← homepage, links to all 5 articles
├── about.html
├── disclosure.html            ← required affiliate disclosure (UK ASA/CAP + Amazon/Awin)
├── go.html                    ← the link redirect + click-tracking page (see below)
├── assets/
│   └── styles.css             ← the whole design system, one file
├── data/
│   └── products.json          ← every affiliate link lives here — this is what you edit
└── articles/
    ├── wfh-tech-upgrades.html
    ├── health-recovery-sleep-tools.html
    ├── cleaning-tech-time-savers.html
    ├── international-snacks-worth-trying.html
    └── pantry-staples-upgrade.html
```

## How the link system works

Every "See this pick" button points to `/go.html?p=SLUG` instead of a raw
affiliate URL. `go.html` looks up that slug in `data/products.json`, fires a
Google Analytics click event (once GA is wired up), and redirects.

**This means:** to add a real affiliate link, or swap one that's dead, you
only ever edit `data/products.json` — you never have to touch or re-publish
an article or repost a video because a link changed.

Right now every `targetUrl` in `products.json` is a placeholder
(`REPLACE-WITH-YOUR-AFFILIATE-LINK`). Once your Amazon Associates and Awin
applications are approved, generate your real tracking links and paste them
in — that's the only edit needed to go live.

**One thing to know:** `products.json` is a public file (anyone can view it
at `yoursite.com/data/products.json`). That's fine for phase 1. Later, moving
the lookup into a small server-side function (instead of a public JSON file)
keeps your merchant links private and is a good phase-2 upgrade — worth
doing once you move this into a proper dev setup.

## Deploying it (free, ~10 minutes)

1. **Get a GitHub account** (free) if you don't have one already.
2. **Create a new repository** and upload this whole `curated4you` folder to it
   (drag-and-drop works fine on github.com, or `git push` if you're comfortable
   with git).
3. **Sign up at vercel.com** with your GitHub account.
4. Click **"Add New Project"**, select your `curated4you` repo, and click
   **Deploy** — no configuration needed, Vercel auto-detects a static site.
5. You'll get a live URL like `curated4you.vercel.app` within about a minute.
6. Once you've bought your `.co.uk` or `.com` domain, add it under
   **Project Settings → Domains** in Vercel and follow their DNS instructions
   (usually just adding one or two records at your domain registrar).

## Before submitting to Amazon Associates / Awin

- [ ] Buy and connect your real domain (a `.vercel.app` link works for review
      in a pinch, but a real domain looks more credible)
- [ ] Replace every placeholder image block with a real product photo (use
      your own photos, or images the merchant/brand explicitly permits for
      affiliates — never a random web image, which is a copyright risk)
- [ ] Fill in `products.json` with real tracking links once approved
- [ ] Add Google Analytics (a free account) so `go.html`'s click tracking
      actually reports somewhere — happy to wire this in next

## What's next (when you're ready)

- Wiring up Google Analytics for real click tracking
- A small script to pull Amazon Best Sellers / trending products automatically
- The content-generation step (Claude-drafted scripts/captions per product,
  ready to feed into CapCut for the short-form videos)
