# Subway map of an invented city

A schematic transit map with eight lines, routes and running trains.

- **Type:** Data viz
- **On mddb.cc:** https://mddb.cc/prompts/subway-map
- **Version:** 1, added 2026-12-15
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Design the subway map of a large invented city, in the tradition of the great schematic transit maps. It has at least eight lines and eighty named stations, with interchanges, a loop line, branches, a river, an airport link and fare zones. Lines run only horizontally, vertically or at 45 degrees, with rounded turns; every station name is readable, and no label crosses a line or another label. Make it interactive: hovering a line highlights it and fades the rest, clicking two stations shows the fastest route with its changes and travel time, and small trains run along the lines. Add a legend and a title block, so that the map looks ready to be printed and hung in a station. On a phone it can be panned and zoomed.

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
