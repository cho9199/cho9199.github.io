# Pale grey text on a white care label: how much contrast survives blur and JPEG before on-device OCR (simulated)

Korean clothing labels are often printed in pale grey on a white or off-white tag: washing instructions, fibre content, a small caution line. The text is there, the photo looks "fine" on the phone screen, and the OCR app still comes back with half a line. The usual suspect is focus — a little softness plus JPEG turns thin pale strokes into a light wash. I rendered a real line of Hangul in Noto Sans KR at 26 px on a 1600 px wide canvas (ink height 22 px), in seven grey levels from dark grey to barely-there, and measured what is left of the stroke contrast after a Gaussian blur (radius 0, 0.5, 0.8, 1.2, 1.6 px) and a JPEG round trip at quality 80.

Setup in one line: 1600 × 160 px grayscale canvas, background code value 240 (off-white fabric), one line of Hangul ("찬물 세탁 · 표백 금지 · 그늘에서 건조") drawn at 26 px in grey 60–215; blur by PIL GaussianBlur(radius); JPEG quality 80; measured the 5th-percentile code value inside the ground-truth ink mask (stroke centre), the background median, WCAG contrast ratio between them, and an Otsu threshold's recall/precision against the unblurred ink mask. No OCR engine is run.

Short version:

- **The starting contrast is already low.** Against background 240, text in grey 60 is 9.68:1 (WCAG), 90 is 6.05:1, 120 is 3.87:1, 150 is 2.60:1, 180 is 1.82:1, 200 is 1.47:1 and 215 is 1.26:1. A pale label sits at **1.3–1.8:1 before any blur**.
- **Blur scales the stroke depth down by roughly the same fraction for every grey.** Compared with the sharp render, the stroke depth (background minus 5th-percentile ink) keeps **0.79–0.85 at radius 0.8 px, 0.58–0.60 at 1.2 px and 0.46–0.50 at 1.6 px**. At radius 0.5 px it is still 1.00–1.06 (JPEG ringing makes sharp strokes slightly deeper than the flat grey).
- **So a 1.82:1 label becomes 1.45:1 at 0.8 px and 1.31:1 at 1.2 px.** Measured contrast at the stroke centre for grey 180: **1.86 (sharp) → 1.67 → 1.45 → 1.31 → 1.24**. For grey 200: **1.51 → 1.37 → 1.28 → 1.19 → 1.15**; for grey 215: **1.28 → 1.21 → 1.17 → 1.12 → 1.10**.
- **In code values the numbers are small.** Stroke depth for grey 180: **62 → 52 → 39 → 29 → 23** (0 / 0.5 / 0.8 / 1.2 / 1.6 px). Grey 200: **43 → 33 → 26 → 19 → 15**. Grey 215: **26 → 21 → 17 → 12 → 10**. Even the darkest grey 60 falls from **185 to 69** at 1.6 px.
- **A global threshold still finds the ink — and spills.** Otsu recall of the ground-truth ink mask stays at 0.99–1.00 almost everywhere, but precision (how much of what the threshold calls "ink" is actually ink) for grey 180 drops **0.94 → 0.83 → 0.48 → 0.34 → 0.29**; for grey 60 **0.94 → 0.84 → 0.61 → 0.33 → 0.28**. The blurred halo is labelled as text, and neighbouring strokes merge. High recall here is not good news: a threshold that always divides the image in two will always pick something.
- **Practical rule:** for a pale label, contrast is the first thing to fix, not the threshold. Dark text on white (grey 60–90) keeps 3.7–6.2:1 even at 0.8 px blur; pale grey at 180 or lighter is down to 1.2–1.4:1 before you start. Get closer so the character fills more pixels (relative blur falls), avoid glare across the tag, and if the print is pale, take a second shot from closer rather than trusting the first.

## Contrast ratio at the stroke centre — background 240, JPEG quality 80

| Text grey | Sharp (no blur) | Blur 0.5 px | Blur 0.8 px | Blur 1.2 px | Blur 1.6 px |
|---:|---:|---:|---:|---:|---:|
| 60 | 10.45 | 6.24 | 3.71 | 2.44 | 2.02 |
| 90 | 6.44 | 4.28 | 2.87 | 2.09 | 1.78 |
| 120 | 4.10 | 2.95 | 2.24 | 1.78 | 1.58 |
| 150 | 2.73 | 2.19 | 1.80 | 1.51 | 1.39 |
| 180 | 1.86 | 1.67 | 1.45 | 1.31 | 1.24 |
| 200 | 1.51 | 1.37 | 1.28 | 1.19 | 1.15 |
| 215 | 1.28 | 1.21 | 1.17 | 1.12 | 1.10 |

Clean (no JPEG, no blur) values are 9.68 / 6.05 / 3.87 / 2.60 / 1.82 / 1.47 / 1.26 for 60 / 90 / 120 / 150 / 180 / 200 / 215.

## Stroke depth in code values (background median 240, 5th-percentile ink)

| Text grey | Sharp | Blur 0.5 | Blur 0.8 | Blur 1.2 | Blur 1.6 | Kept at 1.2 px |
|---:|---:|---:|---:|---:|---:|---:|
| 60 | 185 | 152 | 117 | 85 | 69 | 0.58 |
| 90 | 154 | 127 | 98 | 72 | 58 | 0.59 |
| 120 | 124 | 100 | 78 | 58 | 47 | 0.59 |
| 150 | 94 | 76 | 59 | 43 | 35 | 0.59 |
| 180 | 62 | 52 | 39 | 29 | 23 | 0.59 |
| 200 | 43 | 33 | 26 | 19 | 15 | 0.58 |
| 215 | 26 | 21 | 17 | 12 | 10 | 0.60 |

Depth at 0.5 px blur is 1.00–1.06× the sharp render (JPEG ringing); at 0.8 px 0.79–0.85×; at 1.6 px 0.46–0.50×.

## Otsu threshold on the same images — threshold value, recall, precision

| Text grey | Sharp | Blur 0.5 | Blur 0.8 | Blur 1.2 | Blur 1.6 |
|---|---:|---:|---:|---:|---:|
| 60 — threshold | 169 | 185 | 204 | 217 | 221 |
| 60 — precision | 0.94 | 0.84 | 0.61 | 0.33 | 0.28 |
| 180 — threshold | 216 | 222 | 229 | 232 | 233 |
| 180 — precision | 0.94 | 0.83 | 0.48 | 0.34 | 0.29 |
| 215 — threshold | 231 | 233 | 235 | 236 | 237 |
| 215 — precision | 0.86 | 0.77 | 0.51 | 0.39 | 0.30 |

Recall of the ink mask is 1.00 for grey 60 through 0.8 px, 0.98–1.00 for grey 180 and 0.95–0.98 for grey 215. Precision is the number that moves: the threshold climbs toward the background value and the blurred halo is labelled as ink.

## The geometry behind the pixel size

A 1.5 mm character on an 110 mm-wide care label fills **22 px** in a 1600 px-wide photo (14.5 px per mm) — the size used here. At a 1000 px working width the same character is **13.6 px** tall, and the same 1.2 px blur is a larger fraction of the stroke. That is why standing closer (or cropping to the label) buys contrast in a pale print: the blur radius in pixels stays about the same while the stroke width grows.

## How the numbers were made

1. Drawn the line on an "L" image (1600 × 160, fill 240) with Noto Sans KR at 26 px, fill = text grey; the ink mask is the unblurred render at fill 0 (`< 128`), 1,181 px, bbox x 42–443, y 60–82 (22 px ink height).
2. For each of 7 greys × 5 blurs: PIL GaussianBlur(radius), save as JPEG quality 80, reload.
3. Background level = median outside the ink mask; stroke level = 5th percentile inside the ink mask (robust to noise); stroke depth = background − stroke; contrast ratio = WCAG relative-luminance formula applied to those two sRGB values.
4. Otsu threshold on the blurred JPEG histogram; "ink" = pixels below the threshold; recall = ink pixels inside the mask / all mask pixels; precision = ink pixels inside the mask / all pixels below the threshold.

## Limits

Synthetic render, one font, one size (26 px font / 22 px ink height), one line of Hangul, flat background 240 and uniform grey text. No lens distortion, no motion blur, no sensor noise model, no auto-exposure, no colour cast, no paper texture or folds; JPEG quality is fixed at 80. Otsu is the simplest global threshold and is not what any particular OCR engine uses — real engines use local binarisation, denoising or a neural recogniser, and the thresholds here say only how much stroke contrast is left, not what any app will output. Grey 0 (pure black) was not rendered; the darkest sample point is 60. Treat the numbers as the size of the effect.

For reading Korean labels from a photo, **Photo Read (포토리드)** is a free Android app that reads the text, translates it and reads it aloud in 4 languages (Korean, English, Chinese, Japanese), processed on the phone with the first language pack downloaded once; free with ads, no account, and Google Play «Data safety» says no data is collected or shared

- Google Play: https://play.google.com/store/apps/details?id=io.cho.photo_read
- TinyLaunch: https://www.tinylaunch.com/launch/33726-photo-read

This is a synthetic image measurement and not a reverse-engineered app pipeline.
