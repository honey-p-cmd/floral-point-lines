# Floral Point-Lines

Interactive 3D flowers drawn entirely from glowing points and fine hairlines in raw WebGL. Move your mouse (or drag a finger) and the flowers turn in 3D while they wobble and shimmer on their own.

Each piece is a **single, self-contained HTML file**. There is no build step, no libraries and no assets. Open a file in a browser and it runs.

## The pieces

| File | What it shows |
| --- | --- |
| `dahlias.html` | Bouquet of three dahlias with spiralling, pointed petals |
| `lily.html` | Three open crimson-and-pink lilies with dark freckles, golden nectar and stamens, plus a wilted lily, a closed bud, leaves and stems |
| `orchids.html` | Two arching sprays of moth orchids with buds, in violet and golden |
| `peonies.html` | Four ruffled peonies in blush, pink, rose and hot pink, plus a bud |
| `sunflower.html` | Three sunflowers and one nodding sunflower, each with a seed disk, two rings of golden ray petals and green bracts, plus a bud, serrated leaves and bristly stems |

## Run it

1. Clone or download the repo.
2. Open any `.html` file in a modern browser.

```bash
git clone https://github.com/honey-p-cmd/floral-point-lines.git
cd floral-point-lines
open sunflower.html   # or just double-click the file
```

Requires a browser with WebGL support (any current Chrome, Firefox, Safari or Edge).

## Controls

- **Mouse move or touch drag:** rotate the flowers in 3D
- **Space bar** (`lily.html` and `sunflower.html`): pause and resume the animation
- A slow breathing wobble and grain shimmer run automatically

## How it works

- **Procedural geometry:** petals are curved strips. A centreline bends along the length, the strip is widened across it, then cupped, twisted and ruffled. Thousands of random points are sampled on each surface.
- **Sunflower seed disk:** the florets are placed on a golden-angle spiral, so the familiar interlocking spirals appear on their own rather than being drawn.
- **Colour and light:** each point is coloured by where it sits on the petal (base to tip, centre to edge, front or back) and shaded with a directional light, using a normal estimated from the surface. The lily adds dark freckles and golden nectar. The sunflower adds petal veins.
- **Hairs and threads:** short hairs along petal edges and faint threads between nearby points create the sketchy, line-drawn look.
- **Rendering:** all points and lines are uploaded once to GPU buffers. A vertex shader adds the wobble and applies the pointer rotation, and depth testing hides what is behind.
- **Deterministic:** a seeded random generator means every load builds the same scene. Change the seed `_s` at the top of a script for a new arrangement.

## Customise

- **Move or resize flowers:** edit the flower list inside `buildScene()`.
  - `dahlias.html`, `orchids.html` and `peonies.html` use a list called `FL` (orchids use a spray function instead).
  - `lily.html` uses `F`, where each entry sets position `c`, direction `a` and size `L`.
  - `sunflower.html` uses `F`, where each entry sets position `c`, direction `a`, disk radius `Rd`, petal length `L`, ray count `n` and floret count `nf`. The nodding flower is the separate `nod` entry.
- **Recolour:**
  - Dahlias: change the `STOPS` colour ramp.
  - Orchids: edit the `violet` and `golden` palettes in `buildScene()`.
  - Peonies: edit `blush`, `pink`, `rose` and `hot`.
  - Lily and sunflower: edit the colour table `C` near the top of the script.
- **Performance:** lower the point counts passed to `addPetal` (or the petal counts) on slower devices. The sunflower and lily are the heaviest scenes.
- **Pointer strength:** change the multipliers on `mouse.x` and `mouse.y` in the `frameLoop` or `loop` function. The values are `0.28` and `0.16` in the lily and sunflower, and `0.45` and `0.3` in the others.

## Browser notes

Each scene holds hundreds of thousands of points. If one feels slow on an older phone, reduce the point counts as described above.

## License

MIT. See `LICENSE`.
