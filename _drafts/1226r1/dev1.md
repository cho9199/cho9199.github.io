# Night photos of Korean signs: how sensor noise breaks a 32 px Hangul mask — and what a 3×3 median rescues (synthetic)

A Korean sign photographed at night is the same sign, same 32 px Hangul, same lens — and yet the photo is often unreadable in a way a daylight shot never is. When a phone raises ISO in the dark, the image gets **noise**, and noise does not blur a stroke the way defocus does. It flips single pixels between paper white and ink black, so any threshold that turns the photo into "ink vs. paper" before OCR starts getting speckle on the paper and holes in the strokes.

This post measures that on a synthetic night sign: a line of Hangul and digits at 32 px, a phone-like lens blur (Gaussian σ = 0.8 px), a photon-count noise model from bright (400 photons per white pixel) down to very dark (6 photons per white pixel), and two binarisers — Otsu's global threshold, an adaptive local threshold, and a 3×3 median filter before Otsu. It is the same 29-character line as the daylight measurement (`영업시간 10:00-22:00 오늘의 특선 메뉴 18,000원`), rendered with Noto Sans CJK KR Regular.

Short version:

- **The no-noise ceiling at σ = 0.8 px is IoU 0.895** (plain Otsu, recall 0.998). At 400 photons/white pixel noise costs nothing measurable: **IoU 0.896**. Noise only starts to matter around 50 photons (**0.838**) and collapses below 25: **0.708 at 25, 0.512 at 12, 0.396 at 6**.
- **Recall holds; precision is what breaks.** Share of true ink pixels recovered: **0.997 → 0.995 → 0.992 → 0.984 → 0.974 → 0.954 → 0.899**. Share of Otsu-binarised ink pixels that are actually ink: **0.899, 0.897, 0.884, 0.849, 0.722, 0.525, 0.415**. Noise adds ink speckle all over the paper; it does not remove strokes at 32 px.
- **Counters do not close at 32 px even under heavy noise** — all 19 clean counters stay open (≥ 50 % of their pixels remain background) at every level, because a 32 px glyph has counters several pixels across and speckle rarely fills them. What fails is stroke purity, not topology.
- **A 3×3 median filter before Otsu is the cheapest rescue.** IoU: **0.851 / 0.849 / 0.841 / 0.822 / 0.759 / 0.735 / 0.689** across the same levels — at 12 photons it lifts IoU from **0.512 to 0.735**, at 6 from **0.396 to 0.689**. The cost is a small loss at the clean end (0.895 → 0.851).
- **An adaptive local threshold is worse here, not better.** Mean threshold, block 31, C = 10: IoU **0.636, 0.590, 0.527, 0.461, 0.400, 0.348, 0.302**. In thick 32 px strokes the local mean is itself ink-coloured, so the interior of a stroke stops counting as ink. Local thresholds help with uneven lighting, not with salt-and-pepper noise on a uniformly lit sign.
- **White-area noise in 8-bit levels** (255 / √photons): **12.8 at 400, 18.0 at 200, 25.5 at 100, 36.1 at 50, 51.0 at 25, 73.6 at 12, 104.1 at 6**. The IoU knee sits between about 36 and 51 LSB of noise on the white paper.

## The table

| Photons per white px | White-area noise σ (LSB) | Otsu IoU | Otsu recall | Otsu precision | Counters open | Median 3×3 → Otsu IoU | Adaptive IoU |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 400 | 12.8 | 0.896 | 0.997 | 0.899 | 1.00 | 0.851 | 0.636 |
| 200 | 18.0 | 0.893 | 0.995 | 0.897 | 1.00 | 0.849 | 0.590 |
| 100 | 25.5 | 0.878 | 0.992 | 0.884 | 1.00 | 0.841 | 0.527 |
| 50 | 36.1 | 0.838 | 0.984 | 0.849 | 1.00 | 0.822 | 0.461 |
| 25 | 51.0 | 0.708 | 0.974 | 0.722 | 1.00 | 0.759 | 0.400 |
| 12 | 73.6 | 0.512 | 0.954 | 0.525 | 1.00 | 0.735 | 0.348 |
| 6 | 104.1 | 0.396 | 0.899 | 0.415 | 1.00 | 0.689 | 0.302 |

Each row is the mean of 5 noise seeds. The reference mask is the clean render thresholded with Otsu (no blur, IoU 1.0).

## What the measurement actually did

1. Render the test line with PIL `ImageFont.truetype("NotoSansCJKkr-Regular", 32)` at native size — black on white, 12 px margin.
2. Clean ink mask = Otsu (THRESH_BINARY_INV + OTSU) on the sharp render. 29 non-space characters; 19 enclosed counters (white regions not touching the border, 4-connectivity).
3. Simulate the capture: Gaussian blur σ = 0.8 px (lens softness), then per-pixel counts from Poisson(linear reflectance × photons) for photons ∈ {400, 200, 100, 50, 25, 12, 6} per white pixel; value = counts/photons × 255, plus Gaussian read noise σ = 1.5 LSB; round to 8-bit.
4. Binarise: Otsu; Otsu after `cv2.medianBlur(3)`; adaptive mean (block 31, C = 10) directly on the noisy grey.
5. Score: IoU against the clean mask, ink recall and precision, and counter survival — a clean counter counts as open when at least half of its pixels stay background in the noisy binarisation.

## Limits

Synthetic, one typeface, one line, one size (32 px), one brightness model — no colour, no glare, no uneven illumination, no motion blur, no JPEG step, and no OCR model after the mask. The photon counts are an abstract unit, not a measured sensor curve: "25 photons" is a way of writing "the white paper fluctuates by about 51 of 255 levels". The numbers describe the mechanism and where the knee is (roughly 36–51 LSB), not a camera specification. The direction is what matters: at 32 px, night noise attacks the *purity* of the ink mask (precision), and a small median filter recovers most of it without touching the counters.

If you photograph Korean signs — menus, notices, price boards — and want the text read, translated (Korean, English, Chinese, Japanese) and spoken aloud on the phone, I maintain **Photo Read**, a free Android app that does it on the device.

- Google Play: https://play.google.com/store/apps/details?id=io.cho.photo_read
- TinyLaunch: https://www.tinylaunch.com/launch/33726-photo-read
