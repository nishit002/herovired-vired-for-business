# Vired for Business — Landing Page (Takeover / Handoff)

A single-file, self-contained landing page for **Hero Vired for Business — Global Immersion**
(corporate leadership development, global campus immersion). Built to onboard companies
(CHROs / CXOs / L&D) for global immersion + leadership programs.

## What this is
- **One file:** `index.html` — all HTML/CSS/JS inline. No build step, no dependencies.
- **One asset:** `hv-logo.svg` — official Hero Vired logo (white, for dark header).
- Fonts load from Google Fonts; section/city/campus photos hotlink from Unsplash CDN
  (verified URLs). Needs internet to render fonts + images.

## Repo & live URL
- **GitHub:** https://github.com/nishit002/herovired-vired-for-business
- **Live (GitHub Pages):** https://nishit002.github.io/herovired-vired-for-business/
  (Pages serves the `main` branch root. Allow ~1 min after a push to go live.)

## Run / edit locally (any device)
```bash
git clone https://github.com/nishit002/herovired-vired-for-business.git
cd herovired-vired-for-business
open index.html          # macOS — or just double-click the file
# edit index.html, then:
git add . && git commit -m "edit: ..." && git push
# GitHub Pages auto-redeploys on push to main (~1 min)
```
No npm/bun/build — it's a static file.

## Page structure (top → bottom, all in index.html)
1. **Nav** — logo + links + "Book a consultation" CTA
2. **Hero** — headline + subhead + **open lead form** (right side)
3. **Client strip** — animated marquee of client names
4. **Programs** — 6 offering cards (durations included)
5. **Leadership pyramid** — level → program mapping
6. **What it delivers** — 3 stat cards (retention / bench / global)
7. **CTA bar #1**
8. **How it helps** — 3-panel infographic (challenge → immersion → advantage)
9. **Campus partnerships** — 5 destination cards (real city photos + flags + flight-arc)
10. **Inside the immersion** — campus/executive photo gallery
11. **Immersions by industry** — table (8 sectors)
12. **Built for your role** — persona tabs (CHRO / CEO&CXO / Head of L&D / Head of Talent)
13. **CTA bar #2**
14. **Stats band** · **Clients wall** · **Testimonials**
15. **Case studies & resources** — 4 cards
16. **FAQ** · **Final CTA** · **Footer**

## ⚠️ Replace before treating as final (placeholders, flagged with `<!-- NOTE -->` in file)
- **Lead form is inert** — `handleSubmit()` just shows a thank-you. Wire `<form>` to your
  CRM / endpoint (search `onsubmit="return handleSubmit"`).
- **Testimonials** — quotes + metric pills are illustrative. Replace with real, attributable
  quotes + consent (search `[replace]`).
- **Case-study metrics** — illustrative templates. Replace with verified numbers + real links.
- **Client wall / marquee** — trim to names approved for **public** display. NOTE: this repo is
  **public**, so every client name here is publicly visible. Remove any not cleared.
- **Program durations** — sensible defaults (e.g. "~9 months", "5–10 days on campus"). Vet vs.
  real Hero Vired program specs.
- **UC Berkeley** — included as a campus/partner; confirm it's a live partnership or remove.
- **Photos** — Unsplash placeholders (representative). Swap for official campus/cohort photography.
- **Email** — footer uses `business@herovired.com`; confirm the real inbox.

## Positioning (so edits stay on-message)
- **Primary problem = the worldview/exposure gap** — but framed as *multiplying already-proven
  leaders*, never fixing a deficiency ("Your leaders have mastered your market. Now give them the world.").
- Two business pillars underneath: **retention of top talent** + **thin succession bench**.
- Leadership-development menu = secondary to global immersion.
- Tone: senior, restrained, not dramatic/promotional. Audience = CHRO / CXO / Head of L&D.

## SEO keywords targeted (in `<meta>` + copy)
`global immersion program`, `corporate leadership development program`, `corporate leadership
program`, `leadership development programs for companies`, `executive education india`.
(India search data pulled via DataForSEO: "global immersion program" ~320/mo, "corporate
leadership development program" ~170/mo — both low competition.)

## Still to do (next session)
- Internal **GTM PPT** (Landing Page · Search Ad · LinkedIn Ad · Case Studies · Clientele ·
  Target Group · Industry · Cost Estimate) — data-centric, using DataForSEO + SEMrush.
- Wire lead form to CRM.
- Swap placeholders (above).

_Last updated: 2026-07-23._
