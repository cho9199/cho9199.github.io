# Red-eye is a geometry problem: a 1.2 cm phone flash sits inside the red-eye angle at every distance past 28 cm (a geometric model)

Red pupils in a direct-flash selfie look like a fault of the flash being "too strong". It is closer to a fault of **where the flash sits**: a phone's LED is only about a centimetre from the lens, so the light that goes into the eye comes back along almost the same line the lens is looking down. A dedicated camera's flash is 8–10 cm away from its lens, which is why the same face under a big flash unit usually does not glow red. This post works out the angle for a phone flash at 25–150 cm and builds a small synthetic pupil to show what that angle does to the red channel.

Short version:

- **The angle is `atan(offset / distance)`.** For a 1.2 cm LED-to-lens offset: **2.75° at 25 cm, 1.72° at 40 cm, 1.37° at 50 cm, 0.69° at 1 m, 0.46° at 1.5 m.** The farther you hold the phone, the *closer* to the optical axis the flash becomes.
- **Against a 2.5° red-eye window the critical distance is 27.5 cm** for a 1.2 cm offset. Every distance from 30 cm to 150 cm is *inside* the window; 25 cm is the one point in the sweep that is outside it (2.75°).
- **The threshold scales linearly with the offset.** With a 2.5° window the critical distance is **22.9 cm** for a 1.0 cm offset, **27.5 cm** for 1.2 cm and **34.4 cm** for 1.5 cm. With a narrower 2.0° window it becomes **34.4 cm** at 1.2 cm; with a 3.0° window, **22.9 cm**.
- **Distance and pupil size cancel each other.** Going from 25 cm to 60 cm cuts the returning light to (25/60)² = **0.17×**; a dark-adapted pupil of 6.0 mm has **5.76×** the area of a 2.5 mm daylight pupil (3.5 mm: 1.96×, 4.5 mm: 3.24×). A dim room makes up almost exactly what distance takes away.
- **A small gaze change is enough to leave the window.** At 50 cm the angle is 1.37°, so 1.13° more — about **1 cm sideways** on the screen (1° ≈ 0.87 cm at 50 cm) — puts the eye past 2.5°. At 80 cm it takes 1.64° ≈ **2.3 cm**.
- **Synthetic pupil read-out** (6 mm pupil, bottom-weighted red return): mean R − G inside the pupil goes from **2.0** (no red return) to **109.1 at 30 cm, 71.3 at 40, 46.5 at 50, 33.0 at 60, 19.5 at 80, 13.3 at 100, 7.0 at 150 cm** — present at every tested distance past the threshold.

## The table (1.2 cm offset, 2.5° window)

| Distance | Angle atan(1.2/D) | Inside 2.5° window | Signal index (6 mm pupil, vs 25 cm) | Synthetic pupil R − G |
|---:|---:|:---:|---:|---:|
| 25 cm | 2.75° | no | 0.00 | 2.0 |
| 30 cm | 2.29° | yes | **4.00** | **109.1** |
| 40 cm | 1.72° | yes | 2.25 | 71.3 |
| 50 cm | 1.37° | yes | 1.44 | 46.5 |
| 60 cm | 1.15° | yes | 1.00 | 33.0 |
| 80 cm | 0.86° | yes | 0.56 | 19.5 |
| 100 cm | 0.69° | yes | 0.36 | 13.3 |
| 150 cm | 0.46° | yes | 0.16 | 7.0 |

Critical distance where `atan(offset / D)` drops to the window angle:

| Offset | 2.0° window | 2.5° window | 3.0° window |
|---:|---:|---:|---:|
| 1.0 cm | 28.6 cm | 22.9 cm | 19.1 cm |
| 1.2 cm | **34.4 cm** | **27.5 cm** | **22.9 cm** |
| 1.5 cm | 43.0 cm | 34.4 cm | 28.6 cm |

## What the measurement actually did

1. For each offset (1.0, 1.2, 1.5 cm) and distance (25, 30, 40, 50, 60, 80, 100, 150 cm), compute α = atan(offset / distance) in degrees and compare it with the window angle (2.0, 2.5, 3.0°). Critical distance = offset / tan(window).
2. Signal index = pupil area ratio (pupil diameter / 2.5 mm)² × inverse-square falloff (25 / D)², counted only when α is inside the window.
3. Synthetic eye patch (256 × 256): sclera, iris radius 86 px, pupil radius = diameter in mm × 4 px (2.5 mm → 10 px, 6.0 mm → 24 px). Inside the window the pupil is blended toward a retinal red (178, 32, 26) with a bottom-weighted falloff, at a weight 0.55 × (40 / D)² capped at 0.85 — an exposure-normalised illustration, not a photometric model.
4. Read-out: mean (R − G) of the central pupil pixels. With no red return both pupil sizes read 2.0.

## Limits

This is a geometric model, not a measurement of real eyes. The red-eye window (2.0–3.0°) is an assumption chosen to show where the threshold falls; ophthalmology texts usually quote about 2–3°, and the exact value depends on pupil size, gaze and the retina's reflection. The eye is treated as looking straight down the lens axis; no corneal glint, no tear film, no pupil light reflex (a phone's pre-flash constricts the pupil and can halve its area), no camera red-eye removal step, no colour management. The synthetic patch is a cartoon eye. The useful part is the direction: with a phone LED a centimetre from the lens, the angle stays inside the red-eye window from about arm's length outward, and it is ambient light (a smaller pupil) or looking slightly off the lens — not flash power — that moves the result.

If you take selfies with a phone flash and want a camera that adjusts brightness, colour tone, skin tone and sharpness on the same screen, I maintain **BboshaCam**, a free Android camera app (four modes: portrait, photo, landscape, night; light and skin-tone filters; dog/cat filters; no manual ISO, exposure or shutter).

- Google Play: https://play.google.com/store/apps/details?id=io.cho.bbocam
- AppRater: https://apprater.net/a/bboshacam
