# World map from memory

Every coastline written from memory, then bent through five map projections.

- **Type:** Data viz
- **On mddb.cc:** https://mddb.cc/prompts/world-from-memory
- **Version:** 1, added 2026-12-24
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Draw an interactive map of the world without any map data: write the coastlines yourself, from memory, as lists of longitude and latitude in your code. Do not download, import or trace a ready-made map. Every continent and large island must be recognizable by its outline alone, from Scandinavia and Italy to Japan, Madagascar and New Zealand, and twenty large cities stand where they really are.

The map can be shown in five projections, computed with formulas you write yourself, without a mapping library: a globe, Mercator, Robinson, Mollweide and azimuthal equidistant. Switching between them is a smooth morph in which every point travels from its old place to the new one. Dragging turns the Earth under the projection, in all five of them, so that any place can be brought to the center. The land must be cut cleanly at the edge of the map: no lines shooting across it, no continents turned inside out, no fills that spill into the ocean.

Show what each projection does to the truth. A switch lays circles of the same real size all over the Earth, and they swell or flatten with the projection. Clicking two cities draws the shortest route between them as a great circle, with its length in kilometers. A "True size" tool lets the reader pick up Greenland, or any other large island or continent, and drag it anywhere: it keeps its real size on the sphere, so its outline grows and shrinks on the map as it moves. For each projection, one short line says what it keeps true and what it distorts.

Make it look like a page of a fine modern atlas: a calm palette, a thin grid of meridians and parallels, city names that do not overlap. It must move smoothly on an ordinary laptop and work by touch on a phone.

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
