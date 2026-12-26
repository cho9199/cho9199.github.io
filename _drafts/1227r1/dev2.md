# A desk lamp 30 cm to the side and 20 cm forward gives the far cheek 0.57 of the light and a 4 cm nose shadow (simulated)

A desk lamp on the right edge of the desk is the most common light for an evening selfie at a table — and it lights one cheek far more than the other. The lamp is not in front of the face, it is beside it and a little forward, so two things happen at once: the far cheek is farther from the lamp and sees it at a steeper angle, and the nose throws a shadow across it. I put the geometry on a point-source model: irradiance on a face plane at lateral offset d, forward distance f and lamp height h, for two cheek points at ±4 cm, plus the lateral nose shadow (nose protrusion 2.5 cm).

Setup in one line: face centre 42 cm above the desk, vertical face plane with normal (0,0,1) toward the phone; lamp head at (d, h − 42, f) cm from the face centre; E(x) = cos(theta) / r² in relative units (x = +4 cm near cheek, −4 cm far cheek, same height); lateral nose shadow s = 2.5 · (d + 4) / f cm; geometry only, no lamp spectrum, no bounce light, no sensor model.

Short version:

- **At the usual desk spot the far cheek gets 0.57–0.76 of the near cheek.** With the lamp 30 cm to the side, 20 cm forward and 40 cm high: ratio **1.74× (0.80 stops)** — the far cheek receives 0.57 of the near cheek. At 40 cm to the side / 40 cm forward it is **1.35× (0.43 stops)**; at 60 cm to the side / 40 cm forward, **1.32×**.
- **Bringing the lamp closer to the face plane makes the split worse, not better.** At 30 cm to the side: 1.33× at 40 cm forward, 1.49× at 30 cm, 1.74× at 20 cm, 1.89× at 15 cm and 2.05× (1.04 stops) at 10 cm. At 20 cm to the side, 10 cm forward: **2.60× (1.38 stops)**.
- **The side position also costs total light.** At d = 40, f = 40, h = 40 the near cheek reads 2.56 units (the model's relative scale); moving the lamp 10 cm forward of the face raises the near-cheek value to only 1.91 (it is farther from the face), and the far cheek falls to 1.09. Moving the lamp to the phone axis (d = 0, h = 45, f = 40) gives **6.20 units on both cheeks — 2.4× the near cheek of the side position — with ratio 1.00**.
- **The nose shadow is what makes the far cheek look "half dark".** With a 2.5 cm nose: at 30 cm lateral / 20 cm forward the shadow is **4.2 cm**, reaching the far cheek centre (4 cm from the nose). It reaches the far eye corner (≥5 cm) when the forward distance is under **12 cm (d = 20), 17 cm (d = 30) or 22 cm (d = 40)** — i.e. when the lamp is basically beside the face, not in front. At d = 40, f = 10 the shadow is 11.0 cm; at d = 30, f = 40 it is 2.1 cm and stays on the nose.
- **Lamp height changes the direction, not the left–right ratio.** At d = 40, f = 40 the ratio stays 1.31–1.35 across h = 25–60 cm, but the light comes from **−12.6° (below the eye line) at h = 30 cm, −2.1° at h = 40, +8.5° at h = 50 and +18.5° at h = 60**. At 30 cm high and 20 cm forward the lamp sits **31° below** the eye line — lit from under the chin and nose.
- **Practical rule:** for a table selfie, put the lamp in front of the phone axis (0–10 cm lateral) and at face height or a little above (h ≈ 45–50 cm, f ≈ 30–40 cm): ratio 1.00–1.15 and about 2–4× more light on the face than from the corner. If the lamp has to sit at the side, expect the far cheek to be about half a stop to a stop darker and lift brightness / skin tone in the app instead of leaning closer to the lamp.

## Lateral distance (lamp 40 cm high, 40 cm forward)

| Lamp lateral d | Near cheek (rel.) | Far cheek (rel.) | Ratio near/far | Stops | Nose shadow |
|---:|---:|---:|---:|---:|---:|
| 10 cm | 6.02 | 5.24 | 1.15 | 0.20 | 0.9 cm |
| 20 cm | 4.99 | 3.93 | 1.27 | 0.34 | 1.5 cm |
| 30 cm | 3.67 | 2.76 | 1.33 | 0.41 | 2.1 cm |
| 40 cm | 2.56 | 1.90 | 1.35 | 0.43 | 2.8 cm |
| 60 cm | 1.23 | 0.93 | 1.32 | 0.40 | 4.0 cm |
| 80 cm | 0.63 | 0.50 | 1.27 | 0.35 | 5.3 cm |
| 100 cm | 0.36 | 0.29 | 1.23 | 0.30 | 6.5 cm |

## Lateral × forward grid (lamp 40 cm high) — ratio, stops, nose shadow

| d \ f | 10 cm | 15 cm | 20 cm | 30 cm | 40 cm |
|---|---:|---:|---:|---:|---:|
| 20 cm | 2.60 (1.38) 6.0 cm | 2.14 (1.10) 4.0 cm | 1.81 (0.86) 3.0 cm | 1.44 (0.53) 2.0 cm | 1.27 (0.34) 1.5 cm |
| 30 cm | 2.05 (1.04) 8.5 cm | 1.89 (0.92) 5.7 cm | 1.74 (0.80) 4.2 cm | 1.49 (0.57) 2.8 cm | 1.33 (0.41) 2.1 cm |
| 40 cm | 1.76 (0.81) 11.0 cm | 1.69 (0.76) 7.3 cm | 1.61 (0.69) 5.5 cm | 1.47 (0.55) 3.7 cm | 1.35 (0.43) 2.8 cm |

Bold values in the text: 2.60 at d20/f10, 1.74 at d30/f20, 2.05 at d30/f10, 1.35 at d40/f40. Nose shadow ≥ 4 cm (far cheek centre) is reached up to f ≈ 2.5·(d+4)/4: d20 → 15 cm, d30 → 21 cm, d40 → 27.5 cm; ≥ 5 cm (eye corner) up to f = 0.5·(d+4): 12.0 / 17.0 / 22.0 cm.

## Forward distance at d = 40, h = 40

| Forward f | Ratio | Stops | Near cos | Far cos |
|---:|---:|---:|---:|---:|
| 10 cm | 1.76 | 0.81 | 0.27 | 0.22 |
| 15 cm | 1.69 | 0.76 | 0.38 | 0.32 |
| 20 cm | 1.61 | 0.69 | 0.49 | 0.41 |
| 25 cm | 1.54 | 0.62 | 0.57 | 0.49 |
| 30 cm | 1.47 | 0.55 | 0.64 | 0.56 |
| 40 cm | 1.35 | 0.43 | 0.74 | 0.67 |
| 60 cm | 1.20 | 0.27 | 0.86 | 0.81 |

## Lamp height at d = 40, f = 40 — ratio and vertical angle of the light

| Lamp height above desk | Ratio | Vertical angle from the eye line |
|---:|---:|---:|
| 25 cm | 1.32 | −17.5° (from below) |
| 30 cm | 1.33 | −12.6° |
| 35 cm | 1.34 | −7.4° |
| 40 cm | 1.35 | −2.1° |
| 45 cm | 1.35 | +3.2° |
| 50 cm | 1.34 | +8.5° |
| 60 cm | 1.31 | +18.5° (from above) |

## Moving the lamp to the front

| Position (d, h, f) | Ratio | Near cheek | Far cheek |
|---|---:|---:|---:|
| 40, 40, 40 (corner) | 1.35 | 2.56 | 1.90 |
| 20, 45, 40 | 1.27 | 4.97 | 3.92 |
| 10, 45, 40 | 1.15 | 6.00 | 5.22 |
| 0, 45, 40 | 1.00 | 6.20 | 6.20 |
| 20, 50, 30 | 1.42 | 7.04 | 4.96 |
| 0, 50, 30 | 1.00 | 10.02 | 10.02 |

Relative units: the constant (lamp intensity) is arbitrary; compare rows, not absolute values.

## How the numbers were made

1. Put the face centre at (0, 0, 0) with the normal toward the phone (0, 0, 1); the lamp head at (d, h − 42, f); cheek points at (+4, 0, 0) and (−4, 0, 0).
2. For each point: light vector L = lamp − point, r = |L|, cos(theta) = Lz / r, E = cos(theta) / r² (reported ×10⁴).
3. Ratio = E(near cheek) / E(far cheek); stops = log2(ratio).
4. Nose shadow s = p · (d − x) / f with p = 2.5 cm and x = −4 cm (far cheek); compare with 4 cm (cheek centre) and 5 cm (eye corner).
5. Vertical angle = arcsin((h − 42) / r) at the near cheek — negative means the lamp is below the eye line.
6. Scanned d = 10–100 cm, f = 10–60 cm, h = 25–60 cm.

## Limits

Point source with no shade or reflector: a real desk lamp has a cone of shadow from its shade, a bright underside and sometimes a second wall reflection, all ignored here. The face is a flat vertical plane — no curvature of the cheeks, no nose curvature, no chin. The nose shadow is a simple ray length and does not model the soft penumbra, skin scattering or the nose's own shadow on the cheekbone. No colour temperature, no specular sheen, no ambient room light, no phone-screen fill, no camera metering. A real photo of the same desk will differ in absolute numbers; the ratios and the shadow thresholds show the size and direction of the effect.

For a table selfie under one lamp, **BboshaCam (뽀샤캠)** is a free Android camera with 4 modes (portrait, photo, landscape, night), light and skin-tone filters, dog & cat filters, and brightness, colour, skin-tone and sharpness sliders on the same screen — no manual ISO, exposure or shutter; free with ads, no account, and Google Play «Data safety» says no data is collected or shared

- Google Play: https://play.google.com/store/apps/details?id=io.cho.bbocam
- AppRater: https://apprater.net/a/bboshacam

This is a synthetic geometry model and not a reverse-engineered app pipeline.
