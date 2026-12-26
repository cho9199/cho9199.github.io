# A faded thermal receipt: uniform ink loss barely moves Otsu, but a 0.9 → 0.2 fade gradient drops the near-erased half to 67.5% recall (32 px Hangul, synthetic)

Thermal receipts fade. Heat, friction in a pocket and light turn the whole print paler over months — or worse, one end of the paper fades while the other stays dark, because the paper sat against a heat source or was rubbed by a wallet. When you photograph such a receipt and ask an on-device OCR to read it, the first step is a threshold: turn the grey image into "ink" and "paper". This post asks a narrow question: how much fade does a threshold survive, and does it matter whether the fade is uniform or uneven across the line?

I rendered the Hangul receipt line `김밥 3,500원 라면 4,500원 계란찜 3,000원` with Noto Sans CJK KR Regular at 32, 24 and 16 px and simulated thermal fade as a single parameter: ink darkness (how far ink sits below the paper level 235 of 255) is scaled by a fade factor f, from f = 1.0 (fresh, ink at 15) down to f = 0.1 (ink at 213, i.e. only 22 levels below the paper). Paper texture, low-frequency print mottling, sensor noise σ = 3 and a 0.8 px lens blur were added on top. Ink is recovered with Otsu's global threshold and with a local-mean adaptive threshold (15 px window, C = 8), and recall / precision / F1 are measured against the clean mask.

Short version:

- **A uniform fade is almost free for Otsu.** At 32 px, recall stays at **1.000** from f = 1.0 (ink 15, WCAG contrast 16.08 : 1) all the way to f = 0.2 (ink 191, contrast 1.54 : 1), and even at f = 0.1 (ink 213, contrast **1.23 : 1**) it is **0.999** with F1 **0.987**. Otsu simply moves its threshold: **t = 147 → 164 → 182 → 191 → 199 → 208 → 217 → 226** across f = 1.0 → 0.1.
- **The precision, not the recall, is what a local threshold loses when the print fades.** With the adaptive threshold, 32 px recall is 1.000 down to f = 0.3, then **0.995 at f = 0.2** and **0.893 at f = 0.1** (24 px: 0.986 → 0.850; 16 px: 0.969 → 0.654). At f = 0.1 the local window sees so little ink that it starts reading noise as paper — precision is 1.000 while recall collapses.
- **Smaller type runs out of contrast earlier.** Otsu precision falls from 0.975 (32 px) to 0.894 (24 px) to **0.725 (16 px)** — the 0.8 px lens blur leaves a soft halo around thin strokes that the global threshold keeps — yet recall stays above 0.995 for every fade at every size. Fading does not erase strokes in this model; it erases the gap between ink and paper.
- **An uneven fade is where one threshold breaks.** With a fade gradient from 0.9 (left) to 0.2 (right) across the same line, Otsu picks t = 182 — good for the dark half. On the near-erased right half, 32 px recall drops to **0.675** (F1 0.805); the adaptive threshold holds **0.998** recall on the same half. At 16 px, Otsu's recall on the right half is 0.881, but its precision on the dark left half falls to **0.679 F1** (it turns the soft halo into ink), while the adaptive mask keeps 1.000 / 0.990 recall left / right.
- **Practical reading: shoot the faint part by itself.** If a receipt has one end almost gone (contrast ~1.5 : 1, the f = 0.2 row), a photo that includes the fresh part pushes a single global threshold toward the dark end and loses the faint half. Fill the frame with the faint line (or the faint end) instead, so the threshold only has to separate one fade level. Below contrast 1.23 : 1 (f = 0.1) the ink is within the noise of this model — any threshold then guesses.

## The tables

Uniform fade, 32 px line (`김밥 3,500원 라면 4,500원 계란찜 3,000원`):

| Fade f | Ink level (0–255) | WCAG contrast | Otsu t | Otsu recall / precision / F1 | Adaptive recall / precision / F1 |
|---:|---:|---:|---:|---:|---:|
| 1.0 | 15 | 16.08 | 147 | 1.000 / 0.975 / 0.987 | 1.000 / 0.784 / 0.879 |
| 0.8 | 59 | 9.40 | 164 | 1.000 / 0.975 / 0.987 | 1.000 / 0.802 / 0.890 |
| 0.6 | 103 | 4.74 | 182 | 1.000 / 0.975 / 0.987 | 1.000 / 0.827 / 0.905 |
| 0.5 | 125 | 3.45 | 191 | 1.000 / 0.973 / 0.986 | 1.000 / 0.846 / 0.916 |
| 0.4 | 147 | 2.58 | 199 | 1.000 / 0.976 / 0.988 | 1.000 / 0.872 / 0.931 |
| 0.3 | 169 | 1.97 | 208 | 1.000 / 0.977 / 0.989 | 0.999 / 0.914 / 0.955 |
| 0.2 | 191 | 1.54 | 217 | 1.000 / 0.976 / 0.988 | 0.995 / 0.965 / 0.980 |
| 0.1 | 213 | 1.23 | 226 | 0.999 / 0.976 / 0.987 | 0.893 / 1.000 / 0.943 |

Recall at the two ends of the fade range, by glyph size (Otsu / adaptive):

| Fade f | 32 px | 24 px | 16 px |
|---:|---:|---:|---:|
| 1.0 | 1.000 / 1.000 | 1.000 / 0.999 | 1.000 / 1.000 |
| 0.5 | 1.000 / 1.000 | 1.000 / 0.999 | 1.000 / 0.996 |
| 0.2 | 1.000 / 0.995 | 0.998 / 0.986 | 1.000 / 0.969 |
| 0.1 | 0.999 / 0.893 | 0.996 / 0.850 | 0.995 / 0.654 |

Uneven fade — same line, ink fade runs 0.9 at the left edge to 0.2 at the right edge (mean 0.55):

| Size | Otsu t | Otsu left recall / F1 | Otsu right recall / F1 | Adaptive left / right recall |
|---:|---:|---:|---:|---:|
| 32 px | 182 | 1.000 / 0.952 | **0.675** / 0.805 | 1.000 / 0.998 |
| 16 px | 202 | 1.000 / 0.679 | 0.881 / 0.863 | 1.000 / 0.990 |

## What the measurement actually did

1. Render the receipt line with PIL (Noto Sans CJK KR Regular) on white at 32 / 24 / 16 px, 12 px margin; clean mask = pixels below 128.
2. Ink level = 235 − 220·f per pixel; paper = 235 + Gaussian noise σ = 3 + low-frequency mottling (Gaussian-blurred noise, σ = 12 px, ×14); then Gaussian blur σ = 0.8 px and rounding to 8-bit.
3. Thresholds: Otsu (`THRESH_BINARY_INV + THRESH_OTSU`, OpenCV) and adaptive mean (`ADAPTIVE_THRESH_MEAN_C`, block 15, C = 8).
4. Recall / precision / F1 against the clean 128 mask; contrast is WCAG 2.x contrast ratio between the uniform ink level and paper level 235.
5. Uneven case: the fade factor becomes a horizontal ramp 0.9 → 0.2; mask metrics are computed on the left and right halves separately.

## Limits

Synthetic: one typeface, one line, one glyph size per run, uniform Gaussian noise, no JPEG, no colour, no perspective, no partial stroke breakage from real thermal chemistry. Real fade is not a clean multiplication — it raises the floor under the ink unevenly, leaves ghosted strokes from previous prints, and paper yellowing changes both levels. Otsu was computed on the whole line, which is exactly the failure mode the uneven case shows; a real OCR stack usually adds Sauvola or a CNN detector before recognition, so the recall numbers are for the threshold stage only, not for end-to-end recognition. Treat them as a bound on what the binarisation step can preserve.

If you photograph Korean receipts, price boards or signs and want the Korean text read, translated (Korean, English, Chinese, Japanese) and spoken aloud on the phone — holding the paper as flat as you can — I maintain **Photo Read**, a free Android app that does it on the device.

- Google Play: https://play.google.com/store/apps/details?id=io.cho.photo_read
- TinyLaunch: https://www.tinylaunch.com/launch/33726-photo-read
