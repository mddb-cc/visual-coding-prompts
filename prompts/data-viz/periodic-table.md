# Periodic table

All 118 elements, colored by category, state, density or year of discovery.

- **Type:** Data viz
- **On mddb.cc:** https://mddb.cc/prompts/periodic-table
- **Version:** 1, added 2026-12-15
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Build an interactive periodic table of all 118 elements, laid out correctly, with the lanthanides and actinides in rows of their own. Every cell shows the atomic number, symbol, name and atomic mass. The reader chooses what the color means: the category, the state of matter at a temperature set with a slider, the electronegativity, the density or the year of discovery, each with its own legend. Clicking an element opens a panel with its key facts, what it is used for and an animated diagram of its electron shells. The data must be accurate: where a value is unknown, say so instead of inventing one. Make it beautiful enough to hang on a wall, and usable on a phone.

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
