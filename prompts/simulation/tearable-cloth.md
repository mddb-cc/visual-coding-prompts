# Tearable cloth in 3D

A curtain in the wind that you can pull, cut and tear, in silk, denim or rubber.

- **Type:** Simulation
- **On mddb.cc:** https://mddb.cc/prompts/tearable-cloth
- **Version:** 1, added 2026-12-21
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Simulate a large piece of cloth in 3D and write the physics yourself, without a physics library. It hangs from a rail by its two top corners and a few points between them; gravity pulls it into soft folds, and a gusty wind makes it billow and ripple. The user can grab any point of the cloth and pull it with the mouse or a finger. A cutting mode, or dragging with Shift held, slices the cloth along the path of the pointer, and the cut parts come apart and hang naturally; pulled too hard, the cloth also tears by itself where the strain is highest. Buttons drop a heavy ball onto the cloth, release the pins so that it falls and drapes over the ball and the floor, and bring back the original cloth. A switch chooses the fabric: silk is light and flowing, denim is heavy and stiff, and rubber stretches a lot and springs back, while the other fabrics hardly stretch at all. Light the scene so that the folds read as fabric: soft shading, shadows on the floor, a different color on each side of the cloth, and a camera that orbits with the right mouse button or two fingers. The cloth must never pass through the ball or the floor, jitter or explode, even when yanked hard, and it must run smoothly on an ordinary laptop.

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
