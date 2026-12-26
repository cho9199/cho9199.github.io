# A phone screen 30 cm from the face is 40 lux of 6500 K fill: +0.34 stops and a ΔE 7 shift under a warm lamp (simulated)

When the room lamp is behind you and one side of the face falls dark, the usual advice is "open the screen on your phone and tilt it toward the face". So I put numbers on it: how much light a white phone screen actually delivers at 15–60 cm, how many stops that adds to a lamp, and how much its 6500 K colour drags the white balance of a face lit by a 3000 K lamp.

Setup in one line: white screen 6.5 × 14 cm (0.0091 m²) at 400 cd/m², chromaticity D65 (0.3135, 0.3237); on-axis illuminance from a small Lambertian panel facing the face E = L·A / r²; warm lamp at 3000 K (0.4369, 0.4041) with 50 / 150 / 300 lx on the face; mixture chromaticity is the lux-weighted xy; CCT by McCamy's approximation; skin as linear sRGB reflectance (0.76, 0.57, 0.45) rendered under each illuminant, normalised to the same luminance and compared in CIELAB (D65), ΔE76.

Short version:

- **The screen is a short-range fill.** At 400 cd/m²: **161.8 lx at 0.15 m, 91.0 lx at 0.20 m, 40.4 lx at 0.30 m, 22.7 lx at 0.40 m, 14.6 lx at 0.50 m, 10.1 lx at 0.60 m** — it falls with 1/r², so doubling the distance quarters it.
- **How many stops that is depends entirely on the room.** At 0.30 m it adds **+0.86 stops** to a dim 50 lx room, **+0.34 stops** to 150 lx, and only **+0.18 stops** to a 300 lx room. At arm's length (0.50 m) it is +0.37 / +0.13 / +0.07 stops.
- **After 0.30 m the screen is a minority of the light.** Its share of the face's illuminance is **44.7% at 50 lx, 21.2% at 150 lx, 11.9% at 300 lx**; at 0.15 m it dominates a dim room (76.4%).
- **It cools the face toward daylight — a lot up close.** Under a 150 lx, 3000 K lamp, the mixed CCT goes **3000 K → 3364 K at 0.30 m (ΔE76 7.2, Δb −6.8)**, **3729 K at 0.20 m (ΔE 12.7)**, **4124 K at 0.15 m (ΔE 17.3)**; at 0.50 m it is 3142 K (ΔE 3.1) and at 0.60 m 3102 K (ΔE 2.2). The shift is almost all in b\\* (less yellow): a\\* moves only −0.9 to −6.3.
- **In a dim room the same 0.30 m screen shifts more:** at 50 lx the mix reaches **3913 K (ΔE 15.0)**; in a 300 lx room it stops at 3193 K (ΔE 4.1).
- **As a shadow-side fill it works, but only close.** Front 150 lx, shadow side 30 lx (ratio 0.20, a 2.32-stop gap). Adding the screen on the shadow side: **ratio 0.27 at 0.60 m (0.42 stops filled)**, **0.35 at 0.40 m (0.81 stops)**, **0.47 at 0.30 m (1.23 stops)**, **0.81 at 0.20 m (gap down to 0.31 stops)** and **1.28 at 0.15 m (the shadow side is now brighter than the lit side — gap −0.35 stops)**. Halving the gap (ratio 0.20 → 0.40) needs 30 lx, which is **0.35 m**.
- **Practical rule from the numbers:** hold the screen **20–30 cm from the face on the shadow side**, not at 50 cm, and keep the screen brightness near the top. At that distance it adds 0.7–0.9 stops to a dim room and fills a 2.3-stop shadow gap to about 1.1 stops — but it also pulls the colour 7–13 ΔE toward daylight, so the skin's warmth drops. If you want the warm look of the lamp, hold the screen a bit further (0.40–0.50 m) or accept the cooler face; do not expect a screen at half a metre to do anything in a bright room.

## Part A — illuminance from the screen and stops added

| Screen distance | Screen lux (400 cd/m², 0.0091 m²) | +stops over 50 lx | +stops over 150 lx | +stops over 300 lx | Share of light at 50 / 150 / 300 lx |
|---:|---:|---:|---:|---:|---:|
| 0.15 m | 161.8 | 2.08 | 1.06 | 0.62 | 76.4% / 51.9% / 35.0% |
| 0.20 m | 91.0 | 1.50 | 0.68 | 0.38 | 64.5% / 37.8% / 23.3% |
| 0.30 m | 40.4 | 0.86 | 0.34 | 0.18 | 44.7% / 21.2% / 11.9% |
| 0.40 m | 22.7 | 0.54 | 0.20 | 0.11 | 31.3% / 13.2% / 7.0% |
| 0.50 m | 14.6 | 0.37 | 0.13 | 0.07 | 22.6% / 8.8% / 4.6% |
| 0.60 m | 10.1 | 0.27 | 0.09 | 0.05 | 16.8% / 6.3% / 3.3% |

## Part B — white-balance shift under a 150 lx, 3000 K lamp

| Screen distance | Screen lux | Mixed CCT | ΔE76 vs lamp only | ΔL\\* | Δa\\* | Δb\\* |
|---:|---:|---:|---:|---:|---:|---:|
| 0.15 m | 161.8 | 4124 K | 17.3 | 0.0 | −6.3 | −16.1 |
| 0.20 m | 91.0 | 3729 K | 12.7 | 0.0 | −4.4 | −11.9 |
| 0.30 m | 40.4 | 3364 K | 7.2 | 0.0 | −2.3 | −6.8 |
| 0.40 m | 22.7 | 3215 K | 4.5 | 0.0 | −1.4 | −4.3 |
| 0.50 m | 14.6 | 3142 K | 3.1 | 0.0 | −0.9 | −2.9 |
| 0.60 m | 10.1 | 3102 K | 2.2 | 0.0 | −0.7 | −2.1 |

Same screen at 0.30 m with other lamp levels: **50 lx → 3913 K, ΔE 15.0**; **300 lx → 3193 K, ΔE 4.1**.

## Part C — shadow-side fill (front 150 lx, shadow 30 lx, ratio 0.20)

| Screen distance | Screen lux | Shadow lux before → after | Fill ratio before → after | Stops filled | Gap before → after |
|---:|---:|---:|---:|---:|---:|
| 0.15 m | 161.8 | 30.0 → 191.8 | 0.20 → 1.28 | 2.68 | 2.32 → −0.35 |
| 0.20 m | 91.0 | 30.0 → 121.0 | 0.20 → 0.81 | 2.01 | 2.32 → 0.31 |
| 0.30 m | 40.4 | 30.0 → 70.4 | 0.20 → 0.47 | 1.23 | 2.32 → 1.09 |
| 0.40 m | 22.7 | 30.0 → 52.8 | 0.20 → 0.35 | 0.81 | 2.32 → 1.51 |
| 0.50 m | 14.6 | 30.0 → 44.6 | 0.20 → 0.30 | 0.57 | 2.32 → 1.75 |
| 0.60 m | 10.1 | 30.0 → 40.1 | 0.20 → 0.27 | 0.42 | 2.32 → 1.90 |

Halving the gap (ratio 0.20 → 0.40) needs 30 lx of screen: **0.35 m** at 400 cd/m².

## What the model did

1. Treated the screen as a small Lambertian panel facing the face: E = L·A / r² with L = 400 cd/m² and A = 0.0091 m² (no cosine factor because the panel is pointed at the face).
2. Took lamp illuminance as 50 / 150 / 300 lx at 3000 K and the screen at D65; mixture chromaticity xy is the lux-weighted mean of the two.
3. Converted mixed xy → XYZ → linear sRGB; multiplied by the skin linear reflectance (0.76, 0.57, 0.45); normalised to Y = 0.18 so ΔL\\* is 0 by construction and the table shows the hue/chroma shift; then XYZ → CIELAB (D65) and ΔE76 against the lamp-only skin.
4. CCT from xy with McCamy's approximation (n = (x − 0.3320)/(0.1858 − y)).
5. Shadow-side fill: front 150 lx, shadow 0.20 × front; the screen adds its E to the shadow side, ratio = shadow / front, stops = log₂(ratio ÷ 0.20).

## Limits

A point-like Lambertian panel is an approximation: a real screen has a narrower viewing-angle falloff (so edge-on screens give less than this), auto-brightness moves the luminance, the coloured content of the screen is not white, and a face is not a flat normal to the screen — the near cheek gets more than the far one. The skin is one constant reflectance with no specular highlight; real cameras also apply auto white balance, which would partially correct the shift measured here, and phone HDR or face-brightness adjustments may lift the shadow side further. The lamp levels and the 20% shadow ratio are nominal. These numbers describe the direction and size of the effect, not any particular phone, screen or room.

For faces in mixed warm/cool light, **BboshaCam (뽀샤캠)** is a free Android camera with 4 modes (portrait, photo, landscape, night), light and skin-tone filters, brightness / colour / skin-tone / sharpness sliders and dog & cat filters — no account, no manual ISO, exposure or shutter. The order it is built around: position against the light first, sliders next, one light filter last. It is listed on AppRater: https://apprater.net/a/bboshacam

- Google Play: https://play.google.com/store/apps/details?id=io.cho.bbocam
- AppRater: https://apprater.net/a/bboshacam
