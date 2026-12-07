# Application Portfolio — Eshanki UD

Standalone portfolio, retuned for each application. The `uts-version` tag holds the earlier version written for the University of Technology Sydney role.
Separate repo and separate live link from the main portfolio at `eshanud.github.io`.

Self-contained: the four case studies and all their assets live in this repo, so the
site works entirely from its own URL with no dependency on the main portfolio.

## Structure

    index.html              Home — hero, work grid, reel, process, about, contact
    img/                    Cover images for the work grid and reel
    Cards/                  Four full case studies + their assets (img/, screens/, ds/)
    Dashboards/             CapiCITI interactive dashboard screens (iframed by the case study)
    Eshanki-UD-Resume.pdf   CV, linked from the hero and contact section

## Design

- Font: SF Pro on Apple devices, Inter fallback elsewhere
- Palette: `#FFFFFF` background, `#000000` ink, greyscale accents
- Australian spelling throughout (visualisation, organisation)
- Section IDs are `featured`, `works`, `process`, `about`, `contact` — the case
  studies link back to `../index.html#featured`, so **do not rename these**

## Still to fill in

- LinkedIn and Behance URLs in the contact section (currently `href="#"`)
- The "Why UTS" paragraph in About is written generically — sharpen it to name the
  actual team and role once known

## Known issue

`Cards/img/vf-21-voltfleet-final-suite-all-8-screens.png` is 6MB and there are
several other 1MB+ PNGs in `Cards/img/`. The VoltFleet case study is slow on a
poor connection. Worth compressing before this link goes to anyone.

## Local preview

    npx serve -l 4321 .

## Deploy to GitHub Pages

Create an empty repo named `uts-portfolio` on GitHub, then:

    git remote add origin https://github.com/eshanud/uts-portfolio.git
    git push -u origin main

Then Settings → Pages → Source: `main` / root.

Live at `https://eshanud.github.io/uts-portfolio/`
