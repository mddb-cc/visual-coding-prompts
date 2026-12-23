# Timeline of everything

13.8 billion years on one line, zooming from the Big Bang down to a single day.

- **Type:** Data viz
- **On mddb.cc:** https://mddb.cc/prompts/timeline-of-everything
- **Version:** 1, added 2026-12-24
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Build one continuous timeline from the Big Bang to today, 13.8 billion years long, that the reader can zoom from the whole of time down to a single day, about five trillion times closer. There are no levels, pages or jumps in between, and the scale is linear at every zoom: seen whole, all of human history is thinner than a pixel. Zoom toward the pointer with the wheel or a pinch, and drag to move along the line.

The axis always shows a handful of round, sensible dates in the unit that fits, from billions of years through centuries and months to single days, and one unit fades into the next. The calendar is right: leap years count, and 1 BC is followed by AD 1.

Put at least 150 real events on it, in at least six tracks such as the cosmos, the Earth, life, people, science and the arts, with at least forty of them from the last hundred years and placed on their exact day. Where scientists know only a range, draw a range and say so instead of inventing an exact date. Long periods, such as geological eras, ice ages and empires, are bars whose names stay in view for as long as any part of the bar is on the screen. The most important events show first, and closer up the smaller ones join them. Labels never overlap, and they do not flicker or jump around while the reader zooms.

Choosing an event from a search box flies there along a smooth path, out and back in. A "Play" button gives a tour of ten stops, from the Big Bang to today, in about ninety seconds. A line of text always says how much of all time is on the screen, in words that a person can feel. The picture must stay steady even at the deepest zoom, where rounding errors make careless timelines shake.

Make it beautiful: something between a museum wall and a star chart. It must run smoothly on an ordinary laptop and work by touch on a phone.

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
