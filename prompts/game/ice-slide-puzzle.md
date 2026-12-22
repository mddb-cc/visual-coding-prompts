# Ice puzzle with a solver

A sliding penguin, twelve levels of its own design and a solver that proves each one.

- **Type:** Game
- **On mddb.cc:** https://mddb.cc/prompts/ice-slide-puzzle
- **Version:** 1, added 2026-12-21
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Make a puzzle game on ice. A penguin stands on a grid, and every move sends it sliding in that direction until it hits a rock or the edge of the grid: it cannot stop halfway. To finish a level, the penguin has to come to rest exactly on the fish. Design twelve levels yourself, from a warm-up of three moves to levels that need about fifteen, and bring in new pieces one at a time: holes that end the attempt, cracked ice that turns into a hole once the penguin has slid over it, and arrow tiles that turn the slide in their direction. Every level must be solvable. Build a solver into the game: a "Show solution" button searches for the shortest solution of the current level and plays it move by move, and the level shows the length of that solution next to the number of moves you have made. All twelve levels are open from the start in a level menu. Play with the arrow keys or by swiping, with undo and restart. Make it charming: the penguin waddles, slides and bumps into rocks, and a solved level feels rewarding.

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
