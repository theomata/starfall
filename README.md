# Starfall

**Starfall** is a single-player, top-down asteroid-survival arcade game built with the WebGL 2 API. Pilot a small ship through an endless asteroid belt, break rocks into smaller fragments, and survive as the waves become more crowded and dangerous. It was created as an individual WebGL game project for **Lab 3 – Game Using WebGL**.

## Play the game

No install, build step, package manager, or external library is required.

1. Clone or download this repository.
2. Open `index.html` in a modern browser with WebGL 2 enabled.
3. Select **Launch mission**.

If your browser restricts WebGL when opening local files, serve the project folder from a local HTTP server instead. For example, if Python is installed:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. The server is only needed to serve the static files; the game itself uses no network resources.

## Controls

| Input | Action |
| --- | --- |
| `W`, `A`, `S`, `D` or arrow keys | Move the ship |
| Mouse | Aim the ship |
| Hold left mouse button or `Space` | Fire |
| `P` | Pause or resume |
| `Enter` | Launch or resume from the overlay |
| Difficulty selector | Choose Easy, Normal, or Hard before starting or restarting |

On touch-enabled devices, dragging controls the aim. Movement and firing are designed primarily for keyboard and mouse.

## Objective and rules

- Destroy asteroids with your shots and earn points. Large rocks are worth 20 points, medium fragments 50, and the smallest fragments 100.
- Each destroyed large or medium asteroid splits into two smaller pieces.
- Destroyed asteroids have a difficulty-dependent chance to drop a floating power-up cache. Up to three caches can be on screen at once; each expires after 12 seconds.
- Shoot a cache five times to break it and activate its boost; touching it does not collect it. The cache artwork changes after each hit.
- Weapon boosts can be active together for 10 seconds each; opening another cache adds that effect instead of replacing the others. Reopening the same boost adds another 10 seconds. **Fast Shots** travel faster, **Laser Bolts** are fast glowing projectiles, and **Triple Shot** fires a three-projectile spread, so combining Laser Bolts and Triple Shot fires three laser bolts in different directions.
- **Extra Life** immediately adds one life. **Shield** lasts 10 seconds or until it blocks an asteroid collision; a blocked asteroid breaks as if shot, and the ship is briefly protected from fragments. Collecting another shield adds a charge and 10 seconds.
- Choose a difficulty before launching. **Easy** starts with four lives, five asteroids per wave, 0.9× speed, and a 24% cache drop chance. **Normal** starts with three lives, eight asteroids per wave, 1.2× speed, and an 18% drop chance. **Hard** starts with two lives, 12 asteroids per wave, 1.5× speed, and a 12% drop chance.
- Each wave adds one asteroid on Easy, two on Normal, and three on Hard, up to 12, 20, or 28 starting asteroids respectively. New asteroids arrive one at a time from beyond the screen edges—every 0.7 seconds on Easy, 0.45 seconds on Normal, and 0.28 seconds on Hard—and drift generally toward the ship.
- Without an active shield, a collision costs one life and briefly makes the ship invulnerable. Losing all lives ends the run.
- Best scores are saved separately for each difficulty in the browser's `localStorage` on the current device and browser.

## Implementation

The game is implemented in `index.html` with plain JavaScript, HTML, CSS, and **WebGL 2**; it has no framework or third-party dependencies.

- Custom WebGL 2 shaders render both colored geometry and textured sprites. Local PNG and SVG textures are loaded with linear filtering and alpha blending.
- The galaxy background is cropped to fill the viewport without stretching. The ship and asteroids use centered, rotating sprites; the alien artwork appears on the launch and pause overlays.
- Power-up caches use the matching SVG for their current hit stage; the HUD lists all active boosts and their timers.
- If an asset cannot load, an on-screen error identifies the failed file and the game uses its procedural graphics as a fallback where available.
- Circles, polygons, line segments, fallback stars, bullets, and particle effects are triangulated into a dynamic vertex buffer and drawn with `gl.TRIANGLES`.
- Canvas resolution follows the viewport and is capped at a device-pixel ratio of 2 for crisp rendering without excessive buffer size.
- The animation loop uses `requestAnimationFrame` with a capped delta time. Movement, asteroid rotation, firing, cache hit counts and boost timers, collisions, wave progression, and particles are updated in JavaScript.
- The simulation uses simple circular collision bounds, screen-edge wrapping for the ship, gradual off-screen asteroid spawns aimed toward the player, off-screen bullet cleanup, ship acceleration and drag, and split-on-destruction asteroid behavior.
- The HUD and start, pause, and game-over overlays are regular accessible HTML elements layered over the WebGL canvas.
- Difficulty-specific high scores are stored locally; the existing `starfall-best` score is retained as the Normal-mode legacy score.

## Browser requirements

A browser and graphics driver supporting **WebGL 2** are required. The game shows an explanation in its launch screen if WebGL 2 cannot be initialized. A keyboard and mouse are recommended.

## Project files

```text
.
├── assets/
│   ├── alien.png                 # Overlay illustration
│   ├── asteroid-large.png        # Large asteroid sprite
│   ├── asteroid-medium.png       # Medium asteroid sprite
│   ├── asteroid-small.png        # Small asteroid sprite
│   ├── boost-cache-hit-0.svg     # Undamaged power-up cache
│   ├── boost-cache-hit-1.svg     # Cache after one hit
│   ├── boost-cache-hit-2.svg     # Cache after two hits
│   ├── boost-cache-hit-3.svg     # Cache after three hits
│   ├── boost-cache-hit-4.svg     # Cache after four hits
│   ├── galaxy-background.png     # Space background
│   ├── icon-extra-life.svg       # Extra Life boost icon
│   ├── icon-fast-shots.svg       # Fast Shots boost icon
│   ├── icon-laser-bolts.svg      # Laser Bolts boost icon
│   ├── icon-shield.svg           # Shield boost icon
│   ├── icon-triple-shot.svg      # Triple Shot boost icon
│   └── ship.png                  # Player ship sprite
├── index.html                    # Game, WebGL shaders, styles, and interface
└── README.md                     # Game documentation
```

## Publishing and submission

To submit the project, create a **public** repository on GitHub, push these files, and submit that repository's URL on MOLE. For example:

```sh
git init
git add index.html README.md assets/
git commit -m "Create Starfall WebGL game"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/starfall.git
git push -u origin main
```
