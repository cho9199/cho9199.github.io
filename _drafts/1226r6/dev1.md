# Slant is not what breaks a handwritten digit — defocus is: 24–32 px glyphs, 1–3 px pen width (synthetic)

A handwritten receipt line — a delivery note, a 수기 영수증, a price scribbled on a memo pad — has two things a printed receipt does not: the hand leans (a 20–30° italic slant is normal), and the pen is thin. The phone photo that arrives at an OCR front end adds a third: it is often slightly out of focus. Every binarizer has to turn that grayscale patch into black ink and white paper first. The usual default is a single global threshold (Otsu); the local alternative is Sauvola.

So I asked which factor actually costs the strokes: the slant, the pen width, or the focus. I drew digit skeletons as pen strokes, sheared them 0, 20 or 30°, drew them with a 1.0 / 2.0 / 3.0 px pen, and optionally blurred the patch with a Gaussian of σ = 0.8 px (scaled to 0.6 px at 24 px glyph height) before thresholding.

Setup in one line: 80 × 48 px patches, 10 digit skeletons (0–9), 3 draws each, glyph height 32 px or 24 px, pen width 1.0 / 2.0 / 3.0 px at 32 px (×0.75 at 24 px), shear around the glyph centre, clean paper 235 and ink 18, Gaussian noise σ = 4, ground truth = the geometric stroke mask. Binarizers: Otsu on the patch histogram; Sauvola with window 25, k = 0.2, R = 128. Metrics: ink recall and precision against the geometric mask, the ink area ratio (binarized ink area ÷ ground-truth stroke area) — a proxy for how much the edge halo inflates the stroke — and the share of glyphs whose ink splits into more 8-connected components (area ≥ 4 px) than pen strokes.

Short version:

- **No glyph fragmented in any of the 36 conditions.** Ink recall stays at **0.995–1.000** for both thresholders across all heights, pen widths, slants and blur levels. A slanted thin pen does not break a stroke in this model.
- **Slant alone barely moves precision.** At 32 px with a 1.0 px pen, Otsu precision is **0.944** at 0°, **0.933** at 20°, **0.932** at 30° (ink area ×1.06 → ×1.07). At 24 px with a 0.75 px pen it is 0.919 → 0.878 → 0.885. A thicker pen is equally flat: 32 px / 3.0 px pen is 0.980 → 0.978 → 0.978.
- **Defocus is what costs you — and the thinner the pen, the worse.** At 32 px with a 1.0 px pen, adding σ = 0.8 px blur drops Otsu precision from **0.944 to 0.587** and inflates the ink area from **×1.06 to ×1.75**. At 24 px with a 0.75 px pen: 0.919 → **0.621**, area ×1.09 → **×1.62**.
- **A thick pen survives the blur.** At 32 px with a 3.0 px pen, σ = 0.8 px blur leaves Otsu precision at **0.902** (area ×1.11) against 0.587 for the 1.0 px pen. At 24 px the thickest pen I drew (2.25 px) holds 0.859 vs 0.621.
- **Under blur, the slant adds a small extra loss for the thinnest pen.** 32 px / 1.0 px pen, σ = 0.8: Otsu precision **0.587 (0°) → 0.575 (20°) → 0.559 (30°)**, ink area ×1.75 → ×1.81 (Sauvola 0.572 → 0.559 → 0.546). With a 3.0 px pen the same sweep is 0.902 → 0.896 → 0.894. At 24 px the trend disappears in the noise (0.621 → 0.631 → 0.609).
- **Sauvola over-inks a clean thin pen.** Without blur, Sauvola's local threshold lays ink on the anti-aliased edge: precision 0.744 vs Otsu 0.944 at 32 px / 1.0 px pen (ink area ×1.36 vs ×1.06), and 0.675 vs 0.919 at 24 px / 0.75 px (×1.49 vs ×1.09). Once a blurred thin pen is in play, both converge (32 px / 1.0 px / σ 0.8: 0.587 Otsu vs 0.572 Sauvola).
- **The "merged strokes" count is constant.** 10.0% of glyphs have fewer ink components than pen strokes in every condition (the two strokes of the "4" touch at the top, 3 of 30 glyphs) — slant and pen width do not change it.
- **Practical rule from the numbers:** get the pen to **at least 2 px at 32 px glyph height (2.25 px at 24 px)** and get the photo in focus — tapping to focus is worth more than worrying about handwriting slant. Slant only matters in the worst corner (1 px pen and a soft photo). At 24 px, don't expect a local threshold to rescue a thin, blurred pen.

## All 36 conditions

Mean over 30 glyphs (10 digits × 3 draws) per condition. "Ink area" = binarized ink area ÷ ground-truth stroke area (1.00 = exactly the stroke). Defocus σ is a Gaussian blur applied before noise (0.8 px at 32 px; 0.6 px at 24 px).

| Height | Pen width | Slant | Defocus σ | Otsu recall | Otsu precision | Otsu ink area | Sauvola recall | Sauvola precision | Sauvola ink area |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 32 px | 1.00 px | 0° | 0.00 px | 0.999 | 0.944 | ×1.06 | 1.000 | 0.744 | ×1.36 |
| 32 px | 1.00 px | 0° | 0.80 px | 1.000 | 0.587 | ×1.75 | 1.000 | 0.572 | ×1.78 |
| 32 px | 1.00 px | 20° | 0.00 px | 1.000 | 0.933 | ×1.07 | 1.000 | 0.742 | ×1.36 |
| 32 px | 1.00 px | 20° | 0.80 px | 1.000 | 0.575 | ×1.76 | 1.000 | 0.559 | ×1.81 |
| 32 px | 1.00 px | 30° | 0.00 px | 1.000 | 0.932 | ×1.07 | 1.000 | 0.724 | ×1.39 |
| 32 px | 1.00 px | 30° | 0.80 px | 1.000 | 0.559 | ×1.81 | 1.000 | 0.546 | ×1.85 |
| 32 px | 2.00 px | 0° | 0.00 px | 0.999 | 0.908 | ×1.11 | 1.000 | 0.772 | ×1.30 |
| 32 px | 2.00 px | 0° | 0.80 px | 1.000 | 0.731 | ×1.37 | 1.000 | 0.645 | ×1.56 |
| 32 px | 2.00 px | 20° | 0.00 px | 1.000 | 0.921 | ×1.09 | 1.000 | 0.785 | ×1.28 |
| 32 px | 2.00 px | 20° | 0.80 px | 1.000 | 0.743 | ×1.35 | 1.000 | 0.651 | ×1.54 |
| 32 px | 2.00 px | 30° | 0.00 px | 1.000 | 0.925 | ×1.09 | 1.000 | 0.785 | ×1.28 |
| 32 px | 2.00 px | 30° | 0.80 px | 1.000 | 0.733 | ×1.37 | 1.000 | 0.650 | ×1.54 |
| 32 px | 3.00 px | 0° | 0.00 px | 0.998 | 0.980 | ×1.02 | 1.000 | 0.900 | ×1.11 |
| 32 px | 3.00 px | 0° | 0.80 px | 1.000 | 0.902 | ×1.11 | 1.000 | 0.789 | ×1.27 |
| 32 px | 3.00 px | 20° | 0.00 px | 1.000 | 0.978 | ×1.02 | 1.000 | 0.884 | ×1.13 |
| 32 px | 3.00 px | 20° | 0.80 px | 1.000 | 0.896 | ×1.12 | 1.000 | 0.774 | ×1.30 |
| 32 px | 3.00 px | 30° | 0.00 px | 0.999 | 0.978 | ×1.02 | 1.000 | 0.882 | ×1.13 |
| 32 px | 3.00 px | 30° | 0.80 px | 1.000 | 0.894 | ×1.12 | 1.000 | 0.776 | ×1.29 |
| 24 px | 0.75 px | 0° | 0.00 px | 0.995 | 0.919 | ×1.09 | 1.000 | 0.675 | ×1.49 |
| 24 px | 0.75 px | 0° | 0.60 px | 1.000 | 0.621 | ×1.62 | 1.000 | 0.575 | ×1.75 |
| 24 px | 0.75 px | 20° | 0.00 px | 1.000 | 0.878 | ×1.14 | 1.000 | 0.687 | ×1.47 |
| 24 px | 0.75 px | 20° | 0.60 px | 1.000 | 0.631 | ×1.61 | 1.000 | 0.573 | ×1.76 |
| 24 px | 0.75 px | 30° | 0.00 px | 1.000 | 0.885 | ×1.13 | 1.000 | 0.675 | ×1.49 |
| 24 px | 0.75 px | 30° | 0.60 px | 1.000 | 0.609 | ×1.65 | 1.000 | 0.568 | ×1.77 |
| 24 px | 1.50 px | 0° | 0.00 px | 0.999 | 0.878 | ×1.15 | 1.000 | 0.725 | ×1.40 |
| 24 px | 1.50 px | 0° | 0.60 px | 1.000 | 0.745 | ×1.38 | 1.000 | 0.636 | ×1.60 |
| 24 px | 1.50 px | 20° | 0.00 px | 1.000 | 0.896 | ×1.12 | 1.000 | 0.727 | ×1.40 |
| 24 px | 1.50 px | 20° | 0.60 px | 1.000 | 0.742 | ×1.38 | 1.000 | 0.640 | ×1.58 |
| 24 px | 1.50 px | 30° | 0.00 px | 0.999 | 0.903 | ×1.11 | 1.000 | 0.737 | ×1.37 |
| 24 px | 1.50 px | 30° | 0.60 px | 1.000 | 0.750 | ×1.35 | 1.000 | 0.648 | ×1.56 |
| 24 px | 2.25 px | 0° | 0.00 px | 1.000 | 0.922 | ×1.09 | 1.000 | 0.828 | ×1.21 |
| 24 px | 2.25 px | 0° | 0.60 px | 1.000 | 0.859 | ×1.17 | 1.000 | 0.762 | ×1.32 |
| 24 px | 2.25 px | 20° | 0.00 px | 1.000 | 0.948 | ×1.06 | 1.000 | 0.842 | ×1.19 |
| 24 px | 2.25 px | 20° | 0.60 px | 1.000 | 0.883 | ×1.13 | 1.000 | 0.771 | ×1.30 |
| 24 px | 2.25 px | 30° | 0.00 px | 0.999 | 0.950 | ×1.05 | 1.000 | 0.839 | ×1.20 |
| 24 px | 2.25 px | 30° | 0.60 px | 1.000 | 0.878 | ×1.14 | 1.000 | 0.769 | ×1.31 |

## What the measurement actually did

1. Ten digit skeletons (0–9) drawn as one or more pen strokes (a "4" has two, a "0" one) at 4× supersampling, ±0.012 per-vertex wobble, sheared around the vertical centre by tan(slant)·(y − centre).
2. Pen width 1.0 / 2.0 / 3.0 px at 32 px glyph height, scaled by 0.75 at 24 px (0.75 / 1.5 / 2.25 px).
3. Patch = paper 235 × (1 − coverage) + ink 18 × coverage; optional separable Gaussian blur (σ 0.8 or 0.6 px, reflect padding); Gaussian noise σ = 4; clipped to 0–255.
4. Otsu on the patch histogram; Sauvola with window 25, k = 0.2, R = 128. Predicted ink = pixels below the threshold (dark text on light paper).
5. Ground truth = the supersampled geometric stroke mask downsampled to the patch (coverage > 0.5). Recall and precision are pixel counts against that mask; the ink area ratio is sum(predicted) ÷ sum(ground truth); a glyph is "fragmented" if it has more 8-connected ink components (area ≥ 4 px) than pen strokes.

## Limits

Synthetic strokes drawn with round dots on a smooth skeleton, not a photo of real handwriting: no pen-pressure variation along a stroke, no paper texture, no JPEG compression, no camera sharpening, and no OCR recognizer at the end — recall and precision are against the geometric mask, not character accuracy. The shear is a pure italic slant and does not model a hand that narrows loops. Blur is a single Gaussian, not a real lens point-spread function. The numbers describe the direction and the size of each effect, not any particular phone or app.

For a handwritten receipt, a note or a small-print sign in Korea, **Photo Read (포토리드)** is a free Android app that reads the text in a photo, translates it and reads it aloud — Korean, English, Chinese and Japanese, processed on the device, no account. A blurry or handwritten photo can be misread: check the digits again or retake the photo closer.

- Google Play: https://play.google.com/store/apps/details?id=io.cho.photo_read
- TinyLaunch: https://www.tinylaunch.com/launch/33726-photo-read
