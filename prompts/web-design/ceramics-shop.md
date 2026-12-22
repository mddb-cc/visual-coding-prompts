# Ceramics shop

The online shop of a small pottery studio: catalog, product page and cart.

- **Type:** Web design
- **On mddb.cc:** https://mddb.cc/prompts/ceramics-shop
- **Version:** 1, added 2026-12-15
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Design and build the online shop of a small ceramics studio. The home page has a hero, the current collection and the story of the workshop. The catalog has at least twelve pieces (cups, bowls, vases, plates) with pictures you make yourself (SVG, CSS, canvas or WebGL), so that each one looks like a different handmade object, and filters by type, glaze and price. A product page shows several views, a choice of glaze that changes the picture, the size and how to care for the piece. The cart slides in from the side, with quantities and a total; the checkout form checks its fields but sends nothing. Moving between these never reloads the page. Keep it warm, calm and tactile: generous white space, elegant type, small touches of motion, and a layout that works just as well on a phone.

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
