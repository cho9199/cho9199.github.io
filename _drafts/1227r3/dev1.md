# A translucent umbrella over a Hangul sign: 30% scatter cuts stroke contrast to 7:1 from 16:1 (simulated)

On a rainy day a Korean pharmacy sign, a menu board or a bus-stop notice is often photographed through a clear or milky umbrella canopy. The canopy does two things to the image: it scatters a share of the light evenly across the frame (veiling glare) and it blurs the edges. I rendered one line of Hangul on a light sign, modelled the film as out = (1 − s) · img + s · mean(img) for a diffuse scatter share s from 0 to 0.6, applied Gaussian blur 0, 0.8 or 1.2 px, added sensor noise (sigma 4 code values) and saved JPEG quality 80, then measured stroke depth, the WCAG contrast ratio and Otsu thresholding against the ground-truth ink mask. No OCR engine is run — this is a synthetic image measurement.

Setup in one line: 1600 × 200 px canvas, light background 235 and dark ink 30; one line of Hangul and digits ("약국 영업시간 09:00-21:00 · 2층") in Noto Sans KR at 32 px (ink mask 1,275 pixels, bbox x 43–462, y 82–109); film scatter s = 0, 0.05, 0.10, 0.15, 0.20, 0.30, 0.40, 0.50, 0.60 added against the scene mean (234.2); Gaussian blur 0 / 0.8 / 1.2 px; Gaussian noise sigma 4; JPEG q80; background = median outside the mask, ink = 5th percentile inside the mask (text is dark here), depth = background − ink, contrast = WCAG ratio of those two sRGB values, and an Otsu threshold's recall / precision against the unblurred mask.

Short version:

- **Scatter costs contrast faster than it costs depth.** With no blur, raising scatter from 0 to 0.30 takes stroke depth from 220 to 158 code values (−23 % after noise) but the WCAG contrast ratio from 16.08:1 to 7.14:1 — a 2.3× loss. At 0.50 the ratio is 3.83:1 (4.2× down) and at 0.60 it is 2.83:1 (5.7× down).
- **A milky canopy at 0.5 scatter and only 0.8 px of blur leaves 69 code values of depth and a 2.05:1 ratio** — in the frame that is already what a 1.2 px blur does on its own without any film (94 code values, 2.80:1).
- **Blur alone is the other half of the damage.** At scatter 0, blur 0.8 px reduces depth from 220 to 136 (0.66 of clean) and the ratio from 16.08 to 5.07; blur 1.2 px leaves 94 (0.46) and 2.80.
- **Otsu recall stays at 1.00 through scatter 0.60 at every blur** — the strokes are still in the image; what collapses is precision (the halo around a blurred stroke is counted as ink: 0.50–0.59 at 0.8 px, 0.34 at 1.2 px) and, at scatter 0.60 with 1.2 px blur, precision drops to 0.02 — the threshold floods the background.
- **The scene behind the sign changes the veil.** A bright daytime street (scene mean 200) at scatter 0.30 leaves a 3.02:1 ratio; a dark night street (mean 45) at the same scatter leaves 3.76:1 — the same film is easier to see through when the surround is dark, because the veil it adds is darker.
- **Practical rule:** wipe the canopy, get the sign closer to fill the frame, and hold the umbrella so the bright sky or street lamp is not in the shot — the veil is the frame's average light, not the sign's.

## Stroke depth and WCAG contrast by scatter and blur

| Blur | Scatter | Background | Ink (5th pct) | Depth | Depth vs clean | WCAG ratio | Otsu recall | Otsu precision |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 0.00 | 235.0 | 15.0 | 220.0 | 1.07 | 16.08 | 0.998 | 1.000 |
| 0.0 | 0.05 | 234.0 | 25.0 | 209.0 | 1.02 | 14.61 | 0.998 | 1.000 |
| 0.0 | 0.10 | 234.0 | 35.0 | 199.0 | 0.97 | 13.06 | 0.999 | 1.000 |
| 0.0 | 0.15 | 234.0 | 45.0 | 189.0 | 0.92 | 11.45 | 0.999 | 1.000 |
| 0.0 | 0.20 | 234.0 | 54.0 | 180.0 | 0.88 | 10.04 | 0.999 | 1.000 |
| 0.0 | 0.30 | 234.0 | 76.0 | 158.0 | 0.77 | 7.14 | 0.999 | 1.000 |
| 0.0 | 0.40 | 233.0 | 97.0 | 136.0 | 0.66 | 5.10 | 0.999 | 1.000 |
| 0.0 | 0.50 | 234.0 | 117.0 | 117.0 | 0.57 | 3.83 | 0.999 | 1.000 |
| 0.0 | 0.60 | 234.0 | 139.0 | 95.0 | 0.46 | 2.83 | 0.997 | 1.000 |
| 0.8 | 0.00 | 234.0 | 98.0 | 136.0 | 0.66 | 5.07 | 1.000 | 0.594 |
| 0.8 | 0.10 | 233.0 | 110.0 | 123.0 | 0.60 | 4.20 | 1.000 | 0.521 |
| 0.8 | 0.20 | 233.0 | 124.0 | 109.0 | 0.53 | 3.44 | 1.000 | 0.495 |
| 0.8 | 0.30 | 233.0 | 138.0 | 95.0 | 0.46 | 2.84 | 1.000 | 0.492 |
| 0.8 | 0.40 | 233.0 | 149.0 | 84.0 | 0.41 | 2.47 | 1.000 | 0.486 |
| 0.8 | 0.50 | 233.0 | 164.0 | 69.0 | 0.34 | 2.05 | 1.000 | 0.501 |
| 0.8 | 0.60 | 233.0 | 177.0 | 56.0 | 0.27 | 1.77 | 0.999 | 0.475 |
| 1.2 | 0.00 | 234.0 | 140.0 | 94.0 | 0.46 | 2.80 | 1.000 | 0.335 |
| 1.2 | 0.30 | 233.0 | 167.0 | 66.0 | 0.32 | 1.98 | 1.000 | 0.339 |
| 1.2 | 0.50 | 233.0 | 187.0 | 46.0 | 0.22 | 1.58 | 1.000 | 0.340 |
| 1.2 | 0.60 | 233.0 | 194.0 | 39.0 | 0.19 | 1.47 | 1.000 | 0.016 |

"Depth vs clean" divides by the 205 code-value difference of the clean render (235 − 30); the measured 220 at scatter 0 is above 1.0 because the 5th percentile of the noisy, JPEG-compressed ink mask dips below 30. Contrast is the WCAG relative-luminance ratio between the background median and the ink value.

## Why the contrast ratio falls faster than the depth

Scatter adds the same amount to every pixel — about s × 234 code values here. The background (235) is already near white, so the veil barely moves it (235 → 234). The dark ink (30) sits far below the scene mean, so the same veil lifts it: (1 − s) · 30 + s · 234 is 91 at scatter 0.30 and 132 at 0.50 before blur, and the 5th-percentile ink value after blur, noise and JPEG measures 76 and 117. Depth is a difference and loses only the direct part, (1 − s); contrast is a ratio of two luminances after sRGB linearisation, and the bottom term rises toward the top term much faster. That is why a canopy that looks "only a bit hazy" can drop a sign from 16:1 to around 5:1.

## Day street versus night street — the veil is the scene mean

Same sign, blur 0.8 px, scatter 0–0.50; only the frame's average luminance changes (a bright daytime street at mean 200 versus a dark night street at mean 45).

| Scene mean | Scatter 0.00 | Scatter 0.20 | Scatter 0.30 | Scatter 0.40 | Scatter 0.50 |
|---|---:|---:|---:|---:|---:|
| Day street (200) depth / ratio | 137 / 5.15 | 110 / 3.59 | 96.3 / 3.02 | 82.0 / 2.52 | 69.0 / 2.16 |
| Night street (45) depth / ratio | 136 / 5.07 | 110 / 4.21 | 97.0 / 3.76 | 84.0 / 3.31 | 70.0 / 2.81 |

At scatter 0.30 the daytime frame is at 3.02:1 while the night frame is at 3.76:1, and at 0.50 the gap is 2.16 against 2.81. Point the umbrella so that a lit shop window, a white car or the sky is not filling the frame and the film adds less veil.

## How the numbers were made

1. Rendered the ink mask from Noto Sans KR 32 px on a 1600 × 200 canvas (ink mask 1,275 pixels); the same mask is ground truth for every row.
2. Built the clean image: 235 everywhere, 30 inside the mask; scene mean 234.2.
3. Applied the film: out = (1 − s) · img + s · scene_mean for each scatter value.
4. PIL GaussianBlur(radius b) when b > 0; added Gaussian noise sigma 4; clipped to 0–255; saved JPEG quality 80 and reloaded.
5. For each frame: background = median outside the mask; ink = 5th percentile inside the mask; depth = background − ink; contrast = WCAG ratio of the two values.
6. Otsu threshold on the histogram; "found" = pixels below the threshold (dark text); recall = found ∩ mask / mask; precision = found ∩ mask / found.
7. The day/night lane changes only the scene mean used in step 3 (200 or 45) and keeps blur 0.8 px.

## Limits

Synthetic render: one font and size (Noto Sans KR 32 px), one line of Hangul and digits, a flat light background, an ideal uniform veil (a real rain-covered canopy scatters unevenly and adds droplets of its own), no lens distortion, no auto white balance, no demosaicing, no denoise, no low-light noise model beyond the flat sigma 4. Otsu is the simplest global threshold and is not what any particular OCR engine uses. The scatter share s is a model parameter, not a measured property of any specific umbrella — vinyl canopies run from nearly clear to milky, and a wet surface adds specular glare on top. The numbers say how much stroke contrast the film leaves behind, not what any app will output from a given photo.

For reading Korean signs, pharmacy hours and notices from a photo, **Photo Read (포토리드)** is a free Android app that reads the text in the photo, translates it and reads it aloud in 4 languages (Korean, English, Chinese, Japanese), processed on the phone with the first language pack downloaded once; free with ads, no account, and Google Play «Data safety» says no data is collected or shared.

- Google Play: https://play.google.com/store/apps/details?id=io.cho.photo_read
- TinyLaunch: https://www.tinylaunch.com/launch/33726-photo-read

This is a synthetic image measurement and not a reverse-engineered app pipeline.
