# Visual coding prompts for LLMs

37 prompts that show what a language model can build: 3D scenes, games, simulations, shaders, data visualizations, web pages and SVG drawings. Every prompt asks for a page that opens in a browser, so you judge the answer by looking at it.

They are the prompts of [mddb.cc](https://mddb.cc), where you can open what different models made from the same text and compare two of them side by side.

## How to use

1. Open a prompt from the list below and copy the text in the box.
2. Send it to your model or coding agent as one message.
3. Unpack the `result.zip` you get back and open `index.html`. If the page stays empty, run `python3 -m http.server` in that folder and open http://localhost:8000: browsers block some scripts in files opened straight from the disk.

To compare models fairly, give each one the same text, one try and no follow-up messages, and write down the reasoning level.

Every prompt ends with the same "Deliverable" part: a page with no outside requests, packed so that it can be uploaded to mddb.cc. If you only want to look at the result yourself, you can drop that part.

[prompts.json](prompts.json) has the same texts for scripts.

## Prompts

### 3D

| Prompt | What it asks for | On mddb.cc |
|---|---|---|
| [Parametric planetary gearbox for 3D printing](prompts/3d/parametric-gearbox.md) | A small CAD tool for one model: change a dimension and the printable gearbox rebuilds. | [page](https://mddb.cc/prompts/parametric-gearbox) |
| [Tiny planet](prompts/3d/tiny-planet.md) | A tiny 3D world with a town, a train around it, and day and night. | [page](https://mddb.cc/prompts/tiny-planet) |
| [Solar System Explorer](prompts/3d/solar-system.md) | Planets orbiting the sun: click for info, speed control, rotate and zoom. | [page](https://mddb.cc/prompts/solar-system) |

### Animation

| Prompt | What it asks for | On mddb.cc |
|---|---|---|
| [Cartoon: the runaway kite](prompts/animation/runaway-kite.md) | A one-minute cartoon from our storyboard: eleven shots, cuts and continuity. | [page](https://mddb.cc/prompts/runaway-kite) |
| [Cartoon: the moon in the net](prompts/animation/moon-in-the-net.md) | The model gets one line, writes the storyboard and animates its own short film. | [page](https://mddb.cc/prompts/moon-in-the-net) |
| [Chain-reaction machine](prompts/animation/chain-reaction.md) | A looping chain-reaction machine that waters a flower. | [page](https://mddb.cc/prompts/chain-reaction) |
| [Aquarium](prompts/animation/aquarium.md) | A living aquarium: schooling fish, plants, bubbles, light rays and feeding. | [page](https://mddb.cc/prompts/aquarium) |
| [Fireworks show](prompts/animation/fireworks.md) | An autonomous fireworks show over a night skyline. | [page](https://mddb.cc/prompts/fireworks) |
| [In the style of Kandinsky](prompts/animation/kandinsky.md) | Generative art in the style of Wassily Kandinsky. | [page](https://mddb.cc/prompts/kandinsky) |

### Game

| Prompt | What it asks for | On mddb.cc |
|---|---|---|
| [Ice puzzle with a solver](prompts/game/ice-slide-puzzle.md) | A sliding penguin, twelve levels of its own design and a solver that proves each one. | [page](https://mddb.cc/prompts/ice-slide-puzzle) |
| [Hex tactics against the computer](prompts/game/hex-tactics.md) | A turn-based battle on a hex map against an opponent that explains its moves. | [page](https://mddb.cc/prompts/hex-tactics) |
| [Point-and-click: the clockmaker's workshop](prompts/game/clockmaker-escape.md) | From one line, a short adventure with scenes, an inventory and a chain of puzzles. | [page](https://mddb.cc/prompts/clockmaker-escape) |
| [Lighthouse keeper](prompts/game/lighthouse-keeper.md) | Guide ships through a storm with a lighthouse beam. | [page](https://mddb.cc/prompts/lighthouse-keeper) |
| [Endless runner](prompts/game/endless-runner.md) | A captivating endless runner with pixelated dinosaurs. | [page](https://mddb.cc/prompts/endless-runner) |

### Illustration

| Prompt | What it asks for | On mddb.cc |
|---|---|---|
| [Robot night market](prompts/illustration/robot-night-market.md) | A detailed SVG of a lantern-lit night market run by robots. | [page](https://mddb.cc/prompts/robot-night-market) |
| [Cat on a fence](prompts/illustration/cat-on-fence.md) | An animated SVG of a cat walking along a fence. | [page](https://mddb.cc/prompts/cat-on-fence) |
| [Unicorn](prompts/illustration/unicorn.md) | The unicorn from the "Sparks of AGI" paper, as SVG. | [page](https://mddb.cc/prompts/unicorn) |

### Web design

| Prompt | What it asks for | On mddb.cc |
|---|---|---|
| [Time travel agency](prompts/web-design/time-travel-agency.md) | The landing page of a travel agency that sells trips through time. | [page](https://mddb.cc/prompts/time-travel-agency) |
| [Dive to the ocean floor](prompts/web-design/ocean-descent.md) | A scroll story from the sunlit surface down to the Mariana Trench. | [page](https://mddb.cc/prompts/ocean-descent) |
| [Ceramics shop](prompts/web-design/ceramics-shop.md) | The online shop of a small pottery studio: catalog, product page and cart. | [page](https://mddb.cc/prompts/ceramics-shop) |
| [Brutalist developer platform](prompts/web-design/brutalist-platform.md) | A black-and-white landing page with a visible grid and a live terminal. | [page](https://mddb.cc/prompts/brutalist-platform) |
| [Hand-drawn farm](prompts/web-design/watercolor-farm.md) | A farm's landing page that looks painted in ink and watercolor. | [page](https://mddb.cc/prompts/watercolor-farm) |
| [Esports finals](prompts/web-design/esports-finals.md) | A neon tournament page with an interactive bracket that plays itself. | [page](https://mddb.cc/prompts/esports-finals) |

### Data viz

| Prompt | What it asks for | On mddb.cc |
|---|---|---|
| [World map from memory](prompts/data-viz/world-from-memory.md) | Every coastline written from memory, then bent through five map projections. | [page](https://mddb.cc/prompts/world-from-memory) |
| [Timeline of everything](prompts/data-viz/timeline-of-everything.md) | 13.8 billion years on one line, zooming from the Big Bang down to a single day. | [page](https://mddb.cc/prompts/timeline-of-everything) |
| [A million taxi rides](prompts/data-viz/million-rides.md) | A year of rides in an invented city: five linked charts that answer every drag of the mouse. | [page](https://mddb.cc/prompts/million-rides) |
| [Subway map of an invented city](prompts/data-viz/subway-map.md) | A schematic transit map with eight lines, routes and running trains. | [page](https://mddb.cc/prompts/subway-map) |
| [Periodic table](prompts/data-viz/periodic-table.md) | All 118 elements, colored by category, state, density or year of discovery. | [page](https://mddb.cc/prompts/periodic-table) |
| [A year of weather](prompts/data-viz/year-of-weather.md) | One city, 365 days: a radial chart and the smaller charts around it. | [page](https://mddb.cc/prompts/year-of-weather) |

### Simulation

| Prompt | What it asks for | On mddb.cc |
|---|---|---|
| [Wind tunnel](prompts/simulation/wind-tunnel.md) | Air flowing past a cylinder, a wing and shapes you draw: vortices, lift and stall. | [page](https://mddb.cc/prompts/wind-tunnel) |
| [Tearable cloth in 3D](prompts/simulation/tearable-cloth.md) | A curtain in the wind that you can pull, cut and tear, in silk, denim or rubber. | [page](https://mddb.cc/prompts/tearable-cloth) |
| [Ant colony](prompts/simulation/ant-colony.md) | An ant farm where paths to food emerge from pheromone trails. | [page](https://mddb.cc/prompts/ant-colony) |
| [Balls in a spinning heptagon](prompts/simulation/spinning-heptagon.md) | 20 numbered balls bouncing inside a rotating heptagon, with real collisions. | [page](https://mddb.cc/prompts/spinning-heptagon) |
| [Newton's cradle](prompts/simulation/newtons-cradle.md) | Five steel balls, momentum, reflections - and you can drag them. | [page](https://mddb.cc/prompts/newtons-cradle) |

### Shader

| Prompt | What it asks for | On mddb.cc |
|---|---|---|
| [Black hole shader](prompts/shader/black-hole.md) | A black hole that bends light: a lensed accretion disk, a photon ring and warped stars. | [page](https://mddb.cc/prompts/black-hole) |
| [Lava lamp shader](prompts/shader/lava-lamp.md) | A raymarched lava lamp with blobs that rise, merge and split. | [page](https://mddb.cc/prompts/lava-lamp) |
| [Julia set shader](prompts/shader/julia-shader.md) | An animated Julia set in a fragment shader, with zoom and pan. | [page](https://mddb.cc/prompts/julia-shader) |

## Seven more, by link

mddb also uses these well-known prompts. They belong to other people, and their license, where there is one, does not fit the terms below, so the links lead to the originals.

| Prompt | Author or source | On mddb.cc |
|---|---|---|
| [Pelican riding a bicycle](https://simonwillison.net/2024/Oct/25/pelicans-on-a-bicycle/) | Simon Willison | [page](https://mddb.cc/prompts/pelican-bicycle) |
| [Octopus playing a pipe organ](https://gally.net/temp/20251107pelican-alternatives/index.html) | Tom Gally | [page](https://mddb.cc/prompts/octopus-pipe-organ) |
| [Double pendulum](https://artificialanalysis.ai/microevals/double-pendulum-simulation-1752168953850) | Artificial Analysis MicroEvals | [page](https://mddb.cc/prompts/double-pendulum) |
| [Earth to Mars and back](https://github.com/KCORES/kcores-llm-arena/tree/main/benchmark-mars-mission) | KCORES LLM Arena | [page](https://mddb.cc/prompts/mars-mission) |
| [Voxel pagoda garden](https://youmind.com/prompts/voxel-art-pagoda-garden-single-file-html-scene-677) | a community prompt, November 2025 | [page](https://mddb.cc/prompts/voxel-pagoda) |
| [House with a chimney in WebGL](https://nicholas.carlini.com/writing/2024/evaluation_examples/webgl_triangle.py.TestDrawHouse_deepseek-reasoner.html) | Nicholas Carlini | [page](https://mddb.cc/prompts/webgl-house) |
| [Minesweeper](https://senko.net/vibecode-bench/) | Senko Rašić | [page](https://mddb.cc/prompts/minesweeper) |

## License

The prompts are under [CC BY 4.0](LICENSE): use them, change them and publish them, also commercially, as long as you credit mddb.cc. For example:

> Prompt: [Tiny planet](https://mddb.cc/prompts/tiny-planet) by mddb.cc, CC BY 4.0

Four prompts quote other authors under their own licenses, and eight are our wording of ideas that others tried first. Each of those files names its source, and [NOTICE.md](NOTICE.md) has the details.

Something is credited wrong, or a prompt can be read in two ways? Open an issue or write to support@mddb.cc.
