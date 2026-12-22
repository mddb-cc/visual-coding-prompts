# Balls in a spinning heptagon

20 numbered balls bouncing inside a rotating heptagon, with real collisions.

- **Type:** Simulation
- **On mddb.cc:** https://mddb.cc/prompts/spinning-heptagon
- **Version:** 1, added 2026-12-14
- **Source:** our own wording, after an idea from [KCORES LLM Arena and Electric Azimuth](https://github.com/KCORES/kcores-llm-arena)
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Simulate 20 balls bouncing inside a spinning heptagon, using an HTML canvas and plain JavaScript (no physics library: write your own collision detection and response).
- The heptagon spins around its center, one full turn every 5 seconds, and is large enough to hold all the balls.
- All balls start at the center and fall under gravity, with friction and realistic, bouncy collisions against the rotating walls and against each other. No ball may ever escape the heptagon.
- Every ball has its own color, shows its number from 1 to 20, and visibly spins as it rolls.

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
