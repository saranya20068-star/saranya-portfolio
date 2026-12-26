# Saranya N. — Multi-Page Portfolio Website

A responsive, accessible, multi-page portfolio website built for **Workora Web Development Internship — Task 6 (Multi-Page Portfolio Website)** with zero frameworks or runtime dependencies.

**Built by:** Saranya N. (BTech Information Technology Student, Alliance University)  
**Email:** [saranya20068@gmail.com](mailto:saranya20068@gmail.com)  
**GitHub:** https://github.com/saranya20068-star  
**LinkedIn:** https://www.linkedin.com/in/saranya-n-702706329/  
**Career interests:** Web Development and Cloud Computing  
**See it live:** `[PLACEHOLDER — Add your deployed GitHub Pages or Netlify URL here]`

![Saranya N. portfolio home page](screenshot.png)

## Features

- **Shared layout across all five pages:** consistent `<header class="site-head">`, navigation, and `<footer class="site-foot">` across `index.html`, `projects.html`, `about.html`, `contact.html`, and `404.html`.
- **Responsive flexbox navigation:** wraps cleanly on narrow screens with a visible lime underline indicator tied to `aria-current="page"` (no `aria-current` on `404.html`).
- **Custom design system (`style.css`):** dark forest green, warm off-white, and subtle lime accents paired with `Playfair Display` and `DM Sans` typography (with graceful system font fallbacks).
- **Accessible by default:** semantic HTML5 landmarks, keyboard skip link (`#main`), visible `:focus-visible` outlines, logical heading hierarchy, descriptive `alt` text, and `prefers-reduced-motion` support.
- **Unique metadata:** every page has its own `<title>` (10–70 characters) and unique `<meta name="description">` (50–160 characters on all four main pages).
- **Honest project showcase:**
  - Personal project entries (*AI Sign Language Translator*, *Smart Placement Preparation Portal*, and *WeatherWise – Smart Weather Alert*) with clearly labeled placeholder preview SVGs until real screenshots, descriptions, and repository links are added.
  - Three *Workora Task 6 starter reference builds* (*Kettle Lane*, *Day Board*, *Page Turner*) displaying the compressed starter WebP screenshots separately so template captures are never misrepresented.
- **Contact page:** includes a verified `mailto:` email link (`saranya20068@gmail.com`), verified GitHub link, and verified LinkedIn profile link (opening in a new tab).
- **Custom `404.html`:** styled to match the site with a clear message and links back to Home and Projects.

## Image Optimization (TODO 5)

All three full-size PNG screenshots from `originals/` were resized to `1200×750` and compressed to WebP images in `images/` (well below the 150 KB limit). Every `<img>` declares explicit `width` and `height`, the hero screenshot on `index.html` loads eagerly, and lower screenshots on `projects.html` use `loading="lazy"`.

| Screenshot | Original (`originals/`) | Optimized (`images/`) | Reduction |
| --- | --- | --- | --- |
| `kettle-lane` | 2160×1350 PNG, 141.9 KB | 1200×750 WebP, **29.7 KB** | 4.8× smaller |
| `day-board` | 2160×1350 PNG, 105.6 KB | 1200×750 WebP, **19.9 KB** | 5.3× smaller |
| `page-turner` | 2160×1350 PNG, 163.2 KB | 1200×750 WebP, **40.8 KB** | 4.0× smaller |

## Running It Locally

Requires Node.js 20 or newer. No `npm install` is needed.

1. Open a terminal inside the `starter` folder.
2. Start the local server: `node serve.mjs`
3. Open `http://localhost:8080` in your browser.
4. Visit `http://localhost:8080/no-such-page` to verify the custom `404.html` page.
5. In a second terminal, run the automated checks: `node check.mjs`

## Testing Results

### Automated checks (`node check.mjs`)

All **20 of 20 checks passed** without modifying `check.mjs`.

![Output of node check.mjs showing 20 of 20 checks passed](screenshot-checks.png)

### HTTP, responsiveness & keyboard checks (`node serve.mjs`)

- Verified HTTP status codes: `/` (`200`), `/index.html` (`200`), `/projects.html` (`200`), `/about.html` (`200`), `/contact.html` (`200`), and `/no-such-page` (`404`).
- Verified all linked CSS, SVG, and WebP assets return `200` with matching MIME types and zero broken images.
- Tested layout overflow across desktop (`1280px`), tablet (`768px`), and mobile (`375px`): `overflowX = false` on all tested views; navigation wraps cleanly on mobile (`headerH = 116px` at `375px` vs `70px` at `768px`/`1280px`).
- Verified keyboard `Tab` order starts with the skip link (`#main`), followed by the brand link, the four navigation links, and page actions.

### Lighthouse scores (Mobile emulation, local)

Audited locally with **Lighthouse 13.9.1** against `node serve.mjs` (Mobile preset, all four categories). Note: external Google Fonts requests (`fonts.googleapis.com` / `fonts.gstatic.com`) were blocked during the offline sandbox run; re-run Lighthouse after deploying live to verify hosted font loading and response headers.

| Page | Performance | Accessibility | Best Practices | SEO | FCP | LCP | CLS | TBT |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `/index.html` | **100** | **100** | **100** | **100** | 1.4 s | 1.4 s | 0 | 0 ms |
| `/projects.html` | **100** | **100** | **100** | **100** | 1.4 s | 1.4 s | 0 | 0 ms |
| `/about.html` | **100** | **100** | **100** | **100** | 1.4 s | 1.4 s | 0 | 0 ms |
| `/contact.html` | **100** | **100** | **100** | **100** | 1.4 s | 1.4 s | 0 | 0 ms |

*Note:* The only binary notice across local runs was `bf-cache` because `serve.mjs` intentionally sends `Cache-Control: no-store` during local development.

![Lighthouse 13.9.1 mobile report for index.html showing 100 in all four categories](lighthouse.png)

## Details to Fill In Before Publishing

- Replace `images/photo.svg` with your own headshot (square WebP, ~320×320, under 50 KB) if desired.
- For *AI Sign Language Translator*, *Smart Placement Preparation Portal*, and *WeatherWise – Smart Weather Alert*: replace the placeholder SVG preview cards with real screenshots (WebP, ≤ 150 KB), confirm project summaries/tech stacks, and add verified repository and live demo links.
- Add your deployed GitHub Pages or Netlify URL at the top of this README and re-run Lighthouse on the live site in an incognito window.

## What This Project Taught Me

Keeping a shared header, navigation bar, and footer synchronized across five standalone HTML pages reinforced the value of consistent relative links, `aria-current="page"`, and automated verification. Resizing and compressing screenshots to WebP with explicit dimensions and lazy loading showed how straightforward habits keep pages fast with zero layout shift.
