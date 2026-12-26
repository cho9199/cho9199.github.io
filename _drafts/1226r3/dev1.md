# A curled receipt is a cylinder: a 10–70° wrap squeezes a 32 px Hangul line horizontally — edge ink area falls to 58% at 70° (synthetic)

Thermal receipts curl. You pull one out of a wallet or hold it in one hand and the paper bows around your thumb, so in the photo it is no longer a flat rectangle: it is a slice of a cylinder wrapped around a vertical axis. A flat page keeps every glyph the same width; a curled one does not. The middle keeps its width, while letters near the left and right ends are squeezed horizontally by cos θ, where θ is the angle the paper has turned away from facing the camera. This post measures that squeeze on a synthetic 32 px Hangul receipt line at half-angles from 10° to 70°, and checks what survives of the ink and of the glyph counters (the enclosed holes inside ㅁ, ㅇ, ㅎ …).

The line is `김밥 3,500원 라면 4,500원 계란찜 3,000원` (25 non-space characters, 592 × 58 px) rendered with Noto Sans CJK KR Regular at 32 px and lens blur σ = 0.8 px. The curved view is sampled exactly from the projection of a cylinder of radius R = (line half-width)/θ_max: a column at arc length s from the centre lands at x = R sin(s/R), so the local horizontal scale is cos(s/R). The mask is Otsu's threshold.

Short version:

- **The compression is purely geometric and known in advance.** Edge scale cos θ_max: **0.985 at 10°, 0.940 at 20°, 0.866 at 30°, 0.707 at 45°, 0.500 at 60°, 0.342 at 70°.** In a pixel font the same 32 px glyph becomes **22.6 px wide at 45°, 16.0 px at 60° and 10.9 px at 70°** at the very edge of the line — while its height stays 32 px.
- **The whole line gets shorter.** Projected width 592 px → **589 / 580 / 565 / 533 / 490 / 456 px** (0.995 → 0.770 of the flat width) across 10–70°.
- **The squeeze is not uniform.** At 70° the measured mean cos θ is **0.973 in the centre third, 0.819 in the middle third and 0.537 in the edge third** — the centre of the line is almost untouched while the ends lose nearly half their width.
- **Edge ink area follows the cosine.** Curved ink pixels ÷ straight ink pixels in the edge third: **1.055, 0.992, 0.933, 0.847, 0.660, 0.577** at 10–70°. The edge third's 198 columns occupy **196 / 190 / 178 / 156 / 128 / 104 px** in the curved frame.
- **No glyph counter closed in this line — even at 70°.** In the edge zone the straight mask has 7 enclosed counters and the curved mask has 7 at every angle from 10° to 70° (centre 6→6, mid 4→4–5). The squeeze is horizontal only, and the strokes keep their 32 px height, so at 32 px a counter can be flattened to about half its width and still stay open. The earlier synthetic that closed counters needed a uniform downscale to 12–14 px (both axes).
- **Where the curl starts to matter is the combination.** At 60–70° the edge glyph is an 11–16 px wide column of ink that still has 32 px-tall strokes — a shape an OCR model trained on normal Hangul proportions has seen rarely. The curl itself does not erase the glyph; it moves the edge of the line to the narrow-glyph limit where one more factor (motion blur, noise, JPEG) decides.

## The table

| Half-angle θ_max | Radius R (px) | Projected line width | Edge scale cos θ_max | Mean cos: centre / mid / edge | Edge ink area ratio | Edge counters straight → curved | Edge columns 198 → |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 10° | 1693 | 589 px (0.995) | 0.985 | 0.999 / 0.996 / 0.989 | 1.055 | 7 → 7 | 196 |
| 20° | 847 | 580 px (0.980) | 0.940 | 0.998 / 0.984 / 0.957 | 0.992 | 7 → 7 | 190 |
| 30° | 564 | 565 px (0.954) | 0.866 | 0.995 / 0.965 / 0.905 | 0.933 | 7 → 7 | 178 |
| 45° | 376 | 533 px (0.900) | 0.707 | 0.989 / 0.922 / 0.793 | 0.847 | 7 → 7 | 156 |
| 60° | 282 | 490 px (0.828) | 0.500 | 0.980 / 0.865 / 0.648 | 0.660 | 7 → 7 | 128 |
| 70° | 242 | 456 px (0.770) | 0.342 | 0.973 / 0.819 / 0.537 | 0.577 | 7 → 7 | 104 |

Zones are equal thirds of the half arc: centre |s| < W/6, middle W/6–W/3, edge ≥ W/3. R is in the same pixels as the 32 px glyph. If the glyph is about 2.5 mm tall on paper, R = 376 px is roughly a 30 mm radius roll (a receipt rolled over two fingers) and R = 242 px is about 19 mm.

## What the measurement actually did

1. Render the receipt line with PIL at 32 px on white, 12 px margin; Gaussian blur σ = 0.8 px (lens softness).
2. For each half-angle θ_max, set R = (W−1)/2 / θ_max (radians), sample the blurred line at source column s = R·arcsin(x/R) for every output column x ∈ [−R sin θ_max, +R sin θ_max]. Paper area outside the arc is white.
3. Otsu threshold the curved 8-bit frame (`THRESH_BINARY_INV + THRESH_OTSU`); the straight reference is Otsu on the flat blurred line.
4. Per arc-length zone: mean cos θ (theoretical local scale), ink pixel count curved vs straight, and the number of enclosed background components (holes that do not touch the border — the glyph counters) on both masks.
5. Report the projected width of the full line and the number of output columns the edge third occupies.

## Limits

Synthetic, one typeface, one line, one glyph size (32 px), one lens blur, no sensor noise, no JPEG, no perspective. The cylinder axis is vertical and straight: real curled paper also bends the baseline, changes lighting across the curve, and foreshortens differently near the camera. Otsu was applied after resampling, so the threshold saw slightly different stroke edges than a real sensor would. The counters were counted on binary masks, not with an OCR model: whether a real recogniser drops 11–16 px wide edge glyphs is not measured here. Treat the numbers as the geometry — they follow directly from cos θ — and the hole counts as one synthetic sample at 32 px.

If you photograph Korean receipts, price boards or signs and want the Korean text read, translated (Korean, English, Chinese, Japanese) and spoken aloud on the phone — holding the paper as flat as you can — I maintain **Photo Read**, a free Android app that does it on the device.

- Google Play: https://play.google.com/store/apps/details?id=io.cho.photo_read
- TinyLaunch: https://www.tinylaunch.com/launch/33726-photo-read
