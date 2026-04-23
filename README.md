# Nickolaus Trevino — Performance Marketing Audit Proposal Microsite

## Project Overview

A professional, single-page microsite that serves as Nickolaus Trevino's formal response to a SOW (Scope of Work) from a Bay Area microschool seeking an independent performance marketing audit. The site mirrors the aesthetic of [nickolaustrevino-lgtm.github.io/vp-media/](https://nickolaustrevino-lgtm.github.io/vp-media/).

---

## Features Implemented

- ✅ **Sticky navigation** with smooth scroll links and a CTA button
- ✅ **Hero section** with professional headshot portrait, kicker badge, H1, tagline, meta info row, and CTAs
- ✅ **Stats bar** — $30M+ portfolio, 12+ years, $3,200 fee, 30-day delivery
- ✅ **Opening note** — warm letter card addressed to Muhammad
- ✅ **Prior Audit Example** — detailed case study card with results chips
- ✅ **Background section** — two-column layout with skills/tool tags sidebar
- ✅ **Conflict of Interest** — green banner confirmation
- ✅ **Engagement Terms** — 2×2 card grid with icons
- ✅ **Hours Breakdown** — structured table with work streams and total
- ✅ **Deliverables** — 4-phase numbered list with detailed bullet points
- ✅ **Dark CTA block** — "Confirm Engagement" and "View Full Background" links
- ✅ **Footer** with attribution and link to main portfolio site
- ✅ **Scroll reveal animations** via IntersectionObserver
- ✅ **Responsive design** — mobile-friendly down to 320px
- ✅ **Print styles** for clean PDF output

---

## Design System

Matches the reference portfolio site exactly:

| Token | Value |
|---|---|
| Background | `#fafaf7` (warm off-white) |
| Ink | `#0f1419` |
| Accent | `#1a2a4a` (deep navy) |
| Amber | `#b8860b` |
| Fonts | Fraunces (serif headings) + Inter (body) |
| Border radius | 12px / 20px |

---

## Entry Points

| Path | Description |
|---|---|
| `index.html` | Main proposal page |
| `index.html#audit-example` | Prior audit case study |
| `index.html#background` | Qualifications and background |
| `index.html#engagement` | Engagement terms and hours table |
| `index.html#deliverables` | Deliverable phases |

---

## Data / Content Structure

All content is static HTML — no database or API required. The photo is sourced from The Org's public profile image for Nickolaus Trevino at Moonrock Agency.

---

## Recommended Next Steps

1. **Update email links** — replace `nickolaus@example.com` with real email address
2. **Replace photo URL** — swap in a direct, stable headshot URL if desired
3. **Add a calendar booking link** — replace "Confirm Engagement" mailto with Calendly or Cal.com
4. **PDF download** — add a print-to-PDF button for sharing as an attachment
5. **Analytics** — add GA4 or Plausible for tracking proposal views

---

## Deployment

To publish this site, go to the **Publish tab** and click deploy. The site is fully static — no build step required.
