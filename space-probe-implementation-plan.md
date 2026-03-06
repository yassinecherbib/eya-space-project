# 🚀 Space Probe Survival Simulator — Full Implementation Plan

> **One file. No installs. Open in browser → works. Share via GitHub Pages → anyone clicks the link and it runs.**

---

## Project Philosophy

A single `index.html` file containing all HTML, CSS, and JavaScript. No terminal, no npm, no build tools. A non-technical person can deploy it to GitHub Pages in under 5 minutes and share a link with anyone in the world.

---

## Tech Stack (Zero Dependencies to Install)

| Layer | Technology | Why |
|---|---|---|
| **Core Language** | Vanilla JavaScript (ES6+) | No build tools, runs anywhere |
| **Rendering** | HTML5 Canvas API | Built into every browser — handles zoom, shake, particles |
| **Styling** | CSS3 (embedded in HTML) | Single file, no external CSS needed |
| **Audio** | Web Audio API | Built into every browser — generates sound mathematically |
| **Font** | Google Fonts CDN (`Orbitron`) | One `<link>` tag, sci-fi aesthetic |
| **Deployment** | GitHub Pages | Free, instant, shareable link |

**Zero npm. Zero installs. One file.**

---

## File Structure

```
space-probe/
├── index.html        ← THE ENTIRE APP (HTML + CSS + JS in one file)
└── README.md         ← GitHub Pages setup instructions for non-technical users
```

---

## Architecture Overview

```
index.html
├── <style>               CSS — HUD panels, overlay styles, animations
├── <canvas id="space">   The entire simulation renders here
└── <script>
    ├── STATE MODULE        Tracks where the user "is" at any moment
    ├── OBJECTS DATABASE    All 5 celestial objects + their physics data
    ├── ZOOM ENGINE         Logarithmic zoom logic (1 → 10²³)
    ├── PHYSICS ENGINE      Time dilation, spaghettification, tidal forces
    ├── RENDER ENGINE       Canvas drawing: stars, objects, effects
    ├── EFFECTS ENGINE      Camera shake, glitch, distortion, color aberration
    ├── AUDIO ENGINE        Web Audio hums, static, alarm tones
    ├── HUD MODULE          3 live data counters overlaid on canvas
    └── INPUT MODULE        Button clicks, object selection, Return Home
```

---

## Module-by-Module Breakdown

---

### Module 1 — STATE MODULE

Tracks everything about the current simulation moment. All other modules read from and write to this single object.

```javascript
state = {
  phase: "EARTH" | "TRANSIT" | "APPROACH" | "OBJECT_VIEW" | "DESTRUCTION",
  zoomLevel:         1,             // scales from 1 to 10^23
  zoomExponent:      0,             // log10 of zoomLevel — the value that increments
  distanceToTarget:  0,             // in light-years, counts down to 0
  targetObject:      null,          // pointer to selected object in OBJECTS database
  probe: {
    health:          100,           // 0–100%, drops near high-gravity objects
    alive:           true
  },
  yearsElapsed:      0,             // total light-years traveled
  yourTime:          0,             // seconds (probe clock)
  earthTime:         0,             // seconds (earth clock — dilated)
  shakeIntensity:    0,             // current shake strength
  glitchLevel:       0              // 0–10, drives glitch overlay opacity
}
```

**State transitions** fire when distance thresholds are crossed — no complex event system needed, just `if` checks inside the animation loop.

---

### Module 2 — OBJECTS DATABASE

A plain JavaScript array. Each entry contains every piece of data that the Physics Engine, Render Engine, and HUD need. Adding a new object = adding one entry to this array.

```javascript
const OBJECTS = [
  {
    id:                    "black_hole",
    name:                  "Supermassive Black Hole (M87*)",
    subtitle:              "53.5 Million Light-Years Away",
    distanceLY:            53_500_000,
    schwarzschildRadius:   590,             // Astronomical Units
    tidalForceMultiplier:  10,              // multiplier for health drain rate
    glitchIntensity:       0,              // 0 = no glitch
    shakeIntensity:        10,             // max shake pixels
    glowColor:             "#ff6600",
    ringColor:             "#ffaa00",
    funFact:               "6.5 billion solar masses. Nothing — not even light — escapes past 590 AU.",
    chapterRef:            "Chapter 2 — Extreme Objects",
    dangerZoneAU:          2000            // health starts dropping inside this radius
  },
  {
    id:                    "magnetar",
    name:                  "Magnetar (SGR 1806-20)",
    subtitle:              "50,000 Light-Years Away",
    distanceLY:            50_000,
    schwarzschildRadius:   0,
    tidalForceMultiplier:  4,
    glitchIntensity:       8,              // heavy glitch — magnetic interference
    shakeIntensity:        6,
    glowColor:             "#00ffff",
    ringColor:             "#0088ff",
    funFact:               "A magnetic field 1,000 trillion times stronger than Earth's. Your electronics fail at 1,000 km.",
    chapterRef:            "Chapter 2 — Neutron Stars",
    dangerZoneAU:          0.005
  },
  {
    id:                    "cme",
    name:                  "Coronal Mass Ejection",
    subtitle:              "Our Own Sun — 8 Light-Minutes Away",
    distanceLY:            0.0000152,
    schwarzschildRadius:   0,
    tidalForceMultiplier:  2,
    glitchIntensity:       10,             // maximum static / screen burn
    shakeIntensity:        7,
    glowColor:             "#ffff00",
    ringColor:             "#ff4400",
    funFact:               "600 million tons of hydrogen plasma ejected at 3 million km/h. It fried Earth's satellites in 1989.",
    chapterRef:            "Chapter 2 — Solar Activity",
    dangerZoneAU:          5
  },
  {
    id:                    "pillars",
    name:                  "Pillars of Creation",
    subtitle:              "6,500 Light-Years Away",
    distanceLY:            6_500,
    schwarzschildRadius:   0,
    tidalForceMultiplier:  0,             // no danger — awe only
    glitchIntensity:       0,
    shakeIntensity:        0,
    glowColor:             "#aa44ff",
    ringColor:             "#ff88ff",
    lightDelayYears:       6_500,         // "you're seeing light from 6,500 years ago"
    funFact:               "The light you are seeing right now left these pillars 6,500 years ago — before the pyramids were built. The pillars may no longer exist.",
    chapterRef:            "Chapter 3 — The Telescope Era",
    dangerZoneAU:          0              // no danger zone
  },
  {
    id:                    "great_attractor",
    name:                  "The Great Attractor",
    subtitle:              "250 Million Light-Years Away",
    distanceLY:            250_000_000,
    schwarzschildRadius:   0,
    tidalForceMultiplier:  7,
    glitchIntensity:       2,
    shakeIntensity:        5,
    galaxiesPulled:        2_000_000_000_000,
    glowColor:             "#ffffff",
    ringColor:             "#8888ff",
    funFact:               "An unseen mass pulling 2 trillion galaxies — including ours — toward it at 600 km/s. We can't see it directly because the Milky Way is in the way.",
    chapterRef:            "Chapter 2 — Large Scale Structure",
    dangerZoneAU:          500
  }
]
```

---

### Module 3 — ZOOM ENGINE

**The core mechanic.** Space is billions of light-years wide — a linear zoom would take forever. This engine uses logarithmic scaling so the user travels from Earth to any object in ~5 seconds.

#### How Logarithmic Zoom Works

```
Linear zoom:   1, 2, 3, 4, 5 ...               (useless for space)
Log zoom:      1, 10, 100, 1,000, 10,000 ...    (covers universe in seconds)
```

The engine increments `zoomExponent` by a fixed step each frame. The actual zoom is `10 ^ zoomExponent`.

#### Key Calculations

```javascript
// Each animation frame during TRANSIT:
state.zoomExponent += ZOOM_SPEED;                           // e.g. 0.05 per frame
state.zoomLevel = Math.pow(10, state.zoomExponent);

// Distance remaining (light-years):
const maxExponent = Math.log10(state.targetObject.distanceLY);
const progress = state.zoomExponent / maxExponent;          // 0.0 → 1.0
state.distanceToTarget = state.targetObject.distanceLY * (1 - progress);

// Years elapsed counter:
state.yearsElapsed = state.targetObject.distanceLY * progress;
```

#### Phase Thresholds (triggers state changes)

```javascript
if (state.distanceToTarget < 1000)          enterApproach();
if (state.distanceToTarget < dangerZoneAU)  beginSpaghettification();
if (state.distanceToTarget <= 0)            triggerDestruction();
```

---

### Module 4 — PHYSICS ENGINE

Three self-contained functions. Each takes simple inputs and returns a value that feeds the HUD.

#### A. Time Dilation (Schwarzschild Metric, simplified)

```javascript
function getTimeDilation(distanceAU, schwarzschildRadiusAU) {
  if (schwarzschildRadiusAU === 0) return { yourTime: 1, earthTime: 1 };

  const ratio = schwarzschildRadiusAU / Math.max(distanceAU, schwarzschildRadiusAU * 1.001);
  const factor = Math.sqrt(Math.max(0.0001, 1 - ratio));  // clamp to avoid division by zero

  return {
    yourTime: 1,
    earthTime: 1 / factor    // → infinity at the event horizon
  };
}
```

What this means visually: near the event horizon, `factor` approaches 0, so `earthTime` explodes toward infinity. Earth's clock on the HUD spins faster and faster as the probe falls in.

#### B. Spaghettification (Newtonian Tidal Force)

```javascript
function getTidalForce(distanceAU, objectMass, tidalMultiplier) {
  // Simplified: tidal force scales as 1/r³
  const normalizedForce = tidalMultiplier / Math.pow(Math.max(distanceAU, 0.001), 3);
  const healthDrainPerFrame = Math.min(normalizedForce * 0.01, 2);  // max 2% per frame
  return healthDrainPerFrame;
}
```

#### C. Light Delay Display (Pillars of Creation)

```javascript
function getLightDelayMessage(object) {
  if (!object.lightDelayYears) return null;
  return `You are seeing light that left this object ${object.lightDelayYears.toLocaleString()} years ago.`;
}
```

---

### Module 5 — RENDER ENGINE (Canvas)

Draws every single frame using `requestAnimationFrame`. Layers are painted back-to-front.

#### Render Order (Every Frame)

```
1. Clear canvas                    ctx.clearRect(0, 0, w, h)
2. Black background                ctx.fillStyle = "#000000"
3. Starfield                       drawStars()
4. Warp lines (transit only)       drawWarpLines()
5. Target object + glow            drawObject()
6. Particle effects                drawParticles()
7. Glitch overlay                  drawGlitch()
8. Vignette                        drawVignette()
9. HUD panels                      drawHUD()
```

#### Starfield (Procedurally Generated, No Images)

```javascript
// Generated once at startup:
const stars = Array.from({ length: 600 }, () => ({
  x: Math.random() * canvas.width,
  y: Math.random() * canvas.height,
  z: Math.random(),            // z = depth (0=far, 1=close)
  size: Math.random() * 2 + 0.5,
  brightness: Math.random()
}));

// Updated every frame during TRANSIT:
function updateStars(zoomSpeed) {
  stars.forEach(star => {
    star.x += (star.x - canvas.width / 2) * zoomSpeed * star.z;
    star.y += (star.y - canvas.height / 2) * zoomSpeed * star.z;
    // Wrap stars that fly off-screen back to center
    if (star.x < 0 || star.x > canvas.width || star.y < 0 || star.y > canvas.height) {
      star.x = canvas.width / 2 + (Math.random() - 0.5) * 10;
      star.y = canvas.height / 2 + (Math.random() - 0.5) * 10;
    }
  });
}
```

The result: stars fly outward from the center as if you're moving through space at warp speed.

#### Object Rendering (Glow + Ring)

```javascript
function drawObject(object, scale) {
  const cx = canvas.width / 2;
  const cy = canvas.height / 2;
  const radius = 20 * scale;

  // Outer glow
  const glow = ctx.createRadialGradient(cx, cy, 0, cx, cy, radius * 4);
  glow.addColorStop(0, object.glowColor + "88");
  glow.addColorStop(1, "transparent");
  ctx.fillStyle = glow;
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  // Core body
  ctx.beginPath();
  ctx.arc(cx, cy, radius, 0, Math.PI * 2);
  ctx.fillStyle = object.id === "black_hole" ? "#000000" : object.glowColor;
  ctx.fill();
}
```

---

### Module 6 — EFFECTS ENGINE

| Effect | When It Triggers | Implementation |
|---|---|---|
| **Camera Shake** | Near high-gravity objects | Random `ctx.translate(dx, dy)` each frame |
| **Glitch Static** | CME + Magnetar zones | Random colored rectangles at low opacity |
| **Color Aberration** | Event horizon approach | Canvas drawn 3× with offset R/G/B channels |
| **Warp Lines** | Transit phase | Long horizontal lines with motion blur |
| **Screen Pulse** | Health < 30% | CSS `box-shadow` animation on canvas border |

#### Camera Shake

```javascript
function applyShake(ctx, intensity) {
  if (intensity === 0) return;
  const dx = (Math.random() - 0.5) * intensity;
  const dy = (Math.random() - 0.5) * intensity;
  ctx.save();
  ctx.translate(dx, dy);
  // ... draw frame ...
  ctx.restore();
}
```

#### Glitch Static Overlay

```javascript
function drawGlitch(ctx, level) {  // level = 0–10
  if (level === 0) return;
  const numRects = Math.floor(level * 8);
  for (let i = 0; i < numRects; i++) {
    ctx.fillStyle = `rgba(
      ${Math.random() * 255},
      ${Math.random() * 255},
      ${Math.random() * 255},
      ${0.05 * level}
    )`;
    ctx.fillRect(
      Math.random() * canvas.width,
      Math.random() * canvas.height,
      Math.random() * 200 + 20,
      Math.random() * 4 + 1
    );
  }
}
```

#### Vignette (Cinematic Edge Darkening)

```javascript
function drawVignette(ctx) {
  const gradient = ctx.createRadialGradient(
    canvas.width/2, canvas.height/2, canvas.height * 0.3,
    canvas.width/2, canvas.height/2, canvas.height * 0.9
  );
  gradient.addColorStop(0, "transparent");
  gradient.addColorStop(1, "rgba(0,0,0,0.8)");
  ctx.fillStyle = gradient;
  ctx.fillRect(0, 0, canvas.width, canvas.height);
}
```

---

### Module 7 — AUDIO ENGINE (Web Audio API — No Files)

All sounds are generated mathematically. Zero audio files to host or download.

```javascript
const audioCtx = new (window.AudioContext || window.webkitAudioContext)();

// Deep Space Hum (always playing at low volume)
function createHum() {
  const oscillator = audioCtx.createOscillator();
  const gainNode = audioCtx.createGain();
  oscillator.type = "sine";
  oscillator.frequency.value = 40;    // 40Hz = very deep, subwoofer territory
  gainNode.gain.value = 0.05;
  oscillator.connect(gainNode);
  gainNode.connect(audioCtx.destination);
  oscillator.start();
  return { oscillator, gainNode };
}

// Intensify hum as user approaches object
function updateHumIntensity(distanceNormalized) {
  const freq = 40 + (1 - distanceNormalized) * 80;   // 40Hz → 120Hz
  const vol = 0.05 + (1 - distanceNormalized) * 0.3; // quiet → loud
  hum.oscillator.frequency.setTargetAtTime(freq, audioCtx.currentTime, 0.1);
  hum.gainNode.gain.setTargetAtTime(vol, audioCtx.currentTime, 0.1);
}

// White Noise Static (CME / Magnetar)
function createStatic(intensity) {
  const bufferSize = audioCtx.sampleRate * 2;
  const buffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
  const data = buffer.getChannelData(0);
  for (let i = 0; i < bufferSize; i++) data[i] = Math.random() * 2 - 1;

  const source = audioCtx.createBufferSource();
  const gainNode = audioCtx.createGain();
  source.buffer = buffer;
  source.loop = true;
  gainNode.gain.value = intensity * 0.1;
  source.connect(gainNode);
  gainNode.connect(audioCtx.destination);
  source.start();
  return { source, gainNode };
}

// Health Alarm (Health < 30%)
function playAlarm() {
  const osc = audioCtx.createOscillator();
  const gain = audioCtx.createGain();
  osc.frequency.value = 880;
  osc.type = "square";
  gain.gain.value = 0.2;
  osc.connect(gain);
  gain.connect(audioCtx.destination);
  osc.start();
  osc.stop(audioCtx.currentTime + 0.1);
}
```

---

### Module 8 — HUD MODULE

Three live data panels. Drawn as CSS `position: absolute` `<div>` elements overlaid on the canvas for easiest styling.

#### Panel 1 — Time Dilation Clock

```
┌────────────────────────────────┐
│  ⏱ TIME DILATION               │
│                                │
│  YOUR TIME      00:00:01       │
│  EARTH TIME     14:32:07  ← spinning fast near BH
│                                │
│  Factor: ×xxxxxxx              │
└────────────────────────────────┘
```

Logic: Earth clock increments at `earthTimeDilationFactor` times the speed of the probe's clock.

#### Panel 2 — Probe Integrity Meter

```
┌────────────────────────────────┐
│  ⚠ PROBE INTEGRITY              │
│                                │
│  ████████░░░░░  62%            │
│  TIDAL FORCE: 2.3 × 10⁸ N     │
│                                │
│  > SPAGHETTIFICATION WARNING   │
└────────────────────────────────┘
```

The health bar color transitions: green (100–60%) → yellow (60–30%) → red (30–0%).

#### Panel 3 — Trip Stats

```
┌────────────────────────────────┐
│  🌌 VOYAGE DATA                 │
│                                │
│  Years Traveled:               │
│  53,482,901 light-years        │
│                                │
│  Target: M87*                  │
│  Distance: 0.003 AU            │
└────────────────────────────────┘
```

---

### Module 9 — UI LAYOUT (HTML Structure)

```html
<body>
  <!-- The simulation -->
  <canvas id="space"></canvas>

  <!-- Object selector — top left -->
  <div id="object-selector">
    <button onclick="selectObject('black_hole')">🕳 Black Hole</button>
    <button onclick="selectObject('magnetar')">⚡ Magnetar</button>
    <button onclick="selectObject('cme')">🔥 Solar Flare</button>
    <button onclick="selectObject('pillars')">🌌 Pillars of Creation</button>
    <button onclick="selectObject('great_attractor')">🌀 Great Attractor</button>
  </div>

  <!-- HUD panels — top right -->
  <div id="hud">
    <div id="time-dilation-panel">...</div>
    <div id="health-panel">...</div>
    <div id="trip-panel">...</div>
  </div>

  <!-- Fact panel — slides in from bottom on arrival -->
  <div id="fact-panel">
    <h2 id="fact-title"></h2>
    <p id="fact-text"></p>
    <span id="fact-chapter"></span>
  </div>

  <!-- Return Home button — visible in OBJECT_VIEW state -->
  <button id="return-home" onclick="returnHome()">
    🌍 Return Home
  </button>
</body>
```

---

## User Flow — State Machine

```
┌─────────────────────────────────────────────────────┐
│                   EARTH VIEW                        │
│   Black screen. Small blue dot. Select an object.  │
└──────────────────────┬──────────────────────────────┘
                       │ User clicks object button
                       ▼
┌─────────────────────────────────────────────────────┐
│                   TRANSIT                           │
│   Starfield warps. Years Traveled counts up.        │
│   HUD panels appear. Hum begins.                   │
└──────────────────────┬──────────────────────────────┘
                       │ Distance < 1000 LY
                       ▼
┌─────────────────────────────────────────────────────┐
│                   APPROACH                          │
│   Object visible. Physics kick in. HUD activates.  │
│   Shake begins. Glitch starts (if applicable).     │
└──────────┬───────────────────────┬──────────────────┘
           │ Health > 0            │ Health = 0
           │                       ▼
           │          ┌────────────────────────┐
           │          │      DESTRUCTION       │
           │          │  Probe ripped apart.   │
           │          │  "Try another object"  │
           │          └────────────────────────┘
           ▼
┌─────────────────────────────────────────────────────┐
│                 OBJECT VIEW                         │
│   Hovering at minimum safe distance.               │
│   Fact panel slides in. Return Home visible.       │
└──────────────────────┬──────────────────────────────┘
                       │ User clicks Return Home
                       ▼
┌─────────────────────────────────────────────────────┐
│                  ZOOM OUT                           │
│   Reverse transit. Stars fly backward.             │
│   Hum fades. Counters reset.                       │
└──────────────────────┬──────────────────────────────┘
                       │ Earth reached
                       ▼
                  EARTH VIEW  ← Loop
```

---

## The Five Objects — Physics Summary

| Object | Distance | Key Mechanic | Signature Effect |
|---|---|---|---|
| **Supermassive Black Hole (M87*)** | 53.5M LY | Max time dilation + max spaghettification | Accretion disk, color aberration, Earth clock goes infinite |
| **Magnetar (SGR 1806-20)** | 50,000 LY | Extreme magnetic interference | Full glitch static, electronics fail, blue-white plasma arcs |
| **Coronal Mass Ejection** | 8 light-minutes | Plasma + radiation burn | Screen burn, white-out static, maximum glitch level |
| **Pillars of Creation** | 6,500 LY | No danger — pure awe | Soft nebula purple glow, "you're seeing 6,500-year-old light" |
| **The Great Attractor** | 250M LY | Slow creeping gravity | Subtle pull effect, "no escape" warning, 2 trillion galaxies cited |

---

## Build Order (Fastest Path to a Working App)

| Step | What to Build | Est. Time |
|---|---|---|
| **1** | HTML skeleton, canvas setup, CSS (dark theme, HUD layout) | 20 min |
| **2** | Starfield: generate 600 stars, draw them, zoom animation loop | 30 min |
| **3** | Objects database (all 5 entries) | 20 min |
| **4** | Object selector UI buttons + state switching logic | 30 min |
| **5** | Three physics functions (time dilation, tidal force, light delay) | 30 min |
| **6** | HUD panels with live counters wired to physics output | 40 min |
| **7** | Camera shake + glitch overlay + warp lines | 30 min |
| **8** | Audio engine (hum + static + alarm) | 20 min |
| **9** | Fact panel + info injection per object | 20 min |
| **10** | Return Home button + full reverse zoom + polish | 20 min |
| **Total** | | **~4 hours** |

**Recommended approach:** Complete Steps 1–3 first. Once stars are flying across the screen, the rest snaps into place quickly — all other systems just feed into the visual loop that's already running.

---

## GitHub Pages Deployment (For Non-Technical Users)

> Include these exact instructions in `README.md`:

1. Go to [github.com](https://github.com) and sign in (or create a free account)
2. Click **"New repository"** → name it `space-probe` → click **Create**
3. Click **"uploading an existing file"** → drag in `index.html` → click **Commit changes**
4. Go to **Settings** → **Pages** → under Source, select **main** branch → click **Save**
5. Wait 60 seconds, then visit: `https://yourusername.github.io/space-probe`

**That's it.** No terminal. No npm. No hosting fees. Share the link with anyone.

---

## "Teacher-Killer" Moments — Presentation Callbacks

| Moment in Simulation | Slide It References |
|---|---|
| Earth clock spinning near the Black Hole | Chapter 1 — "Testing physics in extreme conditions" |
| CME glitch destroying electronics | Chapter 2 — "600 million tons of hydrogen plasma" |
| Pillars of Creation light delay message | Chapter 3 — "The Telescope Era / seeing the past" |
| Great Attractor pulling 2 trillion galaxies | Slide 4 — Large Scale Structure data |
| Return Home → Small Blue Dot | Chapter 6 — "Space exploration is about understanding this one" |

The code **is** the presentation. Every fact on every slide has a live, interactive equivalent in the simulation.

---

*Built with: HTML5 Canvas · Web Audio API · Vanilla JavaScript · CSS3 · Google Fonts (Orbitron) · GitHub Pages*
