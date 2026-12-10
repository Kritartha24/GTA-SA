# 🌴 San Andreas — Web Edition

A two-part, browser-based fan homage to *Grand Theft Auto: San Andreas*, built entirely with **Three.js** in plain HTML files. No build step, no `npm install`, no server — just open the files and play.

This repo contains **two standalone games** that share a universe:

| File | What it is | Length | Vibe |
|---|---|---|---|
| **`GTA-SA.html`** | A full open-world sandbox — procedurally generated city, drivable cars, hostile gangs, a police wanted system, and a 4-mission story arc | 20–40 min | Chaotic, systemic, replayable |
| **`FirstMission.html`** | A short cinematic first-person scene — CJ returns home, picks up his mother's photo, and meets Big Smoke | 2–3 min | Quiet, scripted, atmospheric |

Play them in either order. They don't share save data or require each other to run.

---

## 📑 Table of Contents

- [Quick Start](#-quick-start)
- [The Two Games](#-the-two-games)
  - [GTA-SA.html — Open-World Sandbox](#1️⃣-gta-sahtml--open-world-sandbox)
  - [FirstMission.html — Cinematic Scene](#2️⃣-firstmissionhtml--cinematic-scene)
- [Controls](#-controls)
- [How It Works](#-how-it-works)
- [Project Layout](#-project-layout)
- [Customization](#-customization)
- [Troubleshooting](#-troubleshooting)
- [Technical Notes](#-technical-notes)
- [Legal & Credits](#-legal--credits)

---

## 🚀 Quick Start

1. **Clone or download** the repo — you only need two files:
   ```
   GTA-SA.html
   FirstMission.html
   ```
2. **Open either one** by double-clicking, or drag it into a modern browser.
3. **Click the on-screen button** (START GAME / CLICK TO PLAY) — this grants pointer lock for mouse look.
4. **Play.**

No local server. No dependencies to install. Three.js is fetched from a CDN via an [import map](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script/type/importmap).

> ⚠️ **Internet required on first load** — both games fetch `three@0.160.0` from a CDN, and `FirstMission.html` also loads a YouTube voice clip. Once your browser caches Three.js, subsequent loads are near-instant.

### Recommended browsers

| Browser | GTA-SA | FirstMission |
|---|---|---|
| Chrome / Edge (desktop) | ✅ Best | ✅ Best |
| Firefox (desktop) | ✅ Works | ✅ Works |
| Safari (macOS) | ✅ Works | ⚠️ May drop frames in shadows |
| Mobile / touch | ❌ Not supported | ❌ Not supported |

Both games require **keyboard + mouse**. Pointer lock is used for camera control in both.

---

## 🎮 The Two Games

### 1️⃣ `GTA-SA.html` — Open-World Sandbox

A top-down-inspired, third-person open-world sandbox with a hand-built city, drivable vehicles, wandering NPCs, hostile Ballas gang members, a police pursuit system, and a four-mission campaign that ends with you reclaiming Grove Street.

#### ✨ Features

- 🏙️ **Procedurally generated city** — 9×9 blocks with sidewalks, roads, rooftop units, and a central park plaza
- 🚗 **Drivable vehicles** — enter/exit with `F`, carjack with `G`, physics-based steering and speed
- 🚶 **Living streets** — pedestrians wander and flee from gunfire; Ballas gang members hunt you
- 👮 **Police wanted system** — 1–5 stars, cops spawn and pursue, stars decay over time
- 🔫 **Raycast shooting** — hitscan gunplay with tracers, sparks, and player damage
- ❤️ **Health & armor** — regenerate after 8 s of no damage
- 💰 **Money & rewards** — kill peds for cash, complete missions for bigger payouts
- 🧭 **Live minimap** — rotating green arrow, buildings, cars, NPCs, mission marker
- 🎯 **4-mission story** — *Home Coming*, *Drive By*, *Cleaning House*, *The Big One*
- 💬 **Dialog & banner system** — story beats pop up as you play
- 🕶️ **Third-person over-the-shoulder camera** with collision so it never clips into walls

#### 🎯 Mission Walkthrough

The story auto-starts after **START GAME**. Each mission begins after a short delay.

| # | Mission | Reward | How to complete |
|---|---|---|---|
| 1 | **Home Coming** | $200 | Talk to Sweet at `(35, 35)`, then return to the Grove Street block at `(-35, -35)` |
| 2 | **Drive By** | $500 | Get in the red car, drive to Ballas turf `(105, 105)`, kill all 4 Ballas |
| 3 | **Cleaning House** | $800 | Head to the stash house `(-105, -105)`, eliminate all 5 dealers |
| 4 | **The Big One** | $2,000 | Meet at `(175, -175)`, kill the **Ballas Boss** (250 HP) and his 4 guards |

> 🎁 Total payout: **$3,500** across the campaign — plus whatever you make on the streets.

---

### 2️⃣ `FirstMission.html` — Cinematic Scene

A short, cinematic first-person recreation of the opening beat of *GTA: San Andreas* — the moment CJ returns to his mother's house on Grove Street. Built with **Three.js** and delivered as a single HTML file. Includes 3D positional audio, procedural sound effects, and a YouTube-hosted voice line.

#### ✨ Features

- 🏠 **Detailed interior** — modeled living room + kitchen with couch, coffee table, TV, and counter
- 💡 **Cinematic lighting** — warm ceiling point light with soft shadows, blue TV glow, kitchen spill light
- 🖼️ **Interactive photograph** — glowing, bobbing, with a pulsating ring to draw your eye
- 🧍 **Big Smoke** — a chunky low-poly character that appears with a bat and lowers it when he recognizes you
- 🎙️ **YouTube voice line** — the actual *"Aaaaw, my dawg, what's up?"* clip plays through an embedded YouTube iframe
- 🔊 **Procedural sound effects** — Web Audio API generates footsteps, pickup chimes, bat whooshes, and a mission-passed fanfare. No audio files shipped.
- 🌫️ **Ambient drone** — a subtle two-oscillator hum (A with slight detune) plays quietly throughout
- 🎥 **Pointer-lock first-person controls** — mouse look + WASD, with wall and furniture collision
- 🔁 **Replayable** — press `R` after completing the scene to start over

#### 🎬 Scene Flow

```
EXPLORE      →  Walk around the apartment; the photo glows on the floor
   │ [E] near photo
PICKED       →  Camera dips; chime plays; memory dialog
   │ 3.2 s
SMOKE        →  Big Smoke appears with raised bat; bat-swing sound
   │ [E]
RECOGNIZED   →  YouTube voice line; bat lowers; "Aaaaw, my dawg…"
   │ 5 s
COMPLETE     →  Fanfare; Mission Passed screen; press R to replay
```

#### 🔊 Audio Architecture

Every sound in this game is generated at runtime — no `.mp3` or `.wav` files are shipped:

| Sound | How it's made |
|---|---|
| **Pickup chime** | C5 → E5 → G5 → C6 arpeggio using `OscillatorNode` sines |
| **Footstep** | 80 ms white-noise burst, low-pass at 400 Hz |
| **Bat swing** | 250 ms high-pass noise + a falling triangle sweep at 80 Hz |
| **Bat drop** | Low-pass noise thump + a descending sine sweep |
| **Mission passed** | C-E-G-C-E triangle arpeggio + a high C |
| **UI click** | Short 880 Hz square blip |
| **Ambient hum** | Two sines at 55 Hz and 55.5 Hz (slight detune = shimmer) |
| **Big Smoke voice** | YouTube iframe seeks to **3:15** (video `OpTizzox2Qo`) and plays 7 seconds |

Browsers block audio until a user gesture. The game handles this by calling `ensureAudioResumed()` on the START button, and by muting → seeking → playing → unmuting the YouTube player after 300 ms (a workaround that passes Chrome, Edge, and Firefox autoplay policies).

---

## 🎮 Controls

### `GTA-SA.html`

| Key | Action |
|---|---|
| **W A S D** | Move |
| **Mouse** | Look around |
| **Left Click** | Shoot |
| **Shift** | Sprint |
| **Space** | Jump |
| **F** | Enter / exit nearest vehicle |
| **G** | Carjack nearest vehicle |
| **Esc** | Release pointer → pause |
| **W / S** *(in car)* | Accelerate / brake & reverse |
| **A / D** *(in car)* | Steer |

### `FirstMission.html`

| Key | Action |
|---|---|
| **W A S D** | Move (walking speed) |
| **Mouse** | Look |
| **E** | Interact (pick up photo, talk to Big Smoke) |
| **R** | Replay (only after mission complete) |
| **Esc** | Release pointer → pause menu |

> 💡 Both games use **pointer lock** for mouse look. If the mouse cursor reappears, click the canvas to re-acquire it.

---

## 🧠 How It Works

Both games are single-file Three.js apps that rely on the same core techniques. Here's how each system is built.

### Shared foundations

| System | Implementation |
|---|---|
| **Three.js version** | `0.160.0`, loaded via `<script type="importmap">` |
| **Rendering** | WebGL via `WebGLRenderer`, antialiased, capped pixel ratio |
| **Pointer lock** | Native API (`GTA-SA`) or `PointerLockControls` addon (`FirstMission`) |
| **Scene graph** | Everything is a `THREE.Group` of primitive meshes — no external models |

### `GTA-SA.html` systems

| System | How it works |
|---|---|
| **City** | Loops a 9×9 grid of blocks; each block has 4–8 randomly sized building meshes with a canvas-generated window texture. AABB colliders are stored in `colliders[]`. |
| **Collision** | `resolveCollisions(pos, radius)` pushes circles out of building AABBs. Used by the player, NPCs, and vehicles. |
| **Player** | `THREE.Vector3` position + yaw, walk phase animation driven by sine. Camera orbits at 6.8 units on foot, 11.5 in a vehicle. |
| **Shooting** | `Raycaster` from the camera center. Hits on actors apply damage; hits on anything else just spawn sparks. |
| **NPCs** | Every actor is an object with `type`, `pos`, `health`, `alive`, `speed`, `dir`. Peds wander; enemies/cops chase and shoot when in LOS. |
| **Police** | Killing a cop adds 2 wanted stars. `updatePolice()` spawns cops around the player up to `wanted × 2`. |
| **Missions** | Each mission has an array of `steps`. A step completes either by proximity (`pos`, `radius`) or a custom `done()` function (e.g., all targets dead). `onEnter()` fires side effects (dialog, spawning enemies). |
| **Minimap** | A 200×200 canvas. Every frame redraws buildings, cars, NPCs, marker, and the player arrow relative to the player's position. |

### `FirstMission.html` systems

| System | How it works |
|---|---|
| **Controls** | `PointerLockControls` from Three.js addons. Locks on START, releases on Esc. |
| **Movement** | Camera moves in world-space along its forward/right vectors. Collision checked against hand-authored AABBs (`colliders[]`) plus outer wall bounds. |
| **Collision** | `canMoveTo(x, z)` returns false if you'd end up inside a furniture AABB (with a 0.35 radius buffer) or outside ±4.6 m bounds. |
| **Interactions** | `handleInteract()` dispatches on `state.phase`: `explore` checks distance to the photo, `smoke` triggers recognition. |
| **Camera bob** | Camera Y lerps between `1.7` (standing) and `1.05` (kneeling) via `state.cameraY` — no separate rig needed. |
| **Big Smoke** | Built as a grouped scene graph with a separate pivot (`bigSmokeBatArm`) so the bat can rotate independently. Idle sway is a tiny sine on `position.y`. |
| **YouTube API** | `window.onYouTubeIframeAPIReady` builds the hidden iframe. If the user requests audio before the player is ready, `pendingYouTubePlay` defers it. |
| **Audio context** | All procedural sounds route through `THREE.AudioListener.context` — the same `AudioContext` used by Three.js — so there's no duplication. |

---

## 📁 Project Layout

```
your-project/
├── GTA-SA.html          ← open-world sandbox (single file)
├── FirstMission.html    ← cinematic scene (single file)
└── README.md            ← this file
```

Everything — styles, geometry, textures, dialog, mission data — lives inside the two HTML files. No assets folder, no `node_modules`, no build output.

Both games are **fully self-contained** and can be moved or renamed independently. Drop either into any folder and it works.

---

## 🛠️ Customization

### `GTA-SA.html`

**Change the city size** — the grid constant near the top of the module:
```js
const BLOCK = 52, ROAD = 18, STEP = BLOCK + ROAD, GRID = 4;
//                                                       ↑
// Change 4 → 6 for a 13×13 grid (bigger city, slower load)
```

**Make vehicles faster:**
```js
v.speed = clamp(v.speed, -15, 42);
//                          ↑ max forward speed (42 m/s ≈ 150 km/h)
```

**Add a mission** — push a new object into `MISSIONS`:
```js
MISSIONS.push({
  name: 'My New Mission',
  reward: 1000,
  steps: [
    { text: 'Go to the marker', pos: { x: 0, z: 0 }, radius: 6 },
    { text: 'Kill the target',
      onEnter: () => { mission.state.targets = [spawnEnemy(0, 0)]; },
      done: () => mission.state.targets.every(e => !e.alive)
    }
  ]
});
```

**More pedestrians** — the loop that populates the streets:
```js
for (let i = 0; i < 26; i++) { // ← increase to 60, 100, etc.
```

**Disable health regen** — remove the `if (gameTime - player.lastDamage > 8 …)` block in `updatePlayer()`.

### `FirstMission.html`

**Change the voice line** — replace the YouTube video and timestamp in the player config:
```js
videoId: 'OpTizzox2Qo',
start: 395, end: 402,
```
> ⚠️ Some videos block iframe embedding. If the console shows error `150` or `101`, the uploader disabled embeds — pick a different video.

**Rewrite the dialog** — edit strings passed to `showDialogue(...)`:
```js
showDialogue('Big Smoke: <b>"Your line here"</b>');
```
HTML is supported (`<b>`, `<i>`, `<br>`).

**Adjust movement speed:**
```js
const SPEED = 3.8;
//            ↑ 5.0 faster, 2.5 slower/more cinematic
```

**Change the ambient drone:**
```js
ambientOsc.frequency.value  = 55;   // Low A
ambientOsc2.frequency.value = 55.5; // ← detune amount
```
Smaller gap (`55.1`) = slower beat frequency; larger (`57`) = more dissonant.

**Add a new sound effect:**
```js
function sfxMySound() {
  playTone(440, 0.2, 'triangle', 0.2);    // A4 blip
  playNoise(0.1, 0.15, 800, 'highpass');  // noise layer
}
```

**Change the pickup radius:**
```js
if (Math.sqrt(dx * dx + dz * dz) < 2.0) {
//                                 ↑ increase to 3.0 for a forgiving pickup
```

---

## 🧯 Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| **Black screen on load** | Three.js CDN fetch failed | Open DevTools (F12) → Console. Check your network / ad-blocker. |
| **Mouse doesn't look around** | Pointer lock lost | Click the canvas. If paused, click RESUME / PLAY. |
| **No sound** *(FirstMission)* | Audio context suspended | Click the page once after pressing PLAY. Check the "🔊 Audio Active" indicator. |
| **Big Smoke is silent** *(FirstMission)* | YouTube video has embeds disabled | Try a different `videoId`. Some copyright holders disable embedding. |
| **Huge lag / low FPS** *(GTA-SA)* | Too many tabs / integrated GPU | Lower the pixel ratio: `renderer.setPixelRatio(Math.min(devicePixelRatio, 1.75))` → change `1.75` to `1`. |
| **Frame drops in Safari** *(FirstMission)* | Shadow maps are expensive | Set `renderer.shadowMap.enabled = false`. |
| **Can't enter vehicles** *(GTA-SA)* | Out of range | You must be within 4.5 units. Try `G` — the carjack range is 5.0. |
| **"Press R to replay" does nothing** *(FirstMission)* | Pointer not locked | Click the canvas first. |
| **Can't walk through a doorway** *(FirstMission)* | Furniture AABB is wider than the visual | Check the `colliders` array — adjust the offending box. |
| **WASD doesn't move** | Window not focused or pointer unlocked | Click the canvas. |

---

## 🔬 Technical Notes

| | `GTA-SA.html` | `FirstMission.html` |
|---|---|---|
| **Three.js** | `0.160.0` via jsDelivr | `0.160.0` via unpkg |
| **Addons** | None | `PointerLockControls` |
| **Lighting** | Hemisphere + directional (sun) | Ambient + 3 point lights (with shadows) |
| **Textures** | Runtime `CanvasTexture` | None (all flat colors) |
| **Shadows** | Disabled (performance) | PCF soft shadows on ceiling light |
| **Approx scene** | ~200 buildings + ~40 NPCs + ~10 cars | 1 room + 1 character |
| **Frame budget** | 60 FPS on any dGPU, 30–60 on iGPU | 60 FPS on anything |

Both games:

- Use **`<script type="importmap">`** so `import * as THREE from 'three'` works without a bundler.
- Build **every mesh at runtime** — no `.glb`, `.gltf`, or `.obj` files.
- Are **plain HTML** — no transpilation, no framework, no build step.
- Work **fully offline** after first load (Three.js cached).

---

## 📜 Legal & Credits

**Fan-made homage.** Not affiliated with, endorsed by, or sponsored by Rockstar Games or Take-Two Interactive. All character and place names are used as parody / tribute for a non-commercial project. Do not distribute commercially.

The voice clip in `FirstMission.html` is **streamed from YouTube** — this project does not redistribute any audio files. All rights belong to the original uploader.

**Built with:**
- [Three.js](https://threejs.org) — MIT license
- [PointerLockControls](https://threejs.org/examples/#misc_controls_pointerlock) — Three.js examples
- [YouTube IFrame Player API](https://developers.google.com/youtube/iframe_api_reference)

**Inspired by:**
- *Grand Theft Auto: San Andreas* — Rockstar North (2004)

---

## 🙏 A Note on the Source Material

Both games are love letters, not clones. `GTA-SA.html` exists to answer the question *"what does Grove Street feel like if you strip it down to systems?"* — a city you can drive through, gangs that react to you, a wanted system that escalates. `FirstMission.html` answers the opposite question — *"what does one moment feel like if you strip away everything but mood?"*

Play them back to back if you want the full arc: start with the quiet room, then step out into the streets.

🌴 *"Ah shit, here we go again."*