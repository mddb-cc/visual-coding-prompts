# Cartoon: the moon in the net

The model gets one line, writes the storyboard and animates its own short film.

- **Type:** Animation
- **On mddb.cc:** https://mddb.cc/prompts/moon-in-the-net
- **Version:** 1, added 2026-12-18
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Write, direct and animate a short cartoon of about 90 seconds from this one line: "One night a fisherman pulls the moon out of the sea in his net."

The characters, the story and the ending are yours. Give it a beginning, a problem that gets worse, a turn and a resolution, and at least one moment the viewer does not see coming. It is a silent film: no dialogue and no captions apart from the title at the start and "The End".

Plan it before you animate it:
- a short description of every character, so that each one looks the same in every shot;
- a storyboard of at least 10 shots, each with its number, length, shot size (wide, medium, close-up), camera move, what happens in it and how it passes into the next.

Then animate exactly that storyboard. Use the language of film: vary the shot sizes, move the camera when it helps the story, let faces and bodies act, and let the light and color follow the mood of the night.

Deliverable (for upload to mddb.cc):
- Save the plan as `storyboard.md`. A "Storyboard" button on the page shows it shot by shot and highlights the shot on screen; build the text into the page instead of loading the file.
- The film starts on its own and runs on a clock, not on counted frames, so it lasts the same on any screen. Show it in a 16:10 picture, letterboxed in other shapes, so that no shot is cropped.
- Under the picture put a thin timeline with a mark at every cut and the number of the current shot: a click on the timeline jumps to that moment, the space bar pauses, and a replay button appears at the end.
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
