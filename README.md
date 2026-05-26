# Thanos Sort

<div align="center">

**Perfectly balanced. As all things should be.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-→_thanos--sort-c49020?style=for-the-badge&labelColor=090806)](https://vishalr61.github.io/thanos-sort/)
[![Three.js](https://img.shields.io/badge/Three.js-0.160-049ef4?style=for-the-badge&logo=threedotjs&logoColor=white&labelColor=000)](https://threejs.org)
[![Vanilla JS](https://img.shields.io/badge/Vanilla_JS-ES_Modules-f7df1e?style=for-the-badge&logo=javascript&logoColor=black&labelColor=222)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)

*Snap your fingers. Half the universe disintegrates. The rest are "sorted" — because we said so.*

</div>

---

## What is this?

A 3D sorting visualizer built around the joke that Thanos's snap is O(log n) — but it grew real depth. Six Infinity Stones each change how the snap works. Four classical sorting algorithms animate in comparison. A procedural soundscape reacts to the population. Fifteen achievements are hidden in the logic. And every universe can be shared with a `?seed=` URL.

No framework. No bundler required. Just Three.js, Web Audio, and ~3 000 lines of vanilla JS.

---

## Highlights

| | |
|---|---|
| **3D globe** | Three.js scene with atmosphere shader, Fresnel rim glow, dust particles, and a 2 400-point procedural starfield |
| **6 worlds** | Switch between Earth (NASA photo), Vormir, Sakaar, Asgard, Titan, and Knowhere — each with procedural terrain |
| **6 Infinity Stones** | Each changes snap behaviour: undo, immortality, annihilation, replacement, manual selection |
| **4 sort algorithms** | Bubble, Quick, Merge, Bogosort — all as ES generator functions, animated step-by-step |
| **Race mode** | Run all three sane algorithms back-to-back with a winner card. Thanos wins anyway. |
| **Procedural audio** | Web Audio API only — crowd murmur that thins as population drops, tactile snap chord, end-game swell |
| **Seeded universes** | `?seed=abc123` in the URL reproduces the exact same starting population and snap outcomes |
| **15 achievements** | Unlocked through play, with toast notifications and a career stats dashboard |
| **Cinematic snap** | Flash burst + globe shake on every snap; end-game camera dolly to the last survivor |

---

## The "algorithm"

```
1. Look at your array.
2. SNAP — randomly delete half the elements.
3. Repeat until ≤ 1 element remains.
4. Done. Balanced.
```

| Complexity | Value |
|---|---|
| Time | O(log n) snaps, O(n) casualties |
| Space | O(n/2) — half the universe |
| Stability | Irrelevant |

---

## Six Infinity Stones

| Stone | Effect |
|---|---|
| 🔵 **Space** | Half disappear at random |
| 🟢 **Time** | Undo the last snap |
| 🟠 **Soul** | Sacrifice one to grant another immortality |
| 🟡 **Mind** | Manually select survivors; snap removes the rest |
| 🟣 **Power** | Total annihilation |
| 🔴 **Reality** | Half disappear, fresh identities replace them |

---

## Keyboard shortcuts

| Key | Action |
|---|---|
| `Space` | Snap / cancel sort |
| `R` | Reset universe |
| `1` – `6` | Select stone |
| `A` | Open algorithm picker |
| `I` | Import custom names |
| `P` | Toggle side panel |
| `K` / `?` | Keyboard cheat-sheet |
| `Esc` | Dismiss overlays |

---

## Run locally

### Vite (hot reload)
```bash
npm install
npm run dev        # http://localhost:3000
npm test           # 23 unit tests via Vitest
npm run build      # production build → dist/
```

### Static (no build step)
```bash
npx serve .        # importmap in index.html handles Three.js
```

The GitHub Pages deploy uses the static path — see `.github/workflows/deploy-pages.yml`.

---

## Architecture

The app is one orchestrator (`app.js`) wiring pure, independently-testable modules:

```
js/
├── app.js          — state, DOM wiring, event handlers (single source of mutation)
├── globe.js        — Three.js scene, atmosphere shader, dots, particles, starfield
├── worlds.js       — world catalog + procedural world generator
├── terrain.js      — canvas-based procedural surface & cloud textures
├── modes.js        — six stone modes as pure plan() functions (tested)
├── sorts.js        — Bubble/Quick/Merge/Bogo as generator functions (tested)
├── rng.js          — mulberry32 seedable PRNG — all randomness routes through here
├── chips.js        — panel pill view + animations
├── bars.js         — canvas bar visualizer
├── sound.js        — Web Audio: snap, murmur, chord (no audio files)
├── achievements.js — 15 achievements + toast UI
├── stats.js        — career stats (localStorage)
├── settings.js     — user preferences (localStorage)
├── history.js      — undo stack for Time Stone
├── counter.js      — animated number ticker + SVG sparkline
└── state.js        — central state proxy (scaffolded)
```

**Design constraints worth noting:**
- Two deploy modes (static importmap + Vite) must coexist — all Three.js addon imports use `three/addons/` to satisfy both
- All randomness flows through `rng.js` so `?seed=` URLs are fully deterministic
- `modes.js`, `sorts.js`, and `rng.js` are pure — the test suite relies on this boundary

---

## Tests

```bash
npm test
```

23 unit tests (Vitest) covering determinism in `rng.js`, sort correctness in `sorts.js`, and plan shapes in `modes.js`.

---

## Tech stack

- [Three.js](https://threejs.org) — 3D rendering, shaders, particles
- Web Audio API — all sound, procedurally generated
- Vanilla JS (ES Modules) — no framework
- Vite — dev server + optional build
- Vitest — unit tests
- CSS custom properties + `mix-blend-mode` — theming and nebula effect

---

*Because Thanos is inevitable. Snap responsibly.*
