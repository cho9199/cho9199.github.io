# Two inset box-shadows per tone: reading Simple Mirror's ring light out of the CSS (read from source)

**Simple Mirror (심플 거울)** is a free Android mirror app. Earlier posts here looked at its camera-request ladder, its four controls, the zoom geometry, the 1,387 lines it is built from and the single localStorage key it keeps. This one is about the feature the Play listing lists second: the **three-level ring light** that lights the edge of the screen.

The whole implementation is one `div`, one state variable and three CSS rules. Here is what they actually say.

## One overlay, above the video, below the chips

The template puts a single element next to the camera layer:

```html
<!-- 화면 테두리 링라이트 -->
<div class="ring-glow" :class="ringClass" aria-hidden="true"></div>
```

```css
.ring-glow {
  position: absolute;
  inset: 0;
  z-index: 3;
  pointer-events: none;
  opacity: 0;
  transition:
    opacity 350ms ease,
    box-shadow 350ms ease;
}
.ring-glow.is-on { opacity: 1; }
```

Three things follow from this and matter in use:

- **It is `pointer-events: none` and sits inside the same stage as the video**, so the tap / double-tap / vertical-swipe gestures still reach the stage underneath.
- **It is not inside `.video-layer`**, the element that carries `transform: scale(zoom) scaleX(±1)` and `filter: brightness(…)`. Zooming or flipping the camera picture does not scale, move or flip the light. The light belongs to the screen, not to the image.
- **`z-index: 3` puts it above the camera (and the frozen canvas, `z-index: 2`) but below the text chips at `z-index: 6`** (the "정지된 화면" chip, the `2×` badge and the brightness gauge), so a frozen frame is tinted by the ring but the labels stay readable.

## Three tones, each exactly two shadows

```css
.ring-warm {
  box-shadow:
    inset 0 0 70px 18px rgba(255, 176, 92, 0.75),
    inset 0 -40px 90px 0 rgba(255, 190, 120, 0.45);
}
.ring-cool {
  box-shadow:
    inset 0 0 70px 18px rgba(150, 200, 255, 0.75),
    inset 0 -40px 90px 0 rgba(170, 215, 255, 0.45);
}
.ring-bright {
  box-shadow:
    inset 0 0 90px 30px rgba(255, 255, 255, 0.9),
    inset 0 -50px 110px 0 rgba(255, 255, 255, 0.7);
}
```

Every tone is built from the same two layers:

| Layer | warm | cool | bright | What it does |
|---|---|---|---|---|
| 1 — all four edges | `0 0 70px 18px` · rgb(255,176,92) @ .75 | `0 0 70px 18px` · rgb(150,200,255) @ .75 | `0 0 90px 30px` · white @ .9 | An inset shadow with no offset: the glow comes in from top, bottom, left and right equally |
| 2 — bottom only | `0 -40px 90px 0` · rgb(255,190,120) @ .45 | `0 -40px 90px 0` · rgb(170,215,255) @ .45 | `0 -50px 110px 0` · white @ .7 | Negative vertical offset pushes the shadow up from the bottom edge; largest blur |

The values are worth noticing:

- **warm and cool are the same geometry** — same blur, same spread, same alpha — and differ only in hue (orange 255,176,92 vs. blue-white 150,200,255). "Warm" is an amber orange; "cool" is the same shape in screen blue.
- **bright is not a fourth colour**, it is white with a 29 % larger blur (90 vs. 70), 67 % larger spread (30 vs. 18) and higher opacity, plus a wider bottom shadow (110 px blur, −50 px). It is the only one that also changes the geometry.
- **the bottom layer is always weaker than the edge layer** (alpha .45 vs .75; .7 vs .9) and always wider — the light is brighter all around and deepest under the chin.

## Four states in a ring, not three buttons

The state is a single ref typed by four modes:

```ts
type RingMode = 'off' | 'warm' | 'cool' | 'bright';
const RING_ORDER: RingMode[] = ['off', 'warm', 'cool', 'bright'];
const RING_LABEL: Record<RingMode, string> = {
  off: '끔', warm: '따뜻', cool: '차가움', bright: '밝게',
};
```

The control is one pill button (sunny icon) whose label is `링 ${ringLabel}` — "ring off / warm / cool / bright" — and each press advances one step through `RING_ORDER`, wrapping from `bright` back to `off`:

```ts
function cycleRing(): void {
  const current = RING_ORDER.indexOf(ring.value);
  ring.value = RING_ORDER[(current + 1) % RING_ORDER.length];
}
```

So reaching bright from a closed app takes **three presses**, and turning it off again takes a fourth. The button shows an active state whenever `ring !== 'off'` (`:aria-pressed="ring !== 'off'"`), which means "cool" and "bright" look identically pressed — the label is what tells them apart.

## Three clocks on the same screen

The CSS carries three different transition durations, and they explain how the app feels:

| Property | Duration | Where |
|---|---|---|
| Ring opacity and shadow | **350 ms** ease | `.ring-glow` |
| Zoom and mirror flip | **180 ms** ease-out | `.video-layer` transform |
| Brightness | **120 ms** linear | `.video-layer` filter |

The light fades in slower than the image zooms (350 vs 180 ms), and brightness follows the finger almost immediately (120 ms). The ring is the one that is allowed to feel unhurried — it is the only one of the three that is not tracking an input.

## What it is not

There is no flashlight API call, no torch, no camera LED. The ring light is **only CSS shadows on an overlay** — it lights the pixels of the screen edge, which is why the Play description frames it around seeing your face "in a dark car, a bathroom at night, or a room with no lighting" rather than around illuminating the room. Nothing from the camera stream and nothing from the swipe state touches it; it starts at `off` on every launch and is never read back from storage.

I build small free Android apps alone in Korea. **Simple Mirror** is on Google Play (`io.cho.simplemirror`, free, contains ads, no sign-in). The earlier posts on its camera requests, its four gestures and the single storage key are on this profile.
