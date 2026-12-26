# ✦ Starlight Vale

A tiny open-world browser game. On the eve of the Lantern Festival, five
stars have fallen across a quiet village valley. You are the fox-eared
traveller with the lantern — wander the valley, gather every fallen star,
and let the village shine again.

![Starlight Vale](https://img.shields.io/badge/play-in%20your%20browser-ffd95e)

## How to play

Open `index.html` in any modern desktop browser. That's it — no build step,
no dependencies, no server needed.

| Key | Action |
| --- | --- |
| **W A S D** / **Arrow keys** | Walk around the valley |
| **Shift** | Run |
| **R** | Restart the evening |

## The quest

Five glowing stars are hidden across the valley:

- 🌸 the south-west **flower field**
- 🏡 the **village green**, among the red-roofed cottages
- ⛰️ the **northern hill**, below the snowy ridge
- 🌊 the quiet **riverbank** — cross the wooden bridge to explore the east
- 🌲 the **eastern forest**, inside an old stone circle

Each star sends up a pillar of golden light, and the minimap in the corner
marks every star still waiting to be found. Collect all five to complete
the game.

## The valley

- A hand-painted world larger than the screen, with a camera that follows you
- Red-roofed cottages with glowing windows and chimney smoke
- A winding river with sandy banks, stepping stones and a plank bridge
- Pine and blossom forests, flower meadows, lantern-lit roads
- Fireflies, drifting river light and a soft dusk vignette
- A fox-eared traveller with a wagging tail, fluttering scarf and a
  flickering lantern

## Tech

Everything lives in a single `index.html`: HTML5 Canvas + vanilla
JavaScript, zero dependencies. The static valley is painted once to an
off-screen canvas for smooth performance; stars, smoke, fireflies and the
traveller are animated each frame.

## License

[MIT](LICENSE)
