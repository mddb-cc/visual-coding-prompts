# Hex tactics against the computer

A turn-based battle on a hex map against an opponent that explains its moves.

- **Type:** Game
- **On mddb.cc:** https://mddb.cc/prompts/hex-tactics
- **Version:** 1, added 2026-12-21
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit mddb.cc

## Prompt

```text
Make a turn-based tactics game on a hex map, one player against the computer. Each side has six units of three kinds: knights that hit hard up close, archers that shoot two hexes away but are weak in melee, and scouts that move far but hit lightly. The map has open grass; forest, which slows movement and halves the damage a unit takes; hills, from which archers shoot one hex further; and a river that can be crossed only at bridges. On its turn each unit may move and then attack once. Clicking a unit shows where it can go and whom it can attack, with the expected damage before the attack is confirmed; units walk and strike with short animations. The computer must play like a thinking opponent, not at random: it focuses its fire, keeps its archers behind its knights, uses cover and pulls back badly wounded units. A "Show AI thinking" switch marks each move the computer makes and explains it in one short line. A side wins by destroying the other or by holding the castle in the middle of the map for three turns in a row. Add a battle log, a short how-to-play panel and a "New battle" button that makes a new random map, mirrored so that it is fair to both sides.

Deliverable (for upload to mddb.cc):
- Build the result as a small static website: a folder with `index.html` as the entry point, plus any other files it needs (JS, CSS, SVG, images, fonts, 3D models).
- Opening `index.html` must show the result filling the browser window. Design for a 16:10 window (1280×800), and keep it working at any size down to 360 px wide.
- Make it fully self-contained and offline: everything the page loads must be a file inside the folder, referenced by a relative path. No CDNs, no external URLs, no requests to any other site. If you use a library (three.js, p5.js, …), save its file into the folder; the same goes for fonts, or use system fonts.
- The page will run in a sandboxed frame: do not rely on localStorage, cookies, alerts or pop-ups. Sound is optional and may start only after a click.
- Allowed file types: html, css, js, mjs, json, svg, png, jpg, jpeg, gif, webp, avif, ico, woff, woff2, ttf, otf, glb, gltf, bin, mp3, ogg, wav, txt, md. At most 300 files, 10 MB in total.
- Zip the folder so that `index.html` sits at the root of the archive, and name it `result.zip`. If you cannot create files, give me the full contents of every file with its path instead.
- Work autonomously: do not ask me questions, make your own choices and finish the whole task.
```
