# How close must a 12 MP phone stand to read a Korean menu? 10–32 px glyphs, 0.5–0.8 px defocus, and the 14 px floor (synthetic)

A printed Korean menu line — 김밥 3,500원 라면 4,500원 계란찜 3,000원 — is usually set in 8–14 mm Hangul. A phone's main camera (12 MP, 24 mm equivalent) sees fewer pixels per glyph the further you stand. So I asked two questions separately: how many pixels does a glyph get at arm's length, 1 m, 2 m, 3 m, and what does a small defocus cost at those sizes once the photo reaches a threshold (Otsu or Sauvola) before OCR.

Setup in one line: one Hangul menu line in Noto Sans CJK KR Regular rendered at glyph heights **8, 10, 12, 14, 16, 20, 24 and 32 px**; optional Gaussian defocus **σ = 0.5 or 0.8 px**; pixel noise σ = 4; clean paper 255 and ink 0. Thresholds: Otsu on the patch histogram, and Sauvola with window 25, k = 0.2, R = 128. Ground truth is the clean 128-threshold mask of the same render. Metrics: ink recall and precision against that mask, and the share of **enclosed counters (glyph holes)** kept, counting only glyphs that have at least one counter in the clean reference. The second half is pure geometry: px_height = 4000 × h ÷ (1.5 × d) for a 4000 px wide, 24 mm-equivalent frame (horizontal FOV 73.74°, tan 36.87° = 0.75), and the thin-lens defocus diameter b = f² · Δ ÷ (N · s₀²) with f = 7.5 mm (1/1.56″ sensor, crop ≈ 3.2), N = 1.8 and a 2.81 µm pixel pitch.

Short version:

- **Recall never drops.** Ink recall stays **0.997–1.000** at every height, blur and threshold — dark ink on clean paper always lands inside the mask. Precision is what moves.
- **Without blur, 8 px already thresholds cleanly.** Otsu precision is **0.851 at 8 px**, 0.908 at 12 px, 0.960 at 14 px, 0.981 at 32 px; all counters survive (100%) at every height when there is no blur.
- **0.8 px of defocus is the killer at small sizes.** Otsu precision falls **0.972 → 0.547 at 16 px** (counters kept 100% → **78%**), **0.908 → 0.503 at 12 px** (100% → **76%**), **0.913 → 0.484 at 10 px** (100% → **73%**), and **0.851 → 0.468 at 8 px** (100% → **20%**). At 24 px the same blur only moves 0.964 → 0.799 (counters 100%), at 32 px 0.981 → 0.879 (100%).
- **0.5 px of defocus is survivable.** Counters stay at 100% from 10 px up except 10–14 px (93–100%), and Otsu precision is 0.849 at 12 px, 0.866 at 16 px, 0.956 at 32 px.
- **Sauvola pays a fixed precision tax on clean text** (0.704 vs 0.851 Otsu at 8 px; 0.748 vs 0.913 at 10 px; 0.902 vs 0.981 at 32 px) and does not rescue a blurred 8 px glyph (0.515 at σ 0.8, 70% counters). Once blur is in, the two thresholds converge around 0.50–0.55 precision.
- **Geometry sets the distance limit.** A 10 mm Hangul glyph on a 4000 px 24 mm frame is **53.3 px tall at 0.50 m, 26.7 px at 1.00 m, 17.8 px at 1.50 m, 13.3 px at 2.00 m, 8.9 px at 3.00 m**. It crosses 16 px at **1.67 m**, 14 px at **1.90 m** and 12 px at **2.22 m**. A 20 mm headline glyph holds 14 px out to **3.81 m**.
- **Up close the depth of field bites; far away pixels do.** A 5 cm focus error gives a **2.22 px blur diameter at 0.50 m**, **0.99 px at 0.75 m**, **0.56 px at 1.00 m** and **0.14 px at 2.00 m** — so up close, tap to focus; at 2 m, standing closer buys more than focusing harder.
- **Practical rule from the numbers:** keep glyphs at **14 px or more** (≈ 1.9 m for a 10 mm menu line, 1.0 m for comfort with a 0.8 px soft photo) and get the focus right when closer than 0.75 m. Below 12 px, a slightly soft photo closes counters faster than any threshold setting repairs.

## Part A — 24 conditions

Mean is over the glyph cells detected in the clean reference; "counters kept" = enclosed holes still present after thresholding ÷ holes in the clean reference (only cells that have a counter). Defocus σ is a Gaussian applied before noise (noise σ = 4).

| Glyph height | Defocus σ | Otsu recall | Otsu precision | Otsu counters kept | Sauvola recall | Sauvola precision | Sauvola counters kept |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 8 px | 0.0 px | 1.000 | 0.851 | 100% | 1.000 | 0.704 | 100% |
| 8 px | 0.5 px | 1.000 | 0.766 | 100% | 1.000 | 0.598 | 70% |
| 8 px | 0.8 px | 1.000 | 0.468 | 20% | 1.000 | 0.515 | 70% |
| 10 px | 0.0 px | 1.000 | 0.913 | 100% | 1.000 | 0.748 | 100% |
| 10 px | 0.5 px | 1.000 | 0.804 | 100% | 1.000 | 0.692 | 93% |
| 10 px | 0.8 px | 1.000 | 0.484 | 73% | 1.000 | 0.542 | 60% |
| 12 px | 0.0 px | 1.000 | 0.908 | 100% | 1.000 | 0.791 | 100% |
| 12 px | 0.5 px | 1.000 | 0.849 | 100% | 1.000 | 0.720 | 94% |
| 12 px | 0.8 px | 0.999 | 0.503 | 76% | 0.997 | 0.552 | 88% |
| 14 px | 0.0 px | 1.000 | 0.960 | 100% | 1.000 | 0.755 | 100% |
| 14 px | 0.5 px | 1.000 | 0.847 | 100% | 1.000 | 0.685 | 94% |
| 14 px | 0.8 px | 1.000 | 0.502 | 83% | 1.000 | 0.553 | 89% |
| 16 px | 0.0 px | 1.000 | 0.972 | 100% | 1.000 | 0.785 | 100% |
| 16 px | 0.5 px | 0.999 | 0.866 | 100% | 1.000 | 0.720 | 100% |
| 16 px | 0.8 px | 0.999 | 0.547 | 78% | 1.000 | 0.555 | 78% |
| 20 px | 0.0 px | 1.000 | 0.956 | 100% | 1.000 | 0.852 | 100% |
| 20 px | 0.5 px | 1.000 | 0.901 | 100% | 1.000 | 0.810 | 100% |
| 20 px | 0.8 px | 1.000 | 0.720 | 94% | 1.000 | 0.673 | 89% |
| 24 px | 0.0 px | 1.000 | 0.964 | 100% | 1.000 | 0.867 | 100% |
| 24 px | 0.5 px | 0.999 | 0.936 | 100% | 1.000 | 0.821 | 100% |
| 24 px | 0.8 px | 0.998 | 0.799 | 100% | 0.999 | 0.707 | 100% |
| 32 px | 0.0 px | 1.000 | 0.981 | 100% | 1.000 | 0.902 | 100% |
| 32 px | 0.5 px | 1.000 | 0.956 | 100% | 1.000 | 0.873 | 100% |
| 32 px | 0.8 px | 0.999 | 0.879 | 100% | 1.000 | 0.774 | 100% |

## Part B — pixels per Hangul glyph, and focus error in pixels

12 MP, 4000 px wide, 24 mm equivalent (horizontal FOV 73.74°). Glyph height = cap height of the printed character (10 mm is a typical menu line; 20 mm is a price header). Blur diameter is the circle of confusion on the sensor from a focus error of 1, 2 or 5 cm at that distance, converted with f = 7.5 mm, f/1.8, 2.81 µm pitch.

| Glyph height (real sign) | Distance | px height (4000 px frame) | Defocus diameter 1 cm | 2 cm | 5 cm |
|---|---:|---:|---:|---:|---:|
| 10 mm | 0.30 m | 88.9 px | 1.24 px | 2.47 px | 6.18 px |
| 10 mm | 0.50 m | 53.3 px | 0.44 px | 0.89 px | 2.22 px |
| 10 mm | 0.75 m | 35.6 px | 0.20 px | 0.40 px | 0.99 px |
| 10 mm | 1.00 m | 26.7 px | 0.11 px | 0.22 px | 0.56 px |
| 10 mm | 1.50 m | 17.8 px | 0.05 px | 0.10 px | 0.25 px |
| 10 mm | 2.00 m | 13.3 px | 0.03 px | 0.06 px | 0.14 px |
| 10 mm | 3.00 m | 8.9 px | 0.01 px | 0.02 px | 0.06 px |
| 10 mm | 4.00 m | 6.7 px | 0.01 px | 0.01 px | 0.03 px |
| 20 mm | 0.30 m | 177.8 px | 1.24 px | 2.47 px | 6.18 px |
| 20 mm | 0.50 m | 106.7 px | 0.44 px | 0.89 px | 2.22 px |
| 20 mm | 0.75 m | 71.1 px | 0.20 px | 0.40 px | 0.99 px |
| 20 mm | 1.00 m | 53.3 px | 0.11 px | 0.22 px | 0.56 px |
| 20 mm | 1.50 m | 35.6 px | 0.05 px | 0.10 px | 0.25 px |
| 20 mm | 2.00 m | 26.7 px | 0.03 px | 0.06 px | 0.14 px |
| 20 mm | 3.00 m | 17.8 px | 0.01 px | 0.02 px | 0.06 px |
| 20 mm | 4.00 m | 13.3 px | 0.01 px | 0.01 px | 0.03 px |

Maximum distance for the floor (px_height = 4000 × h ÷ 1.5d):

- 10 mm glyph: 16 px at **1.67 m**, 14 px at **1.90 m**, 12 px at **2.22 m**
- 20 mm glyph: 16 px at **3.33 m**, 14 px at **3.81 m**, 12 px at **4.44 m**

## What the measurement actually did

1. The line `김밥 3,500원 라면 4,500원 계란찜 3,000원` in Noto Sans CJK KR Regular at font sizes 8, 10, 12, 14, 16, 20, 24, 32 px, drawn on a 255 canvas with 12 px padding.
2. Optional separable Gaussian blur with σ 0 or 0.5 or 0.8 px, then Gaussian noise σ = 4, clipped to 0–255 and rounded.
3. Otsu on the whole patch histogram; Sauvola with a 25 px box mean/std, k = 0.2, R = 128; predicted ink = darker than the threshold.
4. Ground truth = the clean render thresholded at 128. Recall and precision are pixel counts against it.
5. Counters: for each glyph cell (ink column runs in the clean reference merged across 1 px gaps), count 4-connected background components of at least 2 px that do not touch the cell border; the share kept compares the thresholded image with the clean reference for cells that had at least one counter in the clean render.
6. Geometry: px_height = 4000 · h ÷ (1.5 · d); blur diameter b = f² · Δ ÷ (N · s₀²) on the sensor, divided by the 2.81 µm pitch.

## Limits

The glyphs are a synthetic font render, not a photograph of a printed menu: no lighting gradient, no gloss, no JPEG, no keystone, no hand shake, no camera sharpening, and no OCR recognizer after the threshold — precision and counters describe what a binarizer can hand to OCR, not character accuracy. The defocus model is a thin-lens circle-of-confusion formula at a fixed f/1.8 with an estimated 7.5 mm focal length (crop 3.2), and it ignores diffraction and the phone's own multi-frame processing. The Sauvola window of 25 px is arbitrary and large relative to 8–14 px glyphs; a smaller window behaves differently. The numbers describe the direction and size of each effect, not any particular phone.

For a Korean menu, sign or receipt, **Photo Read (포토리드)** is a free Android app that reads the text in a photo, translates it and reads it aloud — Korean, English, Chinese and Japanese, processed on the device, no account. A blurry or very small photo can be misread: move closer, or check the numbers again on screen.

- Google Play: https://play.google.com/store/apps/details?id=io.cho.photo_read
- TinyLaunch: https://www.tinylaunch.com/launch/33726-photo-read
