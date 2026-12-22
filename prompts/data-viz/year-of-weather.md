# A year of weather

One city, 365 days: a radial chart and the smaller charts around it.

- **Type:** Data viz
- **On mddb.cc:** https://mddb.cc/prompts/year-of-weather
- **Version:** 1, added 2026-12-15
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Show one year of weather in a city of your choice as an interactive data visualization that looks like a poster. Generate a data set of 365 days that fits what you know about the climate of that city (low, high and average temperature, rain or snow, hours of sunshine, wind), and say on the page that the numbers are illustrative. The centerpiece is a radial chart: the year as a circle, with one mark per day. Around it, two or three smaller charts each answer a question of their own, such as which month is the wettest. Pointing at a day shows its numbers in all the charts at once, and the charts draw themselves in when the page opens. Choose scales, colors and labels like a careful information designer: no rainbow palette, units on every axis, and a short headline over each chart that says what it shows. It must work just as well on a phone.

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
