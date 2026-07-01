# OmniVerse — Living City Simulation

A single-file HTML5/Canvas city simulation that runs on desktop and mobile.
Open `index.html` from any static web server (sprites load from `assets/`, so
`file://` falls back to procedural stand-ins):

```
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Features

- **Procedural city generation** — irregular road lattice with carved-out
  segments, flood-filled blocks assigned to downtown / residential /
  industrial / park districts, organic tree clusters, plazas.
- **Autonomous citizens (Omni Architecture R0–R9)** — up to 400 agents with
  A* pathfinding over the tile grid: they sleep at home at night (R1),
  commute to work (R2), socialize on plazas (R4), visit parks (R5), wander
  sidewalks (R6), and treat roads as high-cost so they cross in short
  perpendicular hops (R7). Tap a citizen to inspect their active rule and
  see their path.
- **City building & budget** — place House ($500), Office ($1200),
  Factory ($2000), or Park ($800). Houses add citizens, offices/factories
  hire them, parks raise happiness and absorb pollution. Taxes tick in
  hourly.
- **Live stats HUD** — budget, population, happiness, safety, grain,
  pollution, clock, pause and ×3 speed.
- **Day/night cycle** — dusk/dawn crossfade between day and night sprite
  sets, per-building window lights re-randomized each evening, vehicle
  headlights, ambient tint.
- **Traffic** — vehicles drive the road network in right-hand lanes.

## Controls

| Action | Desktop | Mobile |
|---|---|---|
| Pan | WASD / arrows, or drag | one-finger drag |
| Zoom | mouse wheel | pinch |
| Place building | select tool, click | select tool, tap |
| Inspect citizen | click (PAN tool) | tap (PAN tool) |
| Menu | Esc or ☰ | ☰ |

## Performance

Static geometry (ground, roads, buildings, trees) renders into cached
32×32-tile chunk canvases (separate day/night variants) so per-frame work is
just blitting chunks plus drawing agents and vehicles; A* requests are
staggered a few per frame. Holds 60 FPS with a 128×128 map and 400 agents.

## Assets

`assets/` holds the repository's pixel-art sprites: House / Apartment / Job
buildings (day/night × lights on/off) and asphalt road tiles. Straight road
segments use `AsphaltLinear` / `AsphaltParralel`; junctions, trees, citizens,
vehicles, and factories are generated at boot as pixel bitmaps matched to the
same palette.
