# A downlight 2.2 m up puts 0.38 of its floor light on a face — and shadows 72% of the eye at the best spot (simulated)

Small rooms in Korea — gosiwon rooms, officetels, cafés, fitting rooms, library reading rooms — often have a ceiling at 2.2–2.5 m with one recessed LED downlight. The light is aimed at the floor; a face is vertical. So standing directly under the downlight leaves the face dark while the floor burns, and moving a step forward gets light on the face but puts the eye socket into the shadow of the brow. I modelled the geometry for one 7 W downlight (600 lm in a 60° beam, 713 cd) at ceiling heights 2.2, 2.5, 2.8 and 3.0 m with the eye at 1.60 m.

Setup in one line: face as a vertical plane, eye height 1.60 m, downlight at horizontal distance r in front of the face and d = Hc − 1.60 m above eye level; illuminance on the face from a point source E = I·r / (r² + d²)^1.5 (zero directly under the light, because the incidence cosine on a vertical face is 0); brow ridge 1.5 cm above the eye centre protruding 1.2 cm, eye opening ±0.45 cm, shadow boundary y_b = 1.5 − 1.2·tan(alpha) cm for elevation alpha.

Short version:

- **Straight under a downlight the face gets nothing.** At r = 0 the cosine to a vertical face is 0, while the floor directly below gets **1,981 lx** at 2.2 m (I/d² = 713/0.36). A face at r = 0.2 m, 2.2 m ceiling, gets **564 lx** — 0.285 of the floor value — and **100% of the eye opening is in brow shadow**.
- **The best spot is always at 54.7° elevation, r = d/√2.** For a 2.2 m ceiling that is **r = 0.424 m** (42 cm in front of the light): face **762 lx**, which is **0.385 of the floor-under value** (cos·sin² at 54.7°). Same angle for every ceiling; only the distance and the level change.
- **Lower ceilings give much more face light — with the same lamp.** Best-spot face illuminance: **762 lx at 2.2 m, 339 lx at 2.5 m, 191 lx at 2.8 m, 140 lx at 3.0 m** (d = 0.6 / 0.9 / 1.2 / 1.4 m, scaling as 1/d²). Going from a 3.0 m ceiling to 2.2 m multiplies the face light by 5.4.
- **But the best spot is also the worst spot for the eyes.** At 54.7° elevation the brow shadow boundary sits 0.19 cm below the eye centre: **72% of the eye opening is shadowed** (2.2 m ceiling, r = 0.424 m). Step forward to r = 0.6 m (45°) and the shadow drops to **17%** while the face still gets **700 lx** (0.354); at r = 0.8 m (36.9°) the eye is **0%** shadowed and the face **570 lx** (0.288).
- **Two thresholds from the brow model.** No eye shadow at all when elevation **alpha ≤ 41.2°** (tan alpha ≤ 0.875); the whole eye opening is shadowed when **alpha ≥ 58.4°** (tan alpha ≥ 1.625). In a 2.2 m room, 45° is **0.60 m** from the light, 41.2° is **0.69 m**, and 36.9° is **0.80 m** — stepping 60–80 cm in front of the fixture clears the eyes completely.
- **Low ceilings are top-heavy.** With the light at the 2.2 m best spot the face is uneven: forehead **1.40×** the cheek, eye 1.10×, cheek 1.00, mouth 0.88, chin 0.73. At the 2.8 m best spot the same face is much flatter: forehead 1.18×, chin 0.85×. So a low ceiling does not only make the face bright or dark — it makes the forehead hot and the chin dim.
- **Practical rule:** with a ceiling downlight, do not stand under it; stand so the light is **45° or less above eye level (at least 0.6 m in front of the fixture at 2.2 m, 0.7–0.8 m is safer)**, which still gives 0.29–0.35 of the floor light on the face and leaves the eyes clear. If the light is right above the head, turn on a second source from the side or the front rather than raising brightness: the downlight puts zero frontal light on a vertical face.

## A 2.2 m ceiling — a 7 W downlight (713 cd) at horizontal distance r in front of the face

| r (m) | Elevation | Face lux | Face ÷ floor-under (1,981 lx) | Brow-shadow boundary (cm) | Eye opening shadowed |
|---:|---:|---:|---:|---:|---:|
| 0 | 90.0° | 0.0 | 0.000 | — | 100% |
| 0.20 | 71.6° | 563.7 | 0.285 | −2.10 | 100% |
| 0.30 | 63.4° | 708.6 | 0.358 | −0.90 | 100% |
| 0.424 | 54.8° | 762.3 | 0.385 | −0.20 | 72% |
| 0.60 | 45.0° | 700.2 | 0.354 | +0.30 | 17% |
| 0.80 | 36.9° | 570.4 | 0.288 | +0.60 | 0% |
| 1.00 | 31.0° | 449.6 | 0.227 | +0.78 | 0% |
| 1.20 | 26.6° | 354.3 | 0.179 | +0.90 | 0% |
| 1.50 | 21.8° | 253.6 | 0.128 | +1.02 | 0% |

A negative boundary is below the eye centre (more shadow); a positive one is above it.

## Ceiling height comparison — the same lamp, each at its own best spot (r = d/√2, 54.7°)

| Ceiling | d = Hc − 1.60 m | Best r | Best face lux | Floor directly under the light | Face ÷ floor at best | Eye shadowed at best |
|---:|---:|---:|---:|---:|---:|---:|
| 2.2 m | 0.60 m | 0.424 m | 762.3 | 1,980.6 | 0.385 | 72% |
| 2.5 m | 0.90 m | 0.636 m | 338.8 | 880.2 | 0.385 | 72% |
| 2.8 m | 1.20 m | 0.849 m | 190.6 | 495.1 | 0.385 | 72% |
| 3.0 m | 1.40 m | 0.990 m | 140.0 | 363.8 | 0.385 | 72% |

The ratio 0.385 is constant (cos alpha · sin² alpha peaks at 54.7°); what changes is the 1/d² level and the distance r at which it happens.

## Elevation scan — incidence and the brow shadow

| Elevation alpha | cos (incidence on the face) | Face ÷ floor-under | Shadow boundary (cm) | Eye opening shadowed |
|---:|---:|---:|---:|---:|
| 90° | 0.000 | 0.000 | below the eye | 100% |
| 80° | 0.174 | 0.168 | −5.31 | 100% |
| 70° | 0.342 | 0.302 | −1.80 | 100% |
| 60° | 0.500 | 0.375 | −0.58 | 100% |
| 54.7° | 0.578 | 0.385 | −0.19 | 72% |
| 50° | 0.643 | 0.377 | +0.07 | 42% |
| 45° | 0.707 | 0.354 | +0.30 | 17% |
| 40° | 0.766 | 0.317 | +0.49 | 0% |
| 30° | 0.866 | 0.217 | +0.81 | 0% |
| 20° | 0.940 | 0.110 | +1.06 | 0% |

The face light peaks near 54.7° but the eye only clears below 41.2°. 45° is the compromise: 0.354 of the floor light and 17% eye shadow.

## Top-to-bottom falloff on the face (light at the best spot)

| Point of the face | 2.2 m ceiling (r = 0.424 m) | vs cheek | 2.8 m ceiling (r = 0.849 m) | vs cheek |
|---|---:|---:|---:|---:|
| Forehead (+7 cm) | 966.8 lx | 1.40 | 214.4 lx | 1.18 |
| Eye (0) | 762.3 lx | 1.10 | 190.6 lx | 1.05 |
| Cheek (−3 cm) | 690.4 lx | 1.00 | 181.3 lx | 1.00 |
| Mouth (−7 cm) | 606.5 lx | 0.88 | 169.8 lx | 0.94 |
| Chin (−13 cm) | 502.6 lx | 0.73 | 154.1 lx | 0.85 |

## How the numbers were made

1. Took the eye at 1.60 m and the face as a vertical plane; a downlight at ceiling Hc has d = Hc − 1.60 m above eye level and horizontal offset r.
2. Face illuminance E = I·r/(r² + d²)^1.5 with I = 713 cd (600 lm in a 60° beam: 2π(1 − cos 30°)); the floor value directly under the light is I/d².
3. Maximised E over r: r = d/√2, elevation atan(√2) = 54.7°, E_max = 0.385·I/d².
4. Brow model: brow ridge 1.5 cm above the eye centre protruding 1.2 cm; a ray from the ridge edge toward a light at elevation alpha meets the eye plane at y = 1.5 − 1.2·tan(alpha) cm. The eye opening is ±0.45 cm; the fraction of it above that line is shadowed.
5. Face profile: the same E formula at cheek/eye/forehead heights (offset dy changes d to d − dy) with r fixed at the best spot.

## Limits

A point source with a uniform 60° beam, a flat vertical face, and a 2D brow ridge are approximations. Real downlights have a narrower beam and a cosine-ish intensity profile (so the peak and the levels shift), the face is not a plane, the brow and nose shadows are 3D, and skin bounces light into the socket (fill), which would reduce the shadow percentages below the geometric values. No specular highlight, no camera exposure or tone curve, and ceiling reflections are ignored. The 1.5 cm / 1.2 cm brow and the 713 cd lamp are nominal. These numbers describe the direction and size of the effect, not any particular room or fixture.

For selfies under a ceiling downlight, **BboshaCam (뽀샤캠)** is a free Android camera with 4 modes (portrait, photo, landscape, night), light and skin-tone filters, brightness / colour / skin-tone / sharpness sliders and dog & cat filters — no account, no manual ISO, exposure or shutter, processed on the phone. The order it is built around: position against the light first (45° or less above the eyes), sliders next, one light filter last.

- Google Play: https://play.google.com/store/apps/details?id=io.cho.bbocam
- AppRater: https://apprater.net/a/bboshacam

This is a synthetic geometry model and not a reverse-engineered app pipeline.
