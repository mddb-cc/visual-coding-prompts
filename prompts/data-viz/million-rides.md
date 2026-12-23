# A million taxi rides

A year of rides in an invented city: five linked charts that answer every drag of the mouse.

- **Type:** Data viz
- **On mddb.cc:** https://mddb.cc/prompts/million-rides
- **Version:** 1, added 2026-12-24
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Generate one year of taxi rides in a city you invent, one million rides, and build a page for exploring them. The city has districts, an airport, a river with bridges, and habits: rush hours, weekends, seasons. Hide five events in the data, such as a snowstorm, a marathon or a closed bridge, so that each one leaves a trace a careful reader can find.

Five linked views show the same rides: a map of pickups, the days of the year, the hours of the week, the length of a ride and its price. Dragging across any of them selects a part, and the other four follow while the pointer is still moving, without a visible delay. Selections combine, and each can be moved, resized or cleared. The number of selected rides is always shown and always agrees between the views.

Write the engine yourself, without a chart or data library. The page opens within three seconds and shows progress while the data is being generated. A "Find the stories" button reveals the five hidden events one by one and sets the selection that proves each of them.

The page never freezes the browser, not even while it generates the data. On a phone it starts with 100,000 rides, says so, and offers the full million with a button. Everything works by touch as well.

Deliverable (for upload to mddb.cc):
- The sandboxed frame does not load a web worker from a separate file. If you use a worker, create it from a Blob inside the page.
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
