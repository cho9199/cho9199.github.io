# Korean menu boards in four colour pairs: white-on-red vs black-on-white — Otsu precision moves ≤0.03, blur decides (synthetic)

Korean restaurant and snack-bar boards are rarely black on white: white on a red panel, yellow on black, black on yellow, white on blue or green. So I asked whether colour contrast itself changes what a simple threshold sees before OCR — the same Hangul menu line, 10 / 12 / 16 / 24 px glyphs, three defocus levels, eight foreground/background pairs.

Setup in one line: one Hangul menu line (김밥 3,500원 라면 4,500원 계란찜 3,000원), Noto Sans CJK KR Regular, rendered as RGB in eight pairs with anti-aliased coverage; Gaussian defocus σ = 0.0 / 0.5 / 0.8 px; independent channel noise σ = 4; **Rec.601 luma on the gamma-encoded sRGB values** (what a JPEG hands to an OCR pipeline); **Otsu** on the luma patch, with the ink taken as the class whose mean is farther from the background luma (so a white-on-red board is not read inverted); metrics against the clean α ≥ 0.5 mask are ink recall, precision and the share of enclosed glyph counters kept. WCAG 2.1 contrast is reported from linearised relative luminance.

Short version:

- **Colour pair barely matters once luma contrast is real.** At fixed size and blur, Otsu precision spread across all eight pairs is **0.018 (σ 0.0), 0.011–0.023 (σ 0.5) and 0.026–0.027 (σ 0.8)** — a **5.4:1** green-on-white board and a **21:1** black-on-white board land within 0.03 of each other. The luma gap is 167.6 to 255 on a 0–255 scale, far above the σ 4 noise.
- **Recall never moves.** Ink recall stays **0.999–1.000** in every one of the 96 conditions (8 pairs × 4 sizes × 3 blurs).
- **Defocus at small sizes is what costs precision.** σ 0.8 at 16 px: precision **0.525–0.552** (counters kept 78% for every pair); at 12 px **0.481–0.506** (71–82%); at 10 px **0.459–0.481** (60–73%); at 24 px **0.790–0.798** (100%).
- **Yellow on black is the weakest of the eight at 10 px** with σ 0.8: counters kept **60%** (precision 0.459), the lowest counter share in the set; black on white is 67% and white on blue / green / red-on-white 67%.
- **Without blur, size alone is already fine.** σ 0.0 precision is 0.895–0.913 at 10 px, 0.895–0.904 at 12 px, 0.965–0.972 at 16 px, 0.956–0.970 at 24 px — the same for red, green, blue and yellow boards.
- **σ 0.5 leaves every counter intact at every size and pair** (100%), with precision 0.795–0.866.
- **Polarity, not contrast, is the trap.** A pipeline that assumes "dark ink on light paper" would threshold white-on-red, yellow-on-black, white-on-blue and white-on-green inverted — so the threshold has to pick the ink side from the background luma (or OCR has to handle inverted polarity).
- **Practical rule from the numbers:** judge a board by its **glyph size and sharpness**, not its colour. Hold the phone so the glyph is **16 px or more** and the photo is steady; a bright colour does not buy back a soft 10 px glyph, and 0.5 px of blur is the last one that keeps counters whole.

## Part A — the eight pairs

| Board (foreground on background) | WCAG 2.1 | Rec.601 luma fg | bg | luma gap |
|---|---:|---:|---:|---:|
| black on white (#000000 on #FFFFFF) | 21.00:1 | 0.0 | 255.0 | 255.0 |
| white on red (#FFFFFF on #C8102E) | 5.88:1 | 255.0 | 74.4 | 180.6 |
| yellow on black (#FFD400 on #111111) | 13.19:1 | 200.7 | 17.0 | 183.7 |
| black on yellow (#111111 on #FFD400) | 13.19:1 | 17.0 | 200.7 | 183.7 |
| white on blue (#FFFFFF on #1F4FBF) | 7.17:1 | 255.0 | 77.4 | 177.6 |
| white on green (#FFFFFF on #1E7A3C) | 5.38:1 | 255.0 | 87.4 | 167.6 |
| red on white (#C8102E on #FFFFFF) | 5.88:1 | 74.4 | 255.0 | 180.6 |
| green on white (#1E7A3C on #FFFFFF) | 5.38:1 | 87.4 | 255.0 | 167.6 |

## Part B — Otsu precision by pair, size and defocus

Precision against the clean α ≥ 0.5 ink mask (recall 0.999–1.000 throughout). "Counters kept" is the share of enclosed glyph holes still present after thresholding at σ 0.8.

| Pair | Size | σ 0.0 | σ 0.5 | σ 0.8 | Counters kept σ 0.8 |
|---|---:|---:|---:|---:|---:|
| black on white | 10 px | 0.910 | 0.799 | 0.481 | 67% |
| black on white | 12 px | 0.898 | 0.846 | 0.490 | 76% |
| black on white | 16 px | 0.971 | 0.863 | 0.546 | 78% |
| black on white | 24 px | 0.965 | 0.931 | 0.796 | 100% |
| white on red | 10 px | 0.907 | 0.806 | 0.466 | 73% |
| white on red | 12 px | 0.896 | 0.850 | 0.492 | 76% |
| white on red | 16 px | 0.972 | 0.866 | 0.535 | 78% |
| white on red | 24 px | 0.956 | 0.930 | 0.794 | 100% |
| yellow on black | 10 px | 0.898 | 0.803 | 0.459 | 60% |
| yellow on black | 12 px | 0.904 | 0.843 | 0.485 | 76% |
| yellow on black | 16 px | 0.970 | 0.859 | 0.525 | 78% |
| yellow on black | 24 px | 0.964 | 0.931 | 0.790 | 100% |
| black on yellow | 10 px | 0.913 | 0.795 | 0.473 | 67% |
| black on yellow | 12 px | 0.896 | 0.850 | 0.481 | 71% |
| black on yellow | 16 px | 0.965 | 0.861 | 0.537 | 78% |
| black on yellow | 24 px | 0.965 | 0.929 | 0.795 | 100% |
| white on blue | 10 px | 0.905 | 0.804 | 0.472 | 67% |
| white on blue | 12 px | 0.895 | 0.850 | 0.489 | 82% |
| white on blue | 16 px | 0.969 | 0.851 | 0.529 | 78% |
| white on blue | 24 px | 0.960 | 0.934 | 0.792 | 100% |
| white on green | 10 px | 0.904 | 0.804 | 0.473 | 67% |
| white on green | 12 px | 0.896 | 0.847 | 0.485 | 76% |
| white on green | 16 px | 0.968 | 0.855 | 0.537 | 78% |
| white on green | 24 px | 0.960 | 0.933 | 0.790 | 100% |
| red on white | 10 px | 0.908 | 0.804 | 0.479 | 67% |
| red on white | 12 px | 0.902 | 0.848 | 0.499 | 76% |
| red on white | 16 px | 0.972 | 0.858 | 0.552 | 78% |
| red on white | 24 px | 0.970 | 0.932 | 0.796 | 100% |
| green on white | 10 px | 0.907 | 0.809 | 0.476 | 67% |
| green on white | 12 px | 0.901 | 0.850 | 0.506 | 82% |
| green on white | 16 px | 0.971 | 0.863 | 0.551 | 78% |
| green on white | 24 px | 0.968 | 0.933 | 0.798 | 100% |

## What the model did

1. Rendered the menu line once per glyph height as anti-aliased ink coverage α, then composed RGB = background·(1 − α) + foreground·α, so edges are real colour mixtures, not 1-bit masks.
2. Applied Gaussian defocus per channel (σ 0 / 0.5 / 0.8 px) and added independent Gaussian noise σ 4 per channel, clipped to 0–255.
3. Converted to Rec.601 luma (Y = 0.299 R + 0.587 G + 0.114 B) on the gamma-encoded values — the luma a JPEG carries — rounded to 8 bits, and thresholded with Otsu (OpenCV, `THRESH_BINARY + THRESH_OTSU`).
4. Chose the ink class as the one whose mean luma is farther from the background colour's luma, so light-on-dark boards are handled.
5. Compared with the clean mask (α ≥ 0.5): ink recall, precision, and enclosed counters per glyph cell (merged column runs, holes ≥ 2 px).

## Limits

One synthetic typeface on a flat, evenly lit surface with no perspective, no uneven lighting, no JPEG compression, no reflection and no motion blur. Glyph sizes in pixels are the rendered cap height, not a print millimetre figure. The colour pairs are representative choices, not the gamut of real signs; a very low-contrast board (pale grey on white, or thin yellow on white) would of course fall below the noise floor, and so would a photo taken in dim light. Real OCR engines use colour and multi-channel information, not one luma threshold. The numbers show the direction and size of the threshold effect, not any particular camera or app.

For reading a Korean menu or sign from a photo, **Photo Read (포토리드)** is a free Android app: 4 read languages (Korean, English, Chinese, Japanese), translation and read-aloud, processing on the phone (first language pack download needs internet once), no account, ads (a short ad before read-aloud). TinyLaunch: https://www.tinylaunch.com/launch/33726-photo-read

- Google Play: https://play.google.com/store/apps/details?id=io.cho.photo_read
- TinyLaunch: https://www.tinylaunch.com/launch/33726-photo-read
