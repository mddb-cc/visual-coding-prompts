# Hand-drawn farm

A farm's landing page that looks painted in ink and watercolor.

- **Type:** Web design
- **On mddb.cc:** https://mddb.cc/prompts/watercolor-farm
- **Version:** 1, added 2026-12-15
- **Source:** our own wording, after an idea from [OpenAI GPT-5 coding examples](https://github.com/openai/gpt-5-coding-examples/blob/main/examples/artisan-csa.yaml)
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Build a landing page for a farm that delivers boxes of seasonal vegetables, and make it look painted by hand: paper texture, ink outlines, watercolor washes, warm serif headings and muted earth colors, with every illustration drawn by you in SVG. The hero shows a basket of the season, a short pitch and a field that checks whether the farm delivers to a postcode. Then come four boxes, one per season, whose contents appear on hover or tap; a plan builder (weekly or every two weeks, plus eggs, flowers or bread) that updates the price at once; an illustrated map of the delivery area with pickup points; words from the farmers with line-art portraits; and questions and answers. The illustrations shift gently while the page scrolls, and everything works from the keyboard and on a phone.

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
