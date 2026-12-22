# Brutalist developer platform

A black-and-white landing page with a visible grid and a live terminal.

- **Type:** Web design
- **On mddb.cc:** https://mddb.cc/prompts/brutalist-platform
- **Version:** 1, added 2026-12-15
- **Source:** our own wording, after an idea from [OpenAI GPT-5 coding examples](https://github.com/openai/gpt-5-coding-examples/blob/main/examples/brutalist-dev-landing-page.yaml)
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Build a landing page for an invented developer platform in a strict brutalist style: black and white only, oversized type, a visible 12-column grid, hard outlines and square corners, and a cursor that shows its grid coordinates. The hero has a blunt headline, one line on what the product does, two buttons and, behind them, a live terminal that types a sample API call and prints the answer. Below it: a wall of invented customer logos in SVG; a switch that inverts the whole page; three code samples with tabs for JavaScript, Python and cURL and a copy button; a pricing table with three plans whose header stays in view, where every button opens a sign-up dialog that sends nothing; and a footer with a site map that can be walked with the keyboard. It must work just as well on a phone.

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
