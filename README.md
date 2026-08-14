# Ange — Portfolio

Personal product/business technology portfolio, built as a static multi-page site.

**Live site:** _add your live link here once deployed_

## Pages

- `index.html` — landing page: short intro with headshot, quick facts, two project case studies (RezFind, AidFind), experience timeline with an IBM photo
- `rezfind-story.html` — blog-style case study on RezFind, my first self-directed product
- `aidfind-story.html` — blog-style case study on AidFind, my second self-directed product

## Assets

- `assets/ange-headshot.jpeg` — profile photo, used in the hero
- `assets/ange-ibm.jpeg` — photo outside IBM's Toronto office, used in the About section
- `assets/rezfind-screenshot.png` — screenshot of the live RezFind prototype
- `assets/aidfind-screenshot.png` — screenshot of the live AidFind prototype

## Before you deploy — fill these in

Search the HTML files for these placeholders and swap in your real info:

- `mailto:youremail@example.com` (appears in all three files, in the nav and footer) — replace with your real email
- The `href="#"` LinkedIn and GitHub links in the `index.html` footer — replace `#` with your real profile URLs
- The AidFind live-prototype links (`https://sonange-arch.github.io/aidfind-prototype/`) assume you name that repo `aidfind-prototype` under your existing GitHub username — update if you name it differently

## Deploy with GitHub Pages

Same flow as the RezFind prototype repo:

1. Create a new **public** GitHub repository (e.g. `portfolio`)
2. Upload `index.html`, `rezfind-story.html`, `aidfind-story.html`, and the `assets` folder (drag the whole folder in, or upload each asset individually and make sure it lands in a folder literally named `assets`)
3. Go to **Settings → Pages**, set Source to "Deploy from a branch," branch `main`, folder `/ (root)`, click Save
4. Wait about a minute, refresh, and your live URL will appear

Don't forget: AidFind itself also needs its own separate repo and GitHub Pages deployment (same steps, different repo, e.g. `aidfind-prototype`) before its "View live prototype" links on this site will actually work.

## Tech

Plain HTML/CSS/vanilla JS, no build step, no dependencies. RezFind uses a garnet/gold palette;
AidFind uses a distinct emerald/gold palette so each product reads as its own brand while sharing
the same typography system (Georgia display, system-ui body) across the whole portfolio.

