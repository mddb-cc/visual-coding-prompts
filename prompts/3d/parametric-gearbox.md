# Parametric planetary gearbox for 3D printing

A small CAD tool for one model: change a dimension and the printable gearbox rebuilds.

- **Type:** 3D
- **On mddb.cc:** https://mddb.cc/prompts/parametric-gearbox
- **Version:** 1, added 2026-12-21
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Build a small CAD tool in the browser for one parametric model: a planetary gearbox that someone is going to 3D print. All the geometry is generated in code from the parameters, and the model rebuilds as soon as any parameter changes.

The model:
- a sun gear, three to six planet gears, a ring gear inside a round housing, and a planet carrier that holds the planets on pins and ends in an output shaft;
- real involute teeth computed from the module and the number of teeth, not triangles or a sine wave; the teeth can be straight, helical or herringbone;
- the gearbox works: drag the sun gear or press play, and every part turns at its correct speed, with the teeth rolling on each other and never passing through one another.

Parameters, in millimeters and degrees, each with its own limits: module, teeth on the sun, teeth on the planets, number of planets, face width, helix angle, backlash between the teeth, housing wall thickness and the bore of the input shaft. Derived values are shown with their formulas and cannot be typed in: teeth on the ring (sun + 2 × planet), outer diameter, gear ratio.

Work the way a real CAD program does:
- a feature tree for every part (for example: tooth profile, extrude, bore, pin holes, chamfer); a feature can be switched off, and the part rebuilds without it;
- constraints are checked before every rebuild: if the planets cannot be spaced evenly (sun + ring teeth must divide by the number of planets), if the planets would collide, if teeth would be undercut, or if a wall gets thinner than two 0.4 mm nozzle lines, say why in plain words, keep the last valid model on screen and offer the nearest valid value;
- undo and redo for every change;
- dimension labels in the view for the main sizes, a section view that cuts the gearbox in half to show the gaps between parts, an exploded view, and a parts list;
- printability: the gearbox must fit a 220 × 220 × 250 mm print bed, and every part shows its volume and its weight in PLA (1.24 g/cm³).

Export: a button for each part saves it as a binary STL in millimeters, laid flat for printing. The page may run where downloads are blocked, so an export must also prove itself on the page: show the file size, the number of triangles, the size of the part in millimeters, and a check that the mesh is closed (every edge shared by exactly two triangles).

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
