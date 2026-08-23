# UTS Portfolio

Standalone portfolio site prepared for University of Technology Sydney.
Separate from the main portfolio at `eshanud.github.io`.

- Single self-contained file: `index.html` (all CSS + JS inline, no build step)
- Font: SF Pro on Apple devices, Inter fallback everywhere else
- Palette: `#FFFFFF` background, `#000000` ink

## What to replace

Everything marked `Placeholder`, `[ ... ]`, or `<!-- PLACEHOLDER -->`:

| Section    | Replace |
|------------|---------|
| Hero       | Role line, headline, tagline, PDF link |
| Strip      | Skill words in the marquee (both copies — they must match) |
| Work       | 4 project cards: cover image, title, problem statement, role, outcomes, link |
| Reel       | 6 supporting slides (both copies — they must match) |
| Process    | 4 stage names + descriptions |
| About      | 4 paragraphs, 3 stats, 10 skill rows |
| Contact    | Closing line, email, social links |
| Footer     | Name, last-updated date |

### Swapping a placeholder tile for a real image

Replace:

    <div class="placeholder ph-1">Project 01<small>Cover image · 1600×1200</small></div>

with:

    <img class="craft-img" src="project-01.png" alt="Project One — short description" />

Cover images: 1600×1200 (4:3). Keep them under ~300KB each.

## Deploy to GitHub Pages

Create an empty repo named `uts-portfolio` on GitHub first, then:

    git remote add origin https://github.com/<username>/uts-portfolio.git
    git push -u origin main

Then in the repo: Settings → Pages → Source: `main` / root.

Live at: `https://<username>.github.io/uts-portfolio/`
