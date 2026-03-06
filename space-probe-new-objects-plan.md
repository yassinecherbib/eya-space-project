# 🌀 Space Probe — New Objects Implementation Plan
### Wormhole · Diamond Planet · White Hole · Kepler-452b

> This document covers **only** the four new celestial objects to be added to the simulation. Each section includes the object's physics data entry, unique mechanic, visual effect, and audio signature.

---

## Object 1 — Wormhole (Einstein-Rosen Bridge)
**Type:** Hypothetical Shortcut in Space

### Concept
A wormhole is a theoretical tunnel through spacetime connecting two distant points in the universe. Unlike other objects, the wormhole does **not** destroy the probe — it teleports it. The experience is the transition itself.

### Physics Data Entry

```javascript
{
  id:                    "wormhole",
  name:                  "Wormhole (Einstein-Rosen Bridge)",
  subtitle:              "Location: Unknown — Hypothetical",
  distanceLY:            25_000,
  schwarzschildRadius:   0,
  tidalForceMultiplier:  0,          // no destruction — probe survives
  glitchIntensity:       3,
  shakeIntensity:        4,
  glowColor:             "#00ffaa",
  ringColor:             "#0044ff",
  isTeleporter:          true,        // unique flag — triggers tunnel animation
  exitLocationName:      "Andromeda Galaxy",
  exitDistanceLY:        2_537_000,   // emerges 2.5M LY from Earth
  funFact:               "Predicted by Einstein and Rosen in 1935. If stable, a wormhole could connect two points separated by billions of light-years in seconds. No evidence one exists — yet.",
  chapterRef:            "Chapter 4 — Theoretical Physics",
  dangerZoneAU:          0            // no danger zone — approach freely
}
```

### Unique Mechanic — Tunnel Warp Transition

This is the signature effect for this object. Instead of zooming into a surface, the probe **enters** the wormhole and is transported through a tunnel.

**Three-phase animation sequence:**

**Phase 1 — Approach (normal zoom)**
- Standard starfield zoom toward a glowing teal ring
- Ring grows as the probe approaches
- Gentle rotation animation on the ring itself

**Phase 2 — Tunnel Entry (the signature effect)**
```
Trigger: probe reaches the wormhole mouth
Duration: ~3 seconds

Visual steps:
1. Canvas stretches horizontally (CSS scaleX transform 1 → 3 over 0.5s)
2. A tunnel of concentric rings draws from center outward (like a barrel)
3. Colors cycle: teal → blue → purple → white → black
4. Speed lines (radial) shoot inward from all edges toward center
5. Screen goes fully white (flash) for 0.2 seconds
6. Screen snaps back — new starfield, new location label
```

**Tunnel ring drawing logic:**
```javascript
function drawTunnel(ctx, progress) {
  // progress = 0.0 → 1.0 over the 3-second transit
  const numRings = 20;
  const cx = canvas.width / 2;
  const cy = canvas.height / 2;

  for (let i = 0; i < numRings; i++) {
    const phase = (i / numRings + progress) % 1;
    const radius = phase * Math.max(canvas.width, canvas.height);
    const alpha = 1 - phase;

    // Color cycles through the tunnel
    const hue = (i / numRings) * 180 + 160;  // teal → blue → purple
    ctx.strokeStyle = `hsla(${hue}, 100%, 70%, ${alpha})`;
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.ellipse(cx, cy, radius, radius * 0.4, 0, 0, Math.PI * 2);  // ellipse = perspective tunnel
    ctx.stroke();
  }
}
```

**Phase 3 — Exit**
- Probe "emerges" at Andromeda — starfield resets
- Fact panel slides in: "You just traveled 2.5 million light-years in 3 seconds"
- Years Traveled counter jumps to 2,537,000 instantly

### Audio
- Approach: rising harmonic tone (oscillator sweep 200Hz → 800Hz)
- Tunnel: deep whoosh — low frequency burst + reverb simulation
- Exit: chime (high-frequency short burst, 1200Hz, 0.3s)

---

## Object 2 — Diamond Planet (55 Cancri e)
**Type:** Super-Earth, Carbon World

### Concept
55 Cancri e is a real exoplanet approximately twice Earth's size, believed to be composed largely of carbon under extreme pressure — forming diamond. Its surface temperature is ~2,400°C and it is tidally locked to its star, with one side in permanent molten lava day, the other in frozen night.

### Physics Data Entry

```javascript
{
  id:                    "diamond_planet",
  name:                  "55 Cancri e — The Diamond Planet",
  subtitle:              "41 Light-Years Away",
  distanceLY:            41,
  schwarzschildRadius:   0,
  tidalForceMultiplier:  1.5,         // moderate tidal force — it orbits very close to its star
  glitchIntensity:       0,
  shakeIntensity:        2,
  glowColor:             "#ffffff",
  ringColor:             "#aaddff",
  surfaceTemp:           2400,        // °C — displayed in fact panel
  diamondLayerDepthKM:   100_000,     // depth of diamond mantle in km
  massEarths:            8.63,
  radiusEarths:          1.875,
  isShinySurface:        true,        // flag → triggers reflectivity shader
  funFact:               "A planet twice Earth's size with a mantle of diamond estimated at 1/3 of its total mass. Its surface temperature of 2,400°C means the diamond is likely liquid. Worth an estimated $26.9 nonillion.",
  chapterRef:            "Chapter 2 — Exotic Worlds",
  dangerZoneAU:          0.01         // very close to its star — heat danger
}
```

### Unique Mechanic — High-Reflectivity Shiny Shader

Since there are no WebGL shaders in a single HTML file, this effect is simulated using Canvas 2D layering to mimic specular reflection and surface shine.

**Three-layer rendering technique:**

**Layer 1 — Base sphere (dark side + lava day side)**
```javascript
function drawDiamondPlanet(ctx, cx, cy, radius) {
  // Base gradient — half lava orange, half dark blue (tidally locked)
  const base = ctx.createLinearGradient(cx - radius, cy, cx + radius, cy);
  base.addColorStop(0, "#ff4400");    // day side — lava
  base.addColorStop(0.5, "#331100");  // terminator
  base.addColorStop(1, "#000033");    // night side
  ctx.fillStyle = base;
  ctx.beginPath();
  ctx.arc(cx, cy, radius, 0, Math.PI * 2);
  ctx.fill();
}
```

**Layer 2 — Diamond facet shimmer (the signature effect)**
```javascript
function drawDiamondShimmer(ctx, cx, cy, radius, time) {
  // Simulate diamond facets catching light — moving highlight patches
  const numFacets = 12;
  for (let i = 0; i < numFacets; i++) {
    const angle = (i / numFacets) * Math.PI * 2 + time * 0.3;
    const dist = radius * (0.2 + Math.random() * 0.6);
    const fx = cx + Math.cos(angle) * dist;
    const fy = cy + Math.sin(angle) * dist * 0.8;  // slight ellipse for 3D feel
    const size = radius * (0.05 + Math.random() * 0.1);

    // Each facet: small radial gradient — white center, transparent edge
    const facetGlow = ctx.createRadialGradient(fx, fy, 0, fx, fy, size);
    facetGlow.addColorStop(0, "rgba(255, 255, 255, 0.9)");
    facetGlow.addColorStop(0.3, "rgba(180, 220, 255, 0.4)");
    facetGlow.addColorStop(1, "transparent");
    ctx.fillStyle = facetGlow;
    ctx.beginPath();
    ctx.arc(fx, fy, size, 0, Math.PI * 2);
    ctx.fill();
  }
}
```

**Layer 3 — Specular highlight (fixed bright spot)**
```javascript
function drawSpecular(ctx, cx, cy, radius) {
  // Fixed bright spot — top-left of sphere (simulates a distant star)
  const sx = cx - radius * 0.3;
  const sy = cy - radius * 0.3;
  const spec = ctx.createRadialGradient(sx, sy, 0, sx, sy, radius * 0.5);
  spec.addColorStop(0, "rgba(255, 255, 255, 0.95)");
  spec.addColorStop(0.2, "rgba(200, 240, 255, 0.5)");
  spec.addColorStop(1, "transparent");
  ctx.fillStyle = spec;
  ctx.fillRect(cx - radius, cy - radius, radius * 2, radius * 2);
}
```

**Result:** The planet shimmers and sparkles as the animation `time` variable advances — facets appear to catch light and shift, mimicking a crystalline surface without any WebGL.

### HUD Additions (unique to this object)
- Surface Temp display: `2,400°C — Diamond is molten at this depth`
- Mass comparison: `8.63× Earth's mass`
- Value estimate: `$26.9 nonillion — theoretical market value`

### Audio
- Crystalline high-frequency tones (oscillator at 1400Hz, soft attack)
- Subtle harmonic overtones (second oscillator at 2100Hz, lower gain)
- No static or alarm — this object is visually stunning but not immediately lethal

---

## Object 3 — White Hole
**Type:** Theoretical Opposite of a Black Hole

### Concept
A white hole is the time-reversal of a black hole. Where a black hole pulls everything inward and nothing can escape, a white hole **repels everything outward** — matter and light can only exit, never enter. They are permitted by General Relativity but no evidence of one has ever been observed.

### Physics Data Entry

```javascript
{
  id:                    "white_hole",
  name:                  "White Hole",
  subtitle:              "Location: Theoretical",
  distanceLY:            10_000,
  schwarzschildRadius:   590,          // same geometry as M87* — but reversed
  tidalForceMultiplier:  0,            // no inward tidal force
  repulsionMultiplier:   10,           // UNIQUE — outward force field
  glitchIntensity:       1,
  shakeIntensity:        8,            // shakes from repulsion, not gravity
  glowColor:             "#ffffff",
  ringColor:             "#ffeeaa",
  isRepulsor:            true,         // unique flag — triggers repulsion mechanic
  funFact:               "The mathematical opposite of a black hole. General Relativity permits them, but none have ever been observed. Some physicists theorize the Big Bang itself was a white hole.",
  chapterRef:            "Chapter 4 — Theoretical Physics",
  dangerZoneAU:          1000          // repulsion zone — probe gets pushed back
}
```

### Unique Mechanic — Repulsion Force (Zoom Pushback)

This is the opposite of every other object. Instead of the zoom progressing freely toward the object, the white hole **fights back** — the closer the probe gets, the harder the zoom is pushed outward.

**Core repulsion logic:**

```javascript
function applyRepulsion(state) {
  if (!state.targetObject.isRepulsor) return;

  const distanceAU = state.distanceToTarget;
  const dangerZone = state.targetObject.dangerZoneAU;

  if (distanceAU < dangerZone) {
    // Repulsion force — inverse square, just like gravity but reversed
    const repulsionForce = state.targetObject.repulsionMultiplier / Math.pow(distanceAU, 2);

    // Counter the zoom progress by subtracting from zoomExponent
    state.zoomExponent -= repulsionForce * 0.001;

    // Distance increases instead of decreasing
    state.distanceToTarget += repulsionForce * 0.1;

    // Shake (from being buffeted outward)
    state.shakeIntensity = Math.min(repulsionForce * 2, 20);
  }
}
```

**What the user experiences:**
1. Normal zoom toward a blinding white object
2. ~1,000 AU away: probe slows noticeably — the zoom speed drops
3. ~500 AU away: probe stops advancing — it's in equilibrium
4. ~300 AU away: zoom reverses — the probe is being pushed back
5. The user can hold the approach button to fight the repulsion
6. Getting within 100 AU is nearly impossible — this is the "challenge" of the object

**Tug-of-war button mechanic:**
```javascript
// User holds APPROACH button to fight repulsion
let approachButtonHeld = false;

document.getElementById('approach-btn').addEventListener('mousedown', () => approachButtonHeld = true);
document.getElementById('approach-btn').addEventListener('mouseup', () => approachButtonHeld = false);

// In the animation loop:
function updateZoom(state) {
  const naturalZoomStep = 0.05;
  const repulsion = calculateRepulsion(state);

  if (approachButtonHeld) {
    state.zoomExponent += naturalZoomStep;           // player pushes forward
  }
  state.zoomExponent -= repulsion;                   // white hole pushes back
}
```

### Visual Design

Unlike a black hole (dark center, orange glow), the white hole is:
- **Blindingly white core** — overexposed, pure white circle
- **White/gold ring** — ejecting material outward (ring particles move **away** from center)
- **Light jets** — two polar jets of white light shooting **outward** in both directions
- **Reverse vignette** — instead of edge darkening, edges get **brighter** near the object (white hole floods space with light)

```javascript
function drawWhiteHole(ctx, cx, cy, radius, time) {
  // Reverse vignette — bright edges
  const reverseVignette = ctx.createRadialGradient(cx, cy, radius * 2, cx, cy, radius * 0.5);
  reverseVignette.addColorStop(0, "rgba(255,255,240,0.4)");
  reverseVignette.addColorStop(1, "transparent");
  ctx.fillStyle = reverseVignette;
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  // Ejection particles — move AWAY from center
  particles.forEach(p => {
    p.x += (p.x - cx) * 0.05;   // outward velocity
    p.y += (p.y - cy) * 0.05;
    // Draw particle...
  });

  // Blinding white core
  ctx.fillStyle = "#ffffff";
  ctx.beginPath();
  ctx.arc(cx, cy, radius, 0, Math.PI * 2);
  ctx.fill();

  // Core overexposure bloom
  const bloom = ctx.createRadialGradient(cx, cy, 0, cx, cy, radius * 3);
  bloom.addColorStop(0, "rgba(255,255,255,0.8)");
  bloom.addColorStop(0.5, "rgba(255,255,200,0.3)");
  bloom.addColorStop(1, "transparent");
  ctx.fillStyle = bloom;
  ctx.fillRect(0, 0, canvas.width, canvas.height);
}
```

### HUD Additions (unique to this object)
- Replace "Spaghettification Meter" with **"Repulsion Force Meter"** (bar fills as probe gets closer)
- No time dilation — white holes don't curve spacetime inward
- Display: `APPROACH RESISTANCE: ████████░░ 80%`

### Audio
- Reverse hum — same low oscillator as black hole, but played with **increasing pitch** as probe approaches (opposite of black hole's descending tone)
- Ejection sound — periodic "whoosh" burst outward every 2 seconds
- No alarm — the probe is never in danger of destruction, only pushback

---

## Object 4 — Kepler-452b
**Type:** Super-Earth, Best Candidate for Life

### Concept
Kepler-452b is a real exoplanet discovered by NASA's Kepler telescope in 2015. It orbits a G-type star (same class as our Sun) in the habitable zone, has a 385-day year, and is approximately 1.6× Earth's size. It is the most Earth-like planet ever confirmed and nicknamed "Earth's Cousin" by NASA.

### Physics Data Entry

```javascript
{
  id:                    "kepler_452b",
  name:                  "Kepler-452b — Earth's Cousin",
  subtitle:              "1,400 Light-Years Away",
  distanceLY:            1_400,
  schwarzschildRadius:   0,
  tidalForceMultiplier:  0,           // no danger
  glitchIntensity:       0,
  shakeIntensity:        0,           // peaceful — no turbulence
  glowColor:             "#44aaff",
  ringColor:             "#22ff88",
  surfaceGravity:        1.9,         // × Earth gravity
  yearLength:            385,         // Earth days
  starType:              "G2V",       // same class as our Sun
  starAge:               6_000_000_000, // billion years — 1.5B older than our Sun
  radiusEarths:          1.6,
  isHabitable:           true,        // unique flag → green habitable zone ring
  funFact:               "1,400 light-years away, orbiting a star nearly identical to our Sun. Its year is 385 days. Its star is 6 billion years old — 1.5 billion years older than ours. If life exists there, it had a 1.5 billion year head start on us.",
  chapterRef:            "Chapter 5 — The Search for Life",
  dangerZoneAU:          0            // no danger — the most welcoming object in the simulation
}
```

### Unique Mechanic — Habitable Zone Visualization

Instead of destruction or repulsion, approaching Kepler-452b triggers a **hopeful**, high-detail visualization showing what makes it special.

**Habitable Zone Ring:**
```javascript
function drawHabitableZone(ctx, starCx, starCy) {
  // Green band showing the range where liquid water can exist
  const inner = canvas.height * 0.25;
  const outer = canvas.height * 0.42;

  const zone = ctx.createRadialGradient(starCx, starCy, inner, starCx, starCy, outer);
  zone.addColorStop(0, "transparent");
  zone.addColorStop(0.2, "rgba(0, 255, 100, 0.08)");
  zone.addColorStop(0.5, "rgba(0, 255, 100, 0.15)");    // peak habitable zone
  zone.addColorStop(0.8, "rgba(0, 255, 100, 0.08)");
  zone.addColorStop(1, "transparent");

  ctx.fillStyle = zone;
  ctx.beginPath();
  ctx.arc(starCx, starCy, outer, 0, Math.PI * 2);
  ctx.fill();

  // Label
  ctx.fillStyle = "rgba(0, 255, 100, 0.6)";
  ctx.font = "12px Orbitron";
  ctx.fillText("HABITABLE ZONE", starCx + outer * 0.7, starCy);
}
```

**Planet Rendering — Blue-Green Earth-Like World:**
```javascript
function drawKepler452b(ctx, cx, cy, radius, time) {
  // Base — ocean blue
  ctx.fillStyle = "#1a6eb5";
  ctx.beginPath();
  ctx.arc(cx, cy, radius, 0, Math.PI * 2);
  ctx.fill();

  // Continent patches — green/brown landmasses
  const continents = [
    { angle: 0.5, size: 0.35 },
    { angle: 2.1, size: 0.25 },
    { angle: 3.8, size: 0.4 },
    { angle: 5.0, size: 0.2 }
  ];

  continents.forEach(c => {
    const lx = cx + Math.cos(c.angle + time * 0.05) * radius * 0.5;
    const ly = cy + Math.sin(c.angle + time * 0.05) * radius * 0.4;
    const lRadius = radius * c.size;
    ctx.fillStyle = "#2d8a4e";
    ctx.beginPath();
    ctx.arc(lx, ly, lRadius, 0, Math.PI * 2);
    ctx.fill();
  });

  // Cloud layer — white wisps
  ctx.globalAlpha = 0.4;
  ctx.fillStyle = "#ffffff";
  // ... cloud arc drawing ...
  ctx.globalAlpha = 1.0;

  // Atmosphere glow — soft blue halo
  const atmosphere = ctx.createRadialGradient(cx, cy, radius * 0.9, cx, cy, radius * 1.3);
  atmosphere.addColorStop(0, "rgba(100, 180, 255, 0.3)");
  atmosphere.addColorStop(1, "transparent");
  ctx.fillStyle = atmosphere;
  ctx.beginPath();
  ctx.arc(cx, cy, radius * 1.3, 0, Math.PI * 2);
  ctx.fill();
}
```

**Arrival Sequence — Instead of a Warning, a Message:**
When the probe reaches minimum approach distance, instead of a danger alert, a special panel appears:

```
┌──────────────────────────────────────────────────┐
│  🌍 POSSIBLE SECOND EARTH DETECTED               │
│                                                  │
│  Surface Gravity:     1.9× Earth                 │
│  Year Length:         385 Earth days             │
│  Star Type:           G2V (same as our Sun)      │
│  Star Age:            6 billion years            │
│                                                  │
│  If life exists here, it had a 1.5 billion       │
│  year head start on humanity.                    │
│                                                  │
│  The light you are seeing left this planet       │
│  in the year 626 AD.                             │
└──────────────────────────────────────────────────┘
```

### HUD Modifications (unique to this object)

The HUD panels change entirely for Kepler-452b — no danger meters needed:

| Standard Panel | Kepler-452b Replacement |
|---|---|
| Spaghettification Meter | **Habitability Score** (0–100%) |
| Tidal Force readout | **Liquid Water Probability** |
| Danger Zone warning | **"Conditions Suitable for Life"** ✅ |

**Habitability score calculation (simplified Drake Equation display):**
```javascript
function getHabitabilityScore(object) {
  // Not a real calculation — a showpiece formula for the presentation
  const starMatch = 0.95;       // G-type star, same as Sun
  const zoneMatch = 1.00;       // confirmed habitable zone
  const sizeMatch = 0.75;       // slightly too large (1.6× Earth)
  const ageBonus  = 1.10;       // older star = more time for life to develop
  return Math.round(starMatch * zoneMatch * sizeMatch * ageBonus * 100);
  // Returns: 79% — displayed as "HABITABILITY: 79%"
}
```

### Audio
- Gentle, warm tones — major chord (no dissonance)
- Soft ambient pad — oscillators at 220Hz, 330Hz, 440Hz (A major triad)
- No static, no alarm, no distortion
- Optional: subtle "heartbeat" pulse at 60bpm — suggesting the possibility of life

---

## Shared Implementation Notes for All Four Objects

### Adding to the Object Selector UI

```html
<!-- Add these four buttons to the existing selector panel -->
<button onclick="selectObject('wormhole')">🌀 Wormhole</button>
<button onclick="selectObject('diamond_planet')">💎 Diamond Planet</button>
<button onclick="selectObject('white_hole')">⬜ White Hole</button>
<button onclick="selectObject('kepler_452b')">🌍 Kepler-452b</button>
```

### New Flags Introduced by These Objects

| Flag | Object | Effect |
|---|---|---|
| `isTeleporter: true` | Wormhole | Triggers tunnel animation instead of standard zoom |
| `isShinySurface: true` | Diamond Planet | Activates facet shimmer + specular layer |
| `isRepulsor: true` | White Hole | Enables repulsion force counter-zoom logic |
| `isHabitable: true` | Kepler-452b | Swaps HUD from danger mode to habitability mode |

These flags keep the render and physics engines clean — each object opts into its own special behavior without modifying shared code.

### Build Order for New Objects

| Step | Task | Est. Time |
|---|---|---|
| **1** | Add all 4 entries to OBJECTS database | 15 min |
| **2** | Add 4 selector buttons + test state switching | 10 min |
| **3** | Wormhole: tunnel ring animation | 40 min |
| **4** | Diamond Planet: shimmer + specular layers | 35 min |
| **5** | White Hole: repulsion logic + approach button | 40 min |
| **6** | White Hole: reverse vignette + outward particles | 25 min |
| **7** | Kepler-452b: planet renderer + habitable zone ring | 35 min |
| **8** | Kepler-452b: HUD swap to habitability mode | 20 min |
| **9** | Audio signatures for all 4 | 30 min |
| **10** | Fact panels + presentation callbacks | 20 min |
| **Total** | | **~4.5 hours** |

---

## Presentation Callbacks — New Objects

| Simulation Moment | Slide / Chapter Reference |
|---|---|
| Wormhole tunnel transit — "2.5M LY in 3 seconds" | Chapter 4 — Theoretical Physics / shortcuts in spacetime |
| Diamond Planet shimmer — "$26.9 nonillion" value | Chapter 2 — Exotic Worlds / carbon planets |
| White Hole repulsion — probe physically pushed back | Chapter 4 — Time reversal symmetry in GR |
| Kepler-452b arrival — "79% habitability score" | Chapter 5 — The Search for Life / are we alone? |

---

*New objects module — extends the base Space Probe Survival Simulator.*
*All four objects use the same HTML5 Canvas + Vanilla JS stack. No new dependencies required.*
