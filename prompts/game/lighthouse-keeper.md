# Lighthouse keeper

Guide ships through a storm with a lighthouse beam.

- **Type:** Game
- **On mddb.cc:** https://mddb.cc/prompts/lighthouse-keeper
- **Version:** 1, added 2026-12-15
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Make a one-screen arcade game: you are a lighthouse keeper on a stormy night. Ships come toward a rocky coast out of the dark. Aim the lighthouse beam with the mouse or the arrow keys: a ship that stays in the light long enough steers safely into the harbor, and a ship left in the dark too long crashes on the rocks and costs a life. The storm grows over time: more ships, faster waves, fog and flashes of lightning. Show the score and lives, a start screen with the controls, and a game-over screen with a restart.

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
