# A 220-pixel-tall canvas: how a retro pixel flight app draws a 400,000-metre sky on every screen size

Another look inside **종이비행기 날리기 (Paper Plane Flight)** — a free Android app released **only in Korea** (Google Play, package `com.cho.skywing`). Earlier posts here measured its physics, speed cap, upgrade pricing, timescale and daily missions. This one is about the renderer: how a 12-region, 400,000-metre course fits into a canvas whose short side is only **220 or 240 pixels**.

All numbers come from the app's web bundle 1.0, where the whole app (HTML screens, canvas loop, audio) lives in one Vue app.

## One resize handler decides the resolution

The canvas has no devicePixelRatio multiplier. On every `resize` (and once at start-up), the app picks a **logical resolution from the screen aspect ratio**:

```js
let v = 240, x = 400;                 // initial fallback before the first resize
function P() {
  const ratio = innerWidth / innerHeight;
  if (ratio < 1.2) {                  // portrait-ish
    v = 240;
    x = Math.round(240 / ratio);
  } else {                            // landscape
    x = 220;
    v = Math.round(220 * ratio);
  }
  canvas.width = v; canvas.height = x;
  ctx.imageSmoothingEnabled = false;
  w = x - 26;                          // ground line
  T = Math.round(v * 0.28);            // the plane's x position
}
addEventListener("resize", P); P();
```

So the **short side is pinned** — 220 px in landscape, 240 px in portrait — and the long side absorbs the aspect ratio. The threshold is strictly `ratio < 1.2`: a 1.2 screen goes to the landscape branch.

| Screen aspect | Orientation | Canvas (logical px) | Ground line `w` | Plane x `T` |
|---|---|---:|---:|---:|
| 20:9 (2.22) | landscape | 489 × 220 | 194 | 137 |
| 19.5:9 (2.17) | landscape | 477 × 220 | 194 | 134 |
| 16:9 (1.78) | landscape | 391 × 220 | 194 | 109 |
| 4:3 (1.33) | landscape | 293 × 220 | 194 | 82 |
| 1.2 | landscape | 264 × 220 | 194 | 74 |
| 9:16 (0.56) | portrait | 240 × 427 | 401 | 67 |
| 9:20 (0.45) | portrait | 240 × 533 | 507 | 67 |

`imageSmoothingEnabled = false` is what makes every rectangle a crisp pixel block when the canvas is stretched to the screen. On a 2400 × 1080 phone the 489 × 220 canvas is scaled up about **4.9×**, so one logical pixel is a 5-pixel square.

## The world is 2.5 pixels per metre horizontally

The world-to-screen mapping is two lines:

```js
const toScreenX = (m) => (m - A) * I + T;   // I = 2.5 px per metre, A = distance flown
const toScreenY = (m) => w - m * S;         // w = ground line
```

- `I` is fixed at **2.5 px per metre**: 100 m of flight is 250 logical pixels.
- `T` is where the plane sits: 28% of the canvas width. In landscape the plane stays at the same screen x while the world scrolls.
- `S` is vertical pixels per metre and changes with height: `S = (x - 70) / max(50, O + 25)`. The scale is chosen so that the current altitude `O` plus 25 m fills `x - 70` pixels (with a 50 m floor), so climbing zooms the sky out instead of running off the top.
- Ground is the bottom **26 logical pixels** (`w = x - 26`), so the playfield is 194 px tall in landscape.

Most sprites are drawn at `|0`-truncated coordinates (`toScreenX(x) | 0`), which snaps them to the pixel grid.

## What the canvas draws, back to front

The frame's draw order is fixed and cheap:

1. **Sky gradient** — `createLinearGradient(0, 0, 0, w)` with three stops (0, 0.55, 1.0) from the current region's palette. Each of the 12 regions has 6 hex colours; on a region change the colours blend over the first **150 m** of the new region.
2. **Stars** — 40 white dots (1–2 px) whose alpha is `[0,0,0,0,0,.3,.5,1,1,1,1,1]` by region: none until 6,000 m, 0.3 at 6,000 m, 0.5 at 12,000 m, full from 24,000 m.
3. **Clouds** — 7 fixed white rectangles (34×6 and 20×4), alpha 0.2 (0.5 in the 12,000 m "sea of clouds" region).
4. **Two mountain ridges** — sine curves drawn as 3-px columns, one at 0.3× scroll speed and one at 0.6×; only the 6,000 m region adds sharp peaks.
5. **Ground** — flat fill plus a 3-px white top line; the 1,500 m river region adds 14 white ripple lines.
6. **Ground props** — every 45 m, kept only when a hash is ≤ 55 (~56% of slots): houses, straw, reeds, trees or white platforms depending on the region.
7. **Objects** — gust rings (ellipses), coins (8×8 px, golden 8×8 in an orange colour), king coins (20×20 px), birds (8-px shapes).
8. **Particles, the plane, floating labels, the launch gauge.**

Speed lines are conditional: when flying faster than **38 m/s**, 9 white lines of length `speed × 0.4` px at alpha 0.25 are drawn across the screen. On a hit, the whole frame is translated by a random offset of `K × 8 px` (the code sets `K = 0.2` for a gust ring and `0.4` for a bird hit, so about ±1.6 to ±3.2 px) for a short shake.

## Text is drawn in 9-pixel Jua

All in-canvas labels set `ctx.font = "9px Jua, sans-serif"`: the 100 m signposts (a wooden board every 100 m), the "최고" flag at the best distance, and floating rewards like "+12" or "완벽 돌풍 x3". The HUD (distance, coins, speed, altitude) is DOM, not canvas.

## What is worth copying

- **Pin the short side, not the long side.** One rule gives a retro pixel grid on any portrait or landscape screen, with no letterboxing and no per-device art.
- **Turn off image smoothing once** after setting `canvas.width/height` (the context resets whenever the canvas is resized).
- **Keep one number for scale** (`2.5 px/m`) and one for camera height (`S`), and convert everything through two functions.
- **Put the horizon at `x - 26`** and let the bottom 26 px be the ground; gameplay only happens above it.
- **Snap objects with `| 0`** rather than rounding — it is one character and keeps rosters of rectangles aligned.

## Limits

This describes bundle 1.0 as shipped on the Korean store on 2026-12-29; the app is free, has no sign-up, and stores progress on the device under `skywing_v2`. The canvas sizes above assume CSS pixels equal to the WebView viewport; the device pixel ratio is not used by the app itself. The app is on the Korean Google Play store only: [종이비행기 날리기 (Paper Plane Flight)](https://play.google.com/store/apps/details?id=com.cho.skywing).
