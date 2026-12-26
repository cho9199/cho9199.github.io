# A blue LED sign in grayscale loses two thirds of its stroke contrast: what per-channel thresholding keeps (simulated)

Korean signs, pharmacy crosses, menu boards and bus-stop displays are often a single LED colour: a red sign, a blue sign, a green one. The phone camera stores three channels (R, G, B), but most OCR preprocessing converts the frame to grayscale first — luma = 0.299 R + 0.587 G + 0.114 B, or Rec.709's 0.2126 / 0.7152 / 0.0722 weights. Under a saturated LED the grayscale step throws away most of the light the sign emits: a blue LED gets 0.114 of its brightness into the luma plane and 0.0722 into Rec.709 luma. I rendered one line of white Hangul lit by five different illuminants on a dark panel (6 % reflectance), blurred it 0.8 px, added sensor noise (sigma 6 code values per channel), saved it as JPEG quality 80, and compared the stroke contrast and Otsu thresholding on the grayscale plane, on Rec.709 luma, on each RGB channel, on max(R,G,B), and on a channel normalised by the sum.

Setup in one line: 1600 × 200 px canvas, dark panel reflecting 6 % of the illuminant, one line of Hangul ("영업시간 11:00–22:00 · 주차 가능") in Noto Sans KR at 32 px drawn in the illuminant colour (a white sign under coloured light); illuminants red (255, 35, 30), green (40, 255, 60), blue (25, 50, 255), amber (255, 170, 40), warm white (255, 220, 180); Gaussian blur 0.8 px; Gaussian noise sigma 6 per channel; JPEG quality 80; measured the background median and the 95th-percentile value inside the ink mask, stroke depth = ink − background, WCAG contrast ratio between the two, and an Otsu threshold's recall/precision against the unblurred ink mask (1,309 ink pixels, bbox x 42–481, y 82–109). No OCR engine is run — this is a synthetic image measurement.

Short version:

- **Under a blue LED the grayscale plane keeps 46.1 code values of stroke depth (WCAG 1.61:1) against 150 in the blue channel (7.74:1) — 3.3× less.** Rec.709 luma is worse still: 42.0 (1.51:1).
- **Red LED: grayscale 70.2 (2.38:1) against 159 in the red channel (8.6:1) — 2.3×.** Green: 119.2 (5.09:1) against G 166 (9.31:1). Amber: 127.9 (5.74:1) against R 164 (9.14:1).
- **Warm white, the least saturated light, loses only 6 %:** grayscale 160.9 (8.74:1) against R 171 (9.88:1). Saturation, not brightness, is what the grayscale step costs.
- **A single max(R,G,B) plane gives 150–171 of depth across all five lights** — within a few code values of the best channel for every colour, with no need to know the LED colour in advance.
- **A per-pixel channel normalisation c / (R+G+B) fails in the dark in this render:** recall falls to 0.01–0.20 because the background sum is near zero and the sensor noise is divided up to full scale.
- **At the baseline Otsu recall is 1.00 for grayscale too** — the strokes are still there. What moves is the threshold's precision (0.46–0.69, the blurred halo is counted as ink). When the noise rises the grayscale threshold sinks into the noise floor: at sigma 8 the grayscale precision collapses to 0.01 while the matching channel still holds 0.26–0.28.
- **Practical rule:** for a sign lit by one saturated colour, the channel that matches the light (red for a red lamp, blue for a blue lamp) — or simply the brightest channel per pixel — carries 2–3× the stroke contrast of the usual grayscale conversion. If the light is warm white, grayscale is fine.

## Contrast at the stroke centre — blur 0.8 px, noise sigma 6, JPEG 80

| Illuminant (RGB) | Gray BT.601 depth | Gray contrast | Rec.709 depth | Best channel | Channel depth | Channel contrast |
|---|---:|---:|---:|---|---:|---:|
| Red (255, 35, 30) | 70.2 | 2.38 | 60.3 | R | 159 | 8.60 |
| Green (40, 255, 60) | 119.2 | 5.09 | 133.1 | G | 166 | 9.31 |
| Blue (25, 50, 255) | 46.1 | 1.61 | 42.0 | B | 150 | 7.74 |
| Amber (255, 170, 40) | 127.9 | 5.74 | 128.2 | R | 164 | 9.14 |
| Warm white (255, 220, 180) | 160.9 | 8.74 | 160.5 | R | 171 | 9.88 |

Depth is the code-value difference between the background median and the 95th percentile inside the ink mask after blur, noise and JPEG. Contrast is the WCAG ratio between those same two values.

## Stroke depth by plane (code values)

| Illuminant | R | G | B | max(R,G,B) | Gray BT.601 |
|---|---:|---:|---:|---:|---:|
| Red | 159 | 41 | 47 | 159 | 70.2 |
| Green | 67 | 166 | 76 | 166 | 119.2 |
| Blue | 34 | 36 | 150 | 150 | 46.1 |
| Amber | 164 | 126 | 71 | 164 | 127.9 |
| Warm white | 171 | 158.6 | 143 | 171 | 160.9 |

In the red LED frame the green and blue channels hold only 41 and 47 (the LED has almost no energy there); in the blue frame the red channel holds 34 — a red-channel threshold on a blue sign has nothing to threshold (precision 0.02 at baseline). The max plane tracks whichever channel belongs to the LED.

## Otsu threshold at baseline (blur 0.8 px, sigma 6, JPEG 80)

| Illuminant | Gray threshold | Gray recall | Gray precision | Best channel | Channel threshold | Channel recall | Channel precision |
|---|---:|---:|---:|---|---:|---:|---:|
| Red | 25 | 1.00 | 0.49 | R | 51 | 1.00 | 0.38 |
| Green | 45 | 1.00 | 0.58 | G | 55 | 1.00 | 0.41 |
| Blue | 16 | 1.00 | 0.46 | B | 49 | 1.00 | 0.35 |
| Amber | 49 | 1.00 | 0.61 | R | 55 | 1.00 | 0.42 |
| Warm white | 64 | 1.00 | 0.69 | R | 59 | 1.00 | 0.46 |

Recall is the share of the true ink mask the threshold finds; precision is the share of thresholded pixels that are really ink. Precision below 1 here is the blurred halo (0.8 px) on both planes: a plain Otsu threshold on a sharp synthetic render spills into the edge. The grayscale plane is not blind at this noise level — it is just working with a third of the depth.

## Noise sweep — blur 1.2 px, noise sigma 4 to 24 (blue and red LED)

| Sigma | Blue: gray recall / precision | Blue: B channel recall / precision | Red: gray recall / precision | Red: R channel recall / precision |
|---:|---|---|---|---|
| 4 | 1.00 / 0.34 | 1.00 / 0.26 | 1.00 / 0.35 | 1.00 / 0.27 |
| 8 | 1.00 / 0.01 | 1.00 / 0.26 | 1.00 / 0.32 | 1.00 / 0.27 |
| 12 | 1.00 / 0.01 | 0.99 / 0.27 | 1.00 / 0.01 | 0.99 / 0.28 |
| 16 | 0.98 / 0.01 | 0.99 / 0.25 | 1.00 / 0.01 | 1.00 / 0.27 |
| 20 | 0.94 / 0.01 | 1.00 / 0.02 | 1.00 / 0.01 | 1.00 / 0.01 |
| 24 | 0.88 / 0.01 | 1.00 / 0.01 | 0.99 / 0.01 | 1.00 / 0.01 |

At sigma 8 the grayscale threshold in the blue frame sits at 6 while the background median is 5.1 — half the background lands above it, so precision falls to 0.01; the blue channel's threshold is 41 against a background median of 14 and holds precision 0.26. Recall on the grayscale plane only starts to fall at sigma 16 (0.98) and sigma 24 (0.88): a threshold that floods the background still "finds" the ink. Precision is the number to watch.

## How the numbers were made

1. Rendered the ink mask from Noto Sans KR 32 px (1,309 ink pixels, bbox x 42–481, y 82–109); the same mask is the ground truth for every plane.
2. Built the RGB frame: every pixel = illuminant × 0.06 (dark panel), ink pixels = the illuminant itself (white sign under that light).
3. PIL GaussianBlur(radius 0.8), added Gaussian noise sigma 6 to each channel, clipped to 0–255, saved as JPEG quality 80 and reloaded.
4. Planes: BT.601 luma (0.299 R + 0.587 G + 0.114 B), Rec.709 luma, R, G, B, max(R,G,B), and c / (R+G+B) × 255.
5. For each plane: background = median outside the mask, ink = 95th percentile inside the mask (text is bright here), depth = ink − background, contrast = WCAG relative-luminance ratio of those two sRGB values.
6. Otsu threshold on the plane histogram; "found" = pixels above the threshold; recall = found ∩ mask / mask; precision = found ∩ mask / found.
7. Noise sweep: same build with blur 1.2 px and sigma 4, 8, 12, 16, 20, 24, measured on BT.601 luma and on the matching channel.

## Limits

Synthetic render: one font and size (Noto Sans KR 32 px), one line of Hangul, a flat dark panel at 6 % reflectance, an ideal narrowband LED colour for the light, no lens distortion, no auto white balance, no demosaicing, no denoise, no compression beyond JPEG quality 80. Real phone cameras often desaturate highlights, and a real night frame is noisier in the dark channel than the flat sigma used here. Otsu is the simplest global threshold and is not what any particular OCR engine uses — a neural recogniser or a local adaptive threshold may work differently on a low-contrast channel. An RGB input is not the same as grayscale; the numbers here say how much stroke contrast the grayscale step leaves behind, not what any app will output.

For reading Korean signs, labels and notices from a photo, **Photo Read (포토리드)** is a free Android app that reads the text, translates it and reads it aloud in 4 languages (Korean, English, Chinese, Japanese), processed on the phone with the first language pack downloaded once; free with ads, no account, and Google Play «Data safety» says no data is collected or shared

- Google Play: https://play.google.com/store/apps/details?id=io.cho.photo_read
- TinyLaunch: https://www.tinylaunch.com/launch/33726-photo-read

This is a synthetic image measurement and not a reverse-engineered app pipeline.
