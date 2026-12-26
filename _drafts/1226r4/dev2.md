# Glasses glare is a mirror: a ceiling LED at 45° lands in your lenses when you tilt your head back 22.5° — and 3° of yaw moves it off (synthetic)

Everyone who wears glasses knows the white disc: you take a selfie in a café, tilt your head back a little to catch the light, and both lenses light up like headlights. The fix people are told is "tilt your glasses down" or "turn your head". This post turns that into geometry: a flat lens plane, one point light, and the specular condition that decides where the reflection of a ceiling LED lands. The question is how much pitch and yaw puts that reflection into the camera, and how far you have to move to get it out again.

Setup: camera direction c = (0, 0, 1), a light at elevation e and azimuth a from the lens (a > 0 to the right), lens normal n from head pitch p and yaw y. The mirror reflection of the light off the lens is r = 2(n·l)n − l, and it glares into the camera when the angle γ between r and c is small. I call γ < 2.5° a hit and γ ≥ 5° "out". Fresnel reflectance for unpolarised light on glass (n = 1.52) is evaluated at the incidence angle θ = acos(n·l) at the centre of each glare zone.

Short version:

- **The glare pose is half the light angle.** For a light straight ahead at elevation e, glare is centred at pitch p = e/2: **15.0° for e = 30°, 22.5° for e = 45°**, and 30° for e = 60° (outside the ±25° sweep, so no hit at all). For a light off to the side at azimuth a, the centre is at yaw ≈ a/2: **14.0° for a = 30° (e = 30°), 12.2° for a = 30° (e = 45°), 27.5° for a = 60° (e = 30°), 24.5° for a = 60° (e = 45°)**.
- **The exact relation for a frontal light is γ = |e − 2p|.** With e = 45°, γ is 45.0° at p = 0°, 35.0° at 5°, 25.0° at 10°, 15.0° at 15°, 5.0° at 20° and 25°, and 0° at 22.5°.
- **The hit zone is narrow: about ±1° yaw by ±1–1.25° pitch.** In the 0.5° grid, γ < 2.5° only from yaw −1.0° to +1.0° and pitch 14.0–16.0° (e = 30°, a = 0), or 21.5–23.5° (e = 45°). It is **0.13–0.15% of the −40…40° × −25…25° pose grid** in every case.
- **Leaving the glare takes about 3°.** From the centre of each zone, **2.6–3.0° of yaw or 2.6–3.4° of pitch** pushes γ to 5°. At e = 45°, a = 30°, pitch 23°: γ is 20.9° at yaw 0°, 12.5° at 5°, 4.1° at 10°, 2.8° at 14° (just past the 12.2° centre), 13.0° at 20°, 30.0° at 30°.
- **Fresnel barely matters — the LED is just much brighter than the face.** At the glare poses the incidence angle is only **15.0–35.0°**, where glass reflects **4.27–4.57%** of unpolarised light (normal incidence 4.26%; 45° gives 5.30%, 70° 17.47%, 85° 61.49%). Glare is not a grazing-angle effect in this geometry: it is a 4% reflection of a source that is far brighter than a lit face, concentrated in a 1–2° window.
- **What this means for a selfie in front of a ceiling downlight.** Tilting the head back (pitch up) is the move that aims the mirror at the light: at e = 45°, a head pitched back 22° puts the lens reflection dead centre. The escape is not "tilt more" — it is **turn the head or body about 3–5° sideways, or lower the phone / step out from under the fixture**. A recessed downlight is not a point: a 10 cm LED at 3 m spans about 2°, which widens the hit zone roughly to the size of the 5° escape angle, so plan on 5–10° rather than 3°.

## The glare zones

Light elevation e, azimuth a (0 = directly in front of the camera, + = right), sweep of head yaw −40…40° and pitch −25…25° in 0.5° steps (12,800 poses):

| Light az / el | Glare centre yaw, pitch | Hit zone yaw | Hit zone pitch | Share of poses (γ < 2.5°) | Incidence θ | Fresnel R |
|---:|---:|---:|---:|---:|---:|---:|
| 0° / 30° | 0.0°, 15.0° | −1.0 … +1.0° | 14.0 … 16.0° | 0.13% | 15.0° | 4.27% |
| +30° / 30° | 14.0°, 15.5° | 13.0 … 15.0° | 14.5 … 16.5° | 0.14% | 20.6° | 4.29% |
| +60° / 30° | 27.5°, 17.2° | 26.5 … 28.5° | 16.0 … 18.5° | 0.15% | 32.3° | 4.47% |
| 0° / 45° | 0.0°, 22.5° | −1.0 … +1.0° | 21.5 … 23.5° | 0.13% | 22.5° | 4.30% |
| +30° / 45° | 12.2°, 23.0° | 11.0 … 13.5° | 22.0 … 24.0° | 0.15% | 26.4° | 4.35% |
| +60° / 45° | 24.5°, 24.8° | 23.5 … 25.5° | 24.5 … 25.0° | 0.06% | 35.0° | 4.57% |
| 0° / 60° | — | none | none | 0% | — | — |
| +30° / 60° | — | none (needs pitch ≈ 30°) | none | 0% | — | — |

Symmetric for negative azimuth (a = −30° gives the same zone mirrored: yaw −13.5 … −11.0°).

Escape from the centre of each zone to γ ≥ 5°:

| Light az / el | Yaw to escape | Pitch to escape |
|---:|---:|---:|
| 0° / 30° | 2.7° | 2.6° |
| +30° / 30° | 2.6° | 2.6° |
| +60° / 30° | 2.9° | 2.9° |
| 0° / 45° | 3.0° | 2.6° |
| +30° / 45° | 3.2° | 2.8° |
| +60° / 45° | 2.9° | 3.4° |

Fresnel reflectance of glass (n = 1.52), unpolarised, by incidence angle:

| θ | 0° | 15° | 30° | 45° | 55° | 60° | 65° | 70° | 75° | 80° | 85° |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| R | 4.26% | 4.27% | 4.41% | 5.30% | 7.28% | 9.25% | 12.40% | 17.47% | 25.67% | 39.09% | 61.49% |

## What the measurement actually did

1. Unit vectors: light l = (sin a cos e, sin e, cos a cos e); lens normal n = (sin y cos p, sin p, cos y cos p); camera c = (0, 0, 1).
2. Reflect r = 2(n·l)n − l, normalise, γ = acos(r·c).
3. Sweep a light over azimuth {0, +30, +60, −30}° × elevation {30, 45, 60}°; for each, sweep yaw −40…40° and pitch −25…25° in 0.5° steps and record poses with γ < 2.5°.
4. From the zone centre, step yaw (or pitch) by 0.1° until γ ≥ 5°.
5. Fresnel: s/p average for n1 = 1 → n2 = 1.52, evaluated at θ = acos(n·l) at the zone centre.

## Limits

Flat lens, no prescription curvature (a real −3 D lens is a curved mirror: the reflection is a small, distorted image of the light, not a point), no anti-reflective coating (which would cut R by roughly a factor of 3–5 at these angles), no lens thickness refraction, point light source, and the camera exactly at (0, 0, 1) rather than at an offset phone position. Head rotation about the eye centre approximates the lens plane; in reality a 10 cm lens offset moves the zone slightly. The Fresnel numbers are exact only for unpolarised light on an uncoated air–glass interface. Treat this as the first-order geometry — "pitch ≈ e/2, yaw ≈ a/2, escape ≈ 3°" — which is what the pose actually follows.

If you want a selfie in a café or a restaurant without the white disc in your glasses, **BboshaCam (뽀샤캠)** is a free Android camera with 4 modes (portrait, photo, landscape, night), light and skin-tone filters, and brightness / colour / skin-tone / sharpness sliders on one screen — no account, no subscription.

- Google Play: https://play.google.com/store/apps/details?id=io.cho.bbocam
- AppRater: https://apprater.net/a/bboshacam
