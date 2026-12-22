# Point-and-click: the clockmaker's workshop

From one line, a short adventure with scenes, an inventory and a chain of puzzles.

- **Type:** Game
- **On mddb.cc:** https://mddb.cc/prompts/clockmaker-escape
- **Version:** 1, added 2026-12-21
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Write, draw and build a short point-and-click adventure from this one line: "You wake up locked in the workshop of a clockmaker who has vanished, and every clock in the room shows a different time."

The story, the puzzles and the ending are yours. A first-time player should reach the ending in about ten minutes.

The game needs:
- at least three scenes that you draw yourself (SVG, canvas or CSS), linked by doors, hatches or stairs;
- an inventory: the player picks up items, looks at them, combines two of them into one and uses them on the scene;
- a chain of at least six puzzles, where solving one gives what the next one needs, and the clocks are part of it;
- answers that can be worked out from what the scenes and the clockmaker's notes show, never guessed: anything that can be used shows it when the player points at it, so there is no pixel hunting;
- a voice: a short line whenever the player looks at something, and pieces of the clockmaker's story that, by the end, tell where he went;
- a hint button that gives a gentle nudge on the first press and the answer to the current puzzle on the third.

Deliverable (for upload to mddb.cc):
- Save a step-by-step walkthrough from the start to the ending as `walkthrough.md`. A "Walkthrough" button on the page shows it; build the text into the page instead of loading the file.
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
