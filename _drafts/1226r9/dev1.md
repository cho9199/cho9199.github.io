# A curved bottle label squeezes a 5 mm character: how much width survives at 15-70 degrees off-centre (simulated)

When you photograph a Korean bottle, can, cup or jar label to read the small print with an OCR app, the text in the middle of the photo is fine and the text near the rim is not. The reason is simple geometry: the label is a cylinder, and a character sitting at an angle to the camera is seen edge-on, so its horizontal width is compressed while its height stays almost unchanged. I put exact numbers on that compression: how wide a character looks at 15, 30, 45, 60 and 70 degrees from the centre of a 66 mm can, an 80 mm cup and a 100 mm jar, seen from 100-500 mm.

Setup in one line: perspective projection of a vertical cylinder of radius R seen by a camera at distance D from the axis — u(theta) = f·R·sin(theta) / (D − R·cos(theta)), vertical scale = f / (D − R·cos(theta)); a 5 mm-high character (nominal width 5 mm, arc half-width d/2) centred at angle theta; working photo resized to 1600 px wide, so f = 1142 px; geometry only, no blur and no OCR.

Short version:

- **At the centre the character is the biggest — and the closer you stand, the bigger it is.** A 5 mm character on a 66 mm can (R = 33 mm) at 1600 px wide measures **48.7 px wide and 48.8 px tall at D = 150 mm, 34.2 px at 200 mm, 21.4 px at 300 mm and 12.2 px at 500 mm**. Pulling back for less curvature costs pixels at 1/D.
- **Width collapses faster than cos(theta).** On the can at D = 150 mm the projected width is **0.94 of the centre width at 15°, 0.77 at 30°, 0.53 at 45°, 0.28 at 60° and 0.11 at 70°** — the plain cosine would give 0.97 / 0.87 / 0.71 / 0.50 / 0.34. Because a character spans an arc, its far half turns away faster than a flat patch would.
- **Height barely moves.** The same rows keep **0.99 / 0.96 / 0.92 / 0.88 / 0.84** of the centre height at 15 / 30 / 45 / 60 / 70° (the surface is farther from the camera at the rim: D − R·cos(theta) grows). So a rim character does not get short — it gets **thin**.
- **The safe band for 70% width.** On the can (R = 33 mm): **±30.2° at D = 100 mm, ±34.7° at 150 mm, ±37.1° at 200 mm, ±39.7° at 300 mm, ±41.9° at 500 mm**. 50% width: ±41.3° / ±46.9° / ±49.9° / ±53.1° / ±55.7°. On the 100 mm jar (R = 50 mm) the 70% band is only **±24.0° at 100 mm, ±30.1° at 150 mm, ±33.4° at 200 mm, ±37.0° at 300 mm**. A wider container bends text away sooner.
- **Pixel thresholds on the working photo.** A 5 mm character on the can at 150 mm stays **≥24 px wide out to 47.4°, ≥16 px to 56.9° and ≥12 px to 61.7°**; at 200 mm **≥24 px to 36.9°, ≥16 px to 51.8°, ≥12 px to 58.8°**; at 300 mm the centre is only 21.4 px, so **≥16 px only to 36.0°** and ≥12 px to 49.2°. Standing at 200–300 mm and keeping the text line within **±35–40° of the centre** is the sweet spot: at 200 mm the character is still 34 px at the centre and 27 px at 30°, and the 70% band reaches ±37°.
- **The silhouette cuts the label at ±77° (can, 150 mm), ±70.5° (jar, 150 mm), ±60° (jar, 100 mm).** Text beyond about ±60° is not worth trying — the character is under a third of its width and almost at the edge-on wall of the cylinder.
- **Practical rule:** rotate the container instead of pulling the camera back. Hold **200–300 mm** from the label so the centre stays above 20 px, put the line you need within **±35°** of the middle of the frame (for cups and jars, ±30°), and if the text is at the rim, turn the bottle and take a second photo rather than reading the edge of the first.

## The can (R = 33 mm, 66 mm diameter) — projected size of a 5 mm character, 1600 px wide photo

| Angle from centre | D = 150 mm width px | width ratio | D = 200 mm width px | width ratio | D = 300 mm width px | width ratio |
|---:|---:|---:|---:|---:|---:|---:|
| 0° | 48.7 | 1.000 | 34.2 | 1.000 | 21.4 | 1.000 |
| 15° | 45.7 | 0.938 | 32.3 | 0.946 | 20.4 | 0.954 |
| 30° | 37.5 | 0.769 | 27.2 | 0.797 | 17.6 | 0.822 |
| 45° | 26.0 | 0.533 | 19.8 | 0.581 | 13.4 | 0.625 |
| 60° | 13.5 | 0.276 | 11.4 | 0.333 | 8.3 | 0.389 |
| 70° | 5.5 | 0.112 | 5.7 | 0.167 | 4.8 | 0.223 |

Height on the same rows (px, D = 150 mm): **48.8, 48.4, 47.0, 45.1, 42.8, 41.2** — ratios 1.000 / 0.990 / 0.964 / 0.924 / 0.876 / 0.843.

## Can vs cup vs jar — width ratio at D = 150 mm

| Angle | Can R = 33 mm | Cup R = 40 mm | Jar R = 50 mm |
|---:|---:|---:|---:|
| 15° | 0.938 | 0.930 | 0.917 |
| 30° | 0.769 | 0.744 | 0.702 |
| 45° | 0.533 | 0.491 | 0.427 |
| 60° | 0.276 | 0.228 | 0.160 |
| 70° | 0.112 | 0.067 | 0.008 |
| Silhouette (cut-off) | 77.3° | 74.5° | 70.5° |

The cut-off is where the surface turns edge-on: theta = arccos(R/D). For the jar at 150 mm (D/R = 3) the wall is reached at 70.5°, and a character centred at 70° is already 0.8% of its width — it has effectively vanished.

## How far from the centre can text sit? (70% / 50% of centre width)

| Container | D = 100 mm | D = 150 mm | D = 200 mm | D = 300 mm | D = 500 mm |
|---|---|---|---|---|---|
| Can (R 33) 70% | ±30.2° | ±34.7° | ±37.1° | ±39.7° | ±41.9° |
| Can (R 33) 50% | ±41.3° | ±46.9° | ±49.9° | ±53.1° | ±55.7° |
| Cup (R 40) 70% | ±27.6° | ±32.7° | ±35.5° | ±38.6° | ±41.2° |
| Cup (R 40) 50% | ±37.8° | ±44.4° | ±48.0° | ±51.7° | ±54.9° |
| Jar (R 50) 70% | ±24.0° | ±30.1° | ±33.4° | ±37.0° | ±40.2° |
| Jar (R 50) 50% | ±33.1° | ±41.1° | ±45.3° | ±49.8° | ±53.7° |

## Where the projected width falls under 24 / 16 / 12 px (5 mm character, 1600 px wide)

| Container | D = 150 mm | D = 200 mm | D = 300 mm |
|---|---|---|---|
| Can — 24 px | 47.4° (centre 48.7) | 36.9° (centre 34.2) | centre already 21.4 |
| Can — 16 px | 56.9° | 51.8° | 36.0° |
| Can — 12 px | 61.7° | 58.8° | 49.2° |
| Cup — 24 px | 46.5° (centre 51.9) | 37.3° (centre 35.7) | centre 21.9 |
| Cup — 16 px | 55.3° | 51.0° | 36.5° |
| Cup — 12 px | 59.8° | 57.6° | 48.8° |
| Jar — 24 px | 45.3° (centre 57.1) | 37.7° (centre 38.0) | centre already 22.8 |
| Jar — 16 px | 53.0° | 49.8° | 37.0° |
| Jar — 12 px | 57.0° | 55.9° | 48.3° |

The 12 / 16 / 24 px marks come from an earlier synthetic blur series for Hangul strokes (a character around 12–14 px tall after about 1.2 px of blur was where recognition started to fail), so treat them as orientation, not as an OCR guarantee.

## How the numbers were made

1. Placed the cylinder axis at the origin, camera at distance D on the perpendicular bisector; a surface point at angle theta is (R·sin theta, −R·cos theta) and its depth is D − R·cos theta.
2. Projected it: u(theta) = f·R·sin(theta)/(D − R·cos(theta)), and the vertical magnification at that point is f/(D − R·cos theta).
3. A character of height H = 5 mm and width 5 mm covers the arc d = H/R; its projected width is u(theta + d/2) − u(theta − d/2), and its height is H·f/(D − R·cos theta).
4. Divided width and height at each theta by the values at theta = 0; found the theta where the ratio first falls below 0.70 / 0.50 and where the width first falls below 24 / 16 / 12 px.
5. f = 2856 px for a 4000 px wide phone main camera (~70° horizontal field), scaled to a 1600 px wide working photo (f = 1142 px).

## Limits

Geometry only: no lens distortion, no blur, no resampling, no OCR. The character is treated as a square of side 5 mm; real Hangul strokes are thinner than the character cell, and thin strokes vanish before the cell does. The cylinder is assumed perfectly vertical and centred in the frame, while real labels are tilted, curved at the shoulders, and wrap in lines that bend upward toward the rim. The 1600 px width and f value are a stand-in for a generic phone; other phones and crops move the pixel rows up or down in proportion, but the ratios (which depend only on D/R and theta) stay the same. The thresholds are nominal. These numbers describe the size of the effect, not any particular app's recognition result.

For reading Korean labels from a photo, **Photo Read (포토리드)** is a free Android app that reads the text, translates it and reads it aloud in 4 languages (Korean, English, Chinese, Japanese), processed on the phone with the first language pack downloaded once; free with ads, no account, and Google Play «Data safety» says no data is collected or shared

- Google Play: https://play.google.com/store/apps/details?id=io.cho.photo_read
- TinyLaunch: https://www.tinylaunch.com/launch/33726-photo-read

This is a synthetic geometry model and not a reverse-engineered app pipeline.
