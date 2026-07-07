# BLUEPRINT — Portfolio Site

Portfolio site for **Blueprint**, the anonymous visual artist & technologist, in association with Studio EX.

**Live preview:** https://studioex-dev.github.io/404Blueprint/

## What's in the build (first pass)

- **Intro animation** — cyan draughting lines self-draw, the BLUEPRINT wordmark plots letter by letter. Skippable, plays once per session.
- **Scroll-pinned hero** — the B/W mask render deconstructs into a node-and-edge network as you scroll (a nod to The Six Degrees), with line-by-line headline reveals.
- **Constellation / Index gallery** — the six selected works arrange as a connected node network or a clean editorial grid, morphing between the two.
- **Roll-text nav**, **odometer counters** (stats, prices, indices), **magnetic buttons**, parallax case visuals.
- All six works with case sections, the Studio EX / Social-IZM exhibition band, contact form, meta footer.
- Respects `prefers-reduced-motion` (static poster, static grid, no pinning).

## Still to come

- Real cover imagery + film/video loops per work (current covers are generated schematics)
- Per-work sub-pages (`/works/{slug}`) — case narratives currently live on the main page
- Final copy for The Cost of War (marked TBC)
- Self-hosted fonts

## Stack

Single static `index.html` — GSAP + ScrollTrigger, Lenis smooth scroll, canvas particle system. No build step. Assets in `/assets`.
