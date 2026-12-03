# Mouksh Foundation — website

A fast, dependency-free static website for **Mouksh Foundation**, a public charitable
trust (est. 2005, Reg. No. 48624) based in Dwarka, Delhi, working on women's
empowerment, food distribution and environmental action.

No build step, no frameworks — just HTML, CSS and a little vanilla JS. It can be
hosted on any static host (Netlify, GitHub Pages, Cloudflare Pages, or plain shared
hosting) by uploading this folder.

## Pages

| File | Purpose |
|------|---------|
| `index.html` | Home — hero, programs, impact, gallery preview, CTAs |
| `about.html` | Story, incorporation, vision/mission, aims, leadership |
| `programs.html` | The three programs in detail with 2024–25 outcomes |
| `impact.html` | Headline numbers, per-programme impact, photo gallery |
| `reports.html` | Annual reports (2019–2025) + audited financials |
| `get-involved.html` | Donate, Volunteer, Partner |
| `contact.html` | Contact details + enquiry form |

## Run locally

```bash
python3 -m http.server 8787 --directory .
# then open http://localhost:8787
```

## Design system

- **Palette:** evergreen `#1e4634` (primary), marigold `#efa417` (accent),
  khadi-sage paper `#f1f3ec`, warm ink `#22281f`. Defined as CSS variables at the
  top of `assets/css/styles.css`.
- **Type:** *Fraunces* (display) + *Mulish* (body), loaded from Google Fonts.
  To work fully offline, download and self-host these into `assets/fonts/` and
  replace the `<link>` tags.
- **Signature:** the seedling/sprig motif (logo + section dividers).

## Swapping in the real assets (content currently uses placeholders)

1. **Logo** — replace `assets/img/logo.svg` with the Foundation's real logo
   (`new logo.png` from the Drive). Keep the filename, or update the `<img src>`
   references in each page's header/footer. For a PNG, use
   `assets/img/logo.png` and update the four references.
2. **Photos** — the gallery and media blocks currently use coloured placeholder
   tiles (`<div class="ph ...">`). Drop real images into `assets/img/gallery/`
   and replace each placeholder, e.g.:
   ```html
   <!-- before -->
   <div class="shot" data-caption="Tree plantation drive"><div class="ph ph--env"></div></div>
   <!-- after -->
   <div class="shot"><img src="assets/img/gallery/plantation-01.jpg" alt="Volunteers planting saplings" loading="lazy"></div>
   ```
   Source photos are in the Drive folder *WEBSITE → Self help group* and
   *WEBSITE → distribution drive*. Convert `.HEIC` files to `.jpg`/`.webp` and
   resize to ~1600px before use.
3. **Reports & financials** — `reports.html` currently links to the PDFs on Google
   Drive. For a public site, download them into `assets/docs/` and point the links
   there instead (so they don't depend on Drive sharing settings).

## Content still needed from the Foundation

- **Donation details** — bank account name/number/IFSC, UPI ID, and whether 80G /
  12A tax exemption applies (placeholders are flagged on `get-involved.html`).
- **Environment photos** — the Drive folder had none, so the Environment program
  card and the contact map use styled placeholders; add plantation/clean-up photos
  when available (drop them in `assets/img/gallery/` and swap the placeholder divs).
- **Confirm the registration details** shown in the footer before publishing.
- The **contact form** is front-end only — wire it to an email service (Formspree,
  Google Forms, Netlify Forms, etc.) or a backend when ready.
