# CLAUDE.md — Creature Ecosystem

## Project Overview

A self-contained HTML5 canvas creature ecosystem simulation. Users upload images, which are auto-classified by TensorFlow.js/COCO-SSD into creature types, then spawned into an animated world with terrain, sky, and water zones. Creatures exhibit flocking, predator-prey, curiosity, and zone-enforcement behaviors using boid-style steering.

**Single file:** `index.html` (~1,166 lines) — all HTML, CSS, and JavaScript in one file. No build system, no package manager, no transpilation step.

---

## Running the Project

Open `index.html` directly in a browser, or serve it via any static HTTP server:

```bash
# Python
python3 -m http.server 8080

# Node.js
npx serve .
```

No installation required. External dependencies (TensorFlow.js, COCO-SSD) are loaded from CDN at runtime.

---

## Architecture

### File Structure

```
creature-ecosystem/
├── index.html      # Entire application
└── CLAUDE.md       # This file
```

### Internal Module Layout (all in `index.html`)

| Section | Lines | Responsibility |
|---|---|---|
| `CONFIG` | 72–95 | All tunable numeric constants |
| `WORLD` | 97–181 | Terrain generation and world rendering |
| `COLOR_EXTRACTOR` | 186–218 | Extracts dominant colors from uploaded images |
| `CLASSIFIER` | 222–321 | COCO-SSD integration and label→type mapping |
| `TEMPLATES` | 325–676 | SVG creature definitions (15 types) |
| `Creature class` | 690–879 | Entity state machine, behavior, and rendering |
| Steering behaviors | 883–937 | Boid flocking math (`steerFlock`, `steerToward`, `steerAway`) |
| Game loop | 942–968 | `requestAnimationFrame` loop with delta-time capping |
| UI / event handlers | 972–1164 | Upload, spawn, drag, stats bubble, reset |

---

## Key Concepts

### Ecological Zones

Each creature belongs to one of three zones determined by its type:

| Zone | Creature Types | Constraint |
|---|---|---|
| `walker` | cat, dog, person, horse, bear, elephant, dinosaur, robot, generic-walker | Snapped to terrain surface |
| `floater` | bird, ghost, butterfly, bat, dragon, balloon, generic-floater | Stays above terrain |
| `swimmer` | fish, shark, whale, octopus, jellyfish, generic-swimmer | Stays below water surface |

Zone enforcement is applied every frame via `_applyZoneForce()`.

### Creature State Machine

States are defined in the `STATES` enum:

- `WANDERING` — default; random angle drift
- `FLOCKING` — same-type neighbors nearby; applies separation/alignment/cohesion
- `CURIOUS` — different-type creature nearby; approaches briefly, then lingers
- `FLEEING` — predator detected; high-speed escape
- `CHASING` — prey detected; pursuit
- `DRAGGING` — user is dragging the creature

Behavior priority in `_applyBehavior()`: **Flee > Chase > Flock > Curious > Wander**

### Predator-Prey Relationships (`PREDATOR_OF` map)

```
shark   → fish
whale   → fish
cat     → fish, bird
dinosaur→ person
bat     → butterfly
dragon  → person, horse
bear    → fish
```

### Creature Classification Pipeline

1. User drops/selects an image
2. `COLOR_EXTRACTOR.extractColors()` samples dominant colors using a 16³ color cube
3. `CLASSIFIER.classifyImage()` runs COCO-SSD object detection
4. Top detection label is mapped via `LABEL_MAP` → `KEYWORD_MAP` → regex fallback in `labelToType()`
5. User can override the label before spawning
6. `typeToZone()` assigns the creature to its ecological zone

### SVG Creature Templates

Each creature type has an SVG template in `TEMPLATES` using two extracted colors (`c1`, `c2`). Templates are cached as `<img>` elements via `getCreatureImage()`. The `darken()` utility creates shadow tones.

---

## CONFIG Constants

All gameplay tuning is in the `CONFIG` object at line 72. Key values:

```javascript
MAX_CREATURES: 30          // Hard cap on spawnable creatures
CREATURE_SIZE: 48          // Sprite size in pixels
SPEED_WANDER: 1.2          // px/frame at 60fps equivalent
SPEED_FLEE: 2.8            // Fastest speed (fleeing)
RADIUS_THREAT: 200         // px — predator/prey detection range
ZONE_FORCE: 0.08           // Zone restoration acceleration
CURIOUS_LINGER_MS: 2000    // ms creature stays curious before returning to wander
```

---

## Development Conventions

### Editing the Single File

- All changes go in `index.html`. Do not create separate `.js` or `.css` files unless restructuring is explicitly requested.
- Section boundaries are marked with `// ─────────────────────────────` comment lines.
- Keep the CONFIG object as the single source of truth for numeric constants — do not hardcode magic numbers elsewhere.

### Adding a New Creature Type

1. Add an SVG template function in `TEMPLATES` (follow the existing pattern — takes `c1`, `c2` color args)
2. Register the type in `LABEL_MAP` and/or `KEYWORD_MAP` in `CLASSIFIER`
3. Add the type to the correct zone array in `ZONE_MAP`
4. Optionally add predator-prey entries to `PREDATOR_OF` in the `Creature` class
5. The rendering, state machine, and spawning code will work automatically

### Adding a New Behavior State

1. Add the state to the `STATES` enum
2. Handle it in `_applyBehavior()` with appropriate priority
3. Add a visual indicator dot color in `draw()`
4. Add a display name in the stats bubble update logic in the UI section

### Canvas Rendering Notes

- Always save/restore context state (`ctx.save()` / `ctx.restore()`) around transforms
- Sprite flipping uses `ctx.scale(-1, 1)` — remember to translate before flipping
- Glow effects use `ctx.shadowBlur` / `ctx.shadowColor` — reset these after use to avoid bleed

### Performance

- `getCreatureImage()` caches SVG-to-image conversions — do not regenerate images on every frame
- Delta-time is capped at 50ms (`Math.min(dt, 50)`) to prevent physics explosions when the tab is hidden
- `URL.revokeObjectURL()` is called after image load to prevent memory leaks

---

## External Dependencies (CDN)

| Library | Version | Purpose |
|---|---|---|
| `@tensorflow/tfjs` | 4.22.0 | ML runtime |
| `@tensorflow-models/coco-ssd` | 2.2.3 | Object detection (80 classes) |

Both are loaded from `cdn.jsdelivr.net`. The classifier is loaded lazily on first image upload.

**Taint guard:** If an uploaded image causes a canvas taint (cross-origin), color extraction is skipped and a fallback gray palette is used.

---

## No Build / No Tests

This project has no:
- Build step (no webpack, Vite, Rollup, etc.)
- Test suite (no Jest, Vitest, Playwright, etc.)
- Linter/formatter config
- CI/CD pipeline

Testing is manual and visual. When making changes, open `index.html` in a browser and verify behavior directly.
