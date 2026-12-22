# Esports finals

A neon tournament page with an interactive bracket that plays itself.

- **Type:** Web design
- **On mddb.cc:** https://mddb.cc/prompts/esports-finals
- **Version:** 1, added 2026-12-15
- **Source:** our own wording, after an idea from [OpenAI GPT-5 coding examples](https://github.com/openai/gpt-5-coding-examples/blob/main/examples/esports-tournament-landing-page.yaml)
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Build a landing page for the finals of an esports tournament in an invented game: neon on black, high contrast, loud but readable. The hero has an animated canvas or WebGL backdrop, the title, the dates and three buttons. The centerpiece is an interactive bracket for 16 teams with invented names and logos you draw: hovering a team lights up its path, and a demo mode plays the tournament match by match up to the final. Around it: a schedule in the visitor’s own time zone with filters by day and stage; team cards with the roster, roles and recent form, any two of which can be compared side by side; a mock stream player with a ticker of what is on now and next; the venue; and a FAQ. Respect the reduced-motion setting, and keep the ticket button within reach on a phone.

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
