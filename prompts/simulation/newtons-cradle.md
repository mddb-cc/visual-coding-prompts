# Newton's cradle

Five steel balls, momentum, reflections - and you can drag them.

- **Type:** Simulation
- **On mddb.cc:** https://mddb.cc/prompts/newtons-cradle
- **Version:** 1, added 2026-12-14
- **Source:** our own wording, after an idea from [Artificial Analysis MicroEvals, p5.js physics collection](https://artificialanalysis.ai/microevals/p5js-physics-1749722945783)
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Create an animation of Newton’s cradle with 5 steel balls. It starts on its own with one ball swinging down; the momentum passes through the row and the ball at the far end swings out, and the motion continues with physically plausible, slowly decaying swings. Make the metal look real, with reflections and shadows, on a good-looking stand. Let the user drag any ball, or several at once, to start a new swing.

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
