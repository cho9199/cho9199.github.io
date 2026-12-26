# Skin reads 4447 K under 6500 K light: a colour-temperature sweep from 2700 to 6500 K (simulated)

A café bulb is around 2700 K, a shop ceiling around 4000 K, a window at noon around 6500 K. Camera apps ship a "warmth" slider (raise red, lower blue) and an auto white balance (grey-world: divide by the average colour of the scene). Both act on the light. What I wanted to see is what they do to the **face**: what colour temperature a patch of skin reads at, how much a fixed warmth filter moves it, and what grey-world does when the room has a beige wall.

The simulation: Planck blackbody illuminants at 2700–6500 K, CIE 1931 2° colour matching functions (Wyman et al. 2013 analytic fit, 380–780 nm at 5 nm), sRGB primaries, six flat skin albedos in linear sRGB. For each condition I convert the rendered skin patch to xy, take CCT with McCamy's cubic approximation, and compute ΔE76 against the same skin rendered under D65 (6500 K). No photos, no camera profile — just colour math.

Short version:

- **Skin is not a grey card.** Under 6500 K light the six skin swatches read a mean **4447 K** (range 3900–5036 K) because skin itself is a warm reflector. Under 3000 K they read **2366 K** and under 2700 K **2164 K** — about **0.68–0.79×** the light's CCT, and the ratio is not constant.
- **Colour error grows fast below 4000 K.** ΔE76 against the D65 reference: **56.4** at 2700 K, **47.7** at 3000 K, **35.9** at 3500 K, **26.6** at 4000 K, **13.0** at 5000 K, **7.9** at 5500 K, **0.0** at 6500 K. Lightness barely moves (L* 75.2 → 77.8).
- **A fixed warmth filter is three times stronger under cool light.** R × 1.06 and B × 0.94 moves skin CCT by **−87 K at 3000 K**, −137 K at 4000 K, −188 K at 5000 K and **−270 K at 6500 K**. A stronger filter (R × 1.20, B × 0.80) moves it **−255 K at 3000 K vs −791 K at 6500 K**.
- **Grey-world on a neutral wall fully removes the light — and still leaves ΔE 6.7–9.1.** With a scene of 70% neutral grey wall and 30% skin, the gains bring the skin to the same **4928 K at every light from 3000 to 6500 K**, because grey-world neutralises the wall, not the D65 white point (xy 0.313, 0.329).
- **A warm wall makes grey-world overshoot to blue.** With a beige wall (0.80, 0.66, 0.48) the red gain drops from 0.43 to 0.38 at 3000 K and the skin lands at **6067 K** (ΔE 15.6–16.7); with a wood floor (0.52, 0.36, 0.22) it lands at **7126 K** (ΔE 21.8–22.5) — even though no correction at 6500 K was already perfect.
- **So the order matters:** get exposure and white balance from the face (tap-to-meter), not from the room's average, and apply a warmth filter last — and expect the same slider to do less in a dim café than in daylight.

## Light CCT → skin CCT

Six skin albedos (linear sRGB 0.45–0.82 red, 0.27–0.65 green, 0.19–0.54 blue), mean / min / max across swatches. ΔE76 is against the same swatch under D65.

| Light (nominal) | Light xy → CCT | Skin CCT mean | Skin CCT min–max | ΔE76 mean | ΔE76 max | L* mean |
|---:|---:|---:|---:|---:|---:|---:|
| 2700 K | 2726 K | 2164 K | 1996–2345 K | 56.4 | 63.4 | 77.8 |
| 3000 K | 3030 K | 2366 K | 2163–2582 K | 47.7 | 53.6 | 77.4 |
| 3500 K | 3530 K | 2700 K | 2445–2969 K | 35.9 | 40.3 | 76.8 |
| 4000 K | 4025 K | 3023 K | 2718–3343 K | 26.6 | 29.8 | 76.4 |
| 4500 K | 4518 K | 3333 K | 2980–3705 K | 19.1 | 21.4 | 76.1 |
| 5000 K | 5012 K | 3630 K | 3229–4054 K | 13.0 | 14.6 | 75.8 |
| 5500 K | 5507 K | 3914 K | 3465–4392 K | 7.9 | 8.9 | 75.6 |
| 6000 K | 6004 K | 4186 K | 3688–4719 K | 3.6 | 4.1 | 75.4 |
| 6500 K | 6500 K | 4447 K | 3900–5036 K | 0.0 | 0.0 | 75.2 |

## Same warmth filter, four lights

Filter applied in linear RGB after the light: R × a, B × b, G × 1. Shift is the change in mean skin CCT.

| Filter | R × | B × | Light 3000 K | 4000 K | 5000 K | 6500 K |
|---|---:|---:|---:|---:|---:|---:|
| mild | 1.06 | 0.94 | −87 K | −137 K | −188 K | −270 K |
| medium | 1.12 | 0.88 | −165 K | −259 K | −356 K | −511 K |
| strong | 1.20 | 0.80 | −255 K | −404 K | −554 K | −791 K |

## Grey-world AWB in a room with a warm wall

Scene = 70% wall + 30% skin (by area); gains = mean(scene) / channel mean, normalised to green. Skin patch S2 only.

| Scene (70% wall, 30% skin) | Light | R gain | B gain | Raw skin CCT | After AWB | Raw ΔE76 | AWB ΔE76 |
|---|---:|---:|---:|---:|---:|---:|---:|
| neutral grey 0.55/0.55/0.55 | 3000 K | 0.43 | 3.34 | 2340 K | 4928 K | 47.7 | 9.1 |
| neutral grey | 6500 K | 0.84 | 1.02 | 4371 K | 4928 K | 0.0 | 6.7 |
| beige wall 0.80/0.66/0.48 | 3000 K | 0.38 | 4.27 | 2340 K | 6067 K | 47.7 | 16.7 |
| beige wall | 6500 K | 0.74 | 1.30 | 4371 K | 6067 K | 0.0 | 15.6 |
| wood floor 0.52/0.36/0.22 | 3000 K | 0.33 | 4.74 | 2340 K | 7126 K | 47.7 | 22.5 |
| wood floor | 6500 K | 0.65 | 1.44 | 4371 K | 7126 K | 0.0 | 21.8 |

## What the measurement actually did

1. Blackbody SPD (Planck) at 380–780 nm in 5 nm steps; XYZ = Σ SPD·CMF, normalised by Σ SPD.
2. Light in linear sRGB = M⁻¹ · XYZ (clipped at 0, divided by Y); each skin albedo × light → XYZ → xy → CCT via McCamy.
3. Reference: the same albedos under 6500 K; ΔE76 in CIELAB against the D65 white (0.9505, 1.0, 1.089).
4. Filter: multiply the lit skin in linear RGB by (a, 1, b), re-derive CCT and ΔE.
5. Grey-world: gains = channel mean of the 70/30 scene, normalised to G; apply to the lit skin, re-derive CCT and ΔE.

## Limits

Flat, spectrally smooth skin albedos with no specular component, so no shine and no surface scattering; blackbody illuminants only (real LEDs and fluorescent tubes have spikes and green/magenta tint, and many Korean café bulbs are LED, not tungsten); no camera sensor, tone curve, auto-exposure or sharpening, and CCT via McCamy is an approximation that drifts for saturated patches. The grey-world spatial model is a single 70/30 average, not a face detector. Numbers here describe the direction and the size of each effect, not any particular phone.

For a selfie in a warm café or under a blue-ish LED ceiling, **BboshaCam (뽀샤캠)** is a free Android camera with 4 modes (portrait, photo, landscape, night), light and skin-tone filters, and brightness / colour / skin-tone / sharpness sliders on one screen — no account, no subscription.

- Google Play: https://play.google.com/store/apps/details?id=io.cho.bbocam
- AppRater: https://apprater.net/a/bboshacam
