# Black hole shader

A black hole that bends light: a lensed accretion disk, a photon ring and warped stars.

- **Type:** Shader
- **On mddb.cc:** https://mddb.cc/prompts/black-hole
- **Version:** 1, added 2026-12-21
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Write a WebGL fragment shader that renders a black hole with a glowing accretion disk, seen up close. Bend every light ray step by step in the gravity of the hole, so that the lensing is computed rather than painted on: the far side of the disk shows above and below the black shadow, a thin bright ring of light hugs the edge of the shadow, and the stars behind it are pulled into arcs. The disk is hot gas in turbulent spiral streams that orbit faster toward the center, white-hot inside and cooling to orange and deep red at its outer edge; the side moving toward the viewer is brighter and bluer than the side moving away. Everything, the stars included, is drawn by the shader itself, without image files. Use tone mapping and a soft glow, so that the brightest parts shine without clipping to flat white. Drag to orbit the camera and scroll to come closer or move away; left alone, the camera drifts slowly by itself. Show a small hint with the controls. Keep it smooth on an ordinary laptop, without banding, flicker or crawling noise.

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
