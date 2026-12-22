# Solar System Explorer

Planets orbiting the sun: click for info, speed control, rotate and zoom.

- **Type:** 3D
- **On mddb.cc:** https://mddb.cc/prompts/solar-system
- **Version:** 1, added 2026-12-14
- **Source:** quoted from [GPT-5 coding examples by OpenAI](https://github.com/openai/gpt-5-coding-examples/blob/main/examples/solar-system-explorer.yaml); the words "in a single HTML file" are left out, and the "Deliverable" part is added
- **License:** the task is under the MIT License, Copyright 2025 OpenAI ([NOTICE](../../NOTICE.md)); the "Deliverable" part is [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), mddb.cc

## Prompt

```text
Create a single-page app with the following requirements:
- Name: Solar System Explorer
- Goal: Visualize planets orbiting the sun.
- Features: Click planets for info, orbit speed control, and, drag to rotate, zoom in/out.
- The UI should be dark-themed and interactive.

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
