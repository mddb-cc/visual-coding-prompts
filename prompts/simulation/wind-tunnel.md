# Wind tunnel

Air flowing past a cylinder, a wing and shapes you draw: vortices, lift and stall.

- **Type:** Simulation
- **On mddb.cc:** https://mddb.cc/prompts/wind-tunnel
- **Version:** 1, added 2026-12-21
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Build a 2D wind tunnel: air flows from left to right past obstacles, simulated in real time by a fluid solver you write yourself, without a physics library. It starts with a round cylinder in the stream, and at the starting wind speed the wake behind it rolls up into a Kármán vortex street: vortices peel off one side of the cylinder and then the other and drift away downstream. Thin streaks of colored smoke enter from the left edge, so that the flow can be read at a glance. A slider sets the wind speed, and the page shows the Reynolds number it corresponds to: slow air flows smoothly around the shape, faster air sheds vortices. The user can draw obstacles with the mouse or a finger, erase them, and pick ready shapes: the cylinder, a square, the side view of a car and a wing whose angle of attack is set with a second slider. For the wing, arrows show the lift and the drag on it: tilting the wing raises the lift, until at a steep angle the flow tears away from its upper side and the wing stalls. A switch changes the view between smoke, speed, vorticity and pressure, each with a color legend. The simulation must stay stable at every setting, without blow-ups, flicker or air leaking through walls, and run smoothly on an ordinary laptop.

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
