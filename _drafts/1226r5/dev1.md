# A dry pen costs Otsu 10% of the stroke: handwritten receipt digits at 24-32 px (synthetic)

A printed receipt has one ink density on white paper. A handwritten one — a delivery note, a 수기 영수증, a price scribbled on a memo pad — has a pen that runs dry along a stroke, thin ballpoint lines, and a page that is brighter on one side than the other. Every OCR front end still has to make the same first decision: turn the grayscale patch into black ink and white paper. The usual default is a single global threshold (Otsu). The alternative is a local one (Sauvola).

So I built a small synthetic test: digit skeletons drawn as pen strokes, with the stroke ink fading from full to a third along its length, under a 0–30% illumination gradient, at 24 px and 32 px glyph height. Then I asked which threshold keeps the strokes whole.

Setup in one line: 56 × 48 px patches, 10 digit skeletons (0–9), 3 draws each, pen width 3.0 px at 32 px glyph height and 2.2 px at 24 px, paper 235 with a horizontal illumination gradient, ink 18, Gaussian noise σ = 4, ground truth = the geometric stroke mask. Binarizers: Otsu on the patch histogram; Sauvola with window 25, k = 0.2, R = 128. Metrics: ink recall and precision against the geometric mask, and the share of glyphs whose binarized ink splits into **more 8-connected components (area ≥ 4 px) than the glyph has pen strokes** — a broken stroke is what actually breaks recognition.

Short version:

- **With a full pen, both binarizers are fine.** At 32 px, Otsu gets recall **0.999** / precision **0.981**, Sauvola 1.000 / 0.900. At 24 px Otsu is 1.000 / **0.921**, Sauvola 1.000 / 0.830.
- **A dry pen costs Otsu about 10 points of recall at 32 px.** With the ink fading 0.95 → 0.30 along the stroke, Otsu recall falls to **0.904** (32 px) while Sauvola holds **0.955**; at 24 px it is 0.924 vs **0.971**.
- **At 24 px, a light pen plus a 30% light gradient breaks global thresholding.** Otsu precision collapses from 0.929 to **0.638** and **16.7%** of digits fragment into extra components; Sauvola stays at **0.920** precision and **0%** fragmented. At 32 px the same condition costs Otsu 10.0% fragmented glyphs (precision 0.896) and Sauvola 0%.
- **Sauvola's robustness is paid for in edge width.** With a full pen at 24 px, Otsu precision (0.921) is 9 points better than Sauvola (0.830): the local threshold inks the anti-aliased halo around each stroke. That is harmless for recognition but inflates ink area and can merge two close pen lines.
- **Practical rule from the numbers:** keep handwritten digits at **32 px glyph height or more** — at that size Otsu alone is safe unless the pen is dry (0.904 recall, 3.3% fragmented). If you have to work at 24 px, use a local threshold, because the global one fragments 1 in 6 glyphs as soon as the paper has a light gradient.

## All 12 conditions

Mean over 30 glyphs (10 digits × 3 draws) per condition. "Fragment" = share of glyphs with more connected components than pen strokes.

| Glyph height | Pen pressure | Light gradient | Otsu recall | Otsu precision | Otsu fragment | Sauvola recall | Sauvola precision | Sauvola fragment |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| 32 px | full | 0% | 0.999 | 0.981 | 0.0% | 1.000 | 0.900 | 0.0% |
| 32 px | full | 30% | 0.998 | 0.978 | 0.0% | 1.000 | 0.901 | 0.0% |
| 32 px | light (0.5) | 0% | 0.989 | 0.983 | 0.0% | 0.987 | 0.976 | 0.0% |
| 32 px | light (0.5) | 30% | 0.987 | 0.896 | 10.0% | 0.985 | 0.977 | 0.0% |
| 32 px | dry (0.95→0.30) | 0% | 0.904 | 0.971 | 0.0% | 0.955 | 0.950 | 0.0% |
| 32 px | dry (0.95→0.30) | 30% | 0.905 | 0.968 | 3.3% | 0.951 | 0.951 | 0.0% |
| 24 px | full | 0% | 1.000 | 0.921 | 0.0% | 1.000 | 0.830 | 0.0% |
| 24 px | full | 30% | 1.000 | 0.918 | 0.0% | 1.000 | 0.829 | 0.0% |
| 24 px | light (0.5) | 0% | 0.995 | 0.929 | 0.0% | 0.996 | 0.922 | 0.0% |
| 24 px | light (0.5) | 30% | 0.995 | 0.638 | 16.7% | 0.997 | 0.920 | 0.0% |
| 24 px | dry (0.95→0.30) | 0% | 0.924 | 0.937 | 0.0% | 0.971 | 0.909 | 0.0% |
| 24 px | dry (0.95→0.30) | 30% | 0.940 | 0.764 | 3.3% | 0.974 | 0.908 | 0.0% |

## What the measurement actually did

1. Ten digit skeletons (0–9) drawn as one or two pen strokes (a "4" has two, a "0" one) at 4× supersampling, resampled to the patch, with ±0.012 wobble per vertex.
2. Ink level painted along each stroke: `full` = 1.0 everywhere, `light` = 0.5, `dry` = linear 0.95 at the stroke start to 0.30 at its end (a pen running out of ink).
3. Patch = paper × (1 − coverage) + ink × coverage, with paper 235 scaled by a horizontal illumination ramp (1.0 → 0.85 for a 30% gradient) and Gaussian noise σ = 4.
4. Otsu threshold from the 256-bin histogram of the patch; Sauvola threshold per pixel with a 25 × 25 mean/std box, k = 0.2, R = 128.
5. Against the geometric mask (coverage > 0.5 before pressure), count true/false ink pixels for recall and precision, and count 8-connected components (size ≥ 4 px) for the fragmentation share.

## Limits

Synthetic skeletons, not scans of real handwriting: no pen texture, no ballpoint skipping, no paper grain, no camera blur, rotation or JPEG compression, one noise level (σ = 4), one Sauvola setting, and a geometric ground truth rather than a human-labelled one. The digits are drawn to be legible at 24 px, which real hurried handwriting often is not — real results will be lower across the board, but the *relative* failure (global threshold breaks when the ink fades and the page has a gradient) is the part that should carry over. Read the numbers as a direction, not a benchmark.

If you photograph a handwritten receipt or a note in a restaurant, **Photo Read** is a free Android app that reads text from a photo, translates it and speaks it aloud, on-device, with no account — 4 languages (Korean, English, Chinese, Japanese), first language pack downloaded once.

- Google Play: https://play.google.com/store/apps/details?id=io.cho.photo_read
- TinyLaunch: https://www.tinylaunch.com/launch/33726-photo-read
