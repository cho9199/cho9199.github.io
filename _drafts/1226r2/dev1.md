# A 1° twist during the exposure: rotational motion blur on a 32 px Hangul line is 5× worse at the edges than at the centre (synthetic)

When a Korean receipt or sign is photographed in the hand, the phone does not only move sideways — it also **rotates a little** while the shutter is open. A sideways slide smears every glyph the same amount; a small twist does not. The pixels near the rotation centre barely move, while the ends of a full-width line travel several pixels and turn into a smear. This post measures that on a synthetic 32 px Hangul receipt line: how much of the ink mask survives a 0.5–4° twist in the centre, the middle and the edge of the same line.

The line is `김밥 3,500원 라면 4,500원 계란찜 3,000원` (25 non-space characters, 592 × 58 px) rendered with Noto Sans CJK KR Regular at 32 px, soft lens blur σ = 0.8 px, then averaged over 9 rotations spread linearly across ±θ/2 around the image centre. The mask is Otsu's threshold, compared with the same line with no twist (Otsu on the lens-blurred frame).

Short version:

- **The smear follows the radius, not the glyph.** Mean radius of the three zones: centre 44.5 px, middle 131.1 px, edge 238.6 px. At a **1° twist** that is **0.78 px in the centre, 2.29 px in the middle and 4.16 px at the edge** — 5.3× more at the edge than at the centre.
- **At 1°, the centre is essentially untouched: IoU 0.949.** The middle falls to **0.872** and the edge to **0.804**.
- **At 2°:** centre **0.865**, middle **0.740**, edge **0.616** (smear 1.55 / 4.58 / 8.33 px).
- **At 4°** — a fairly ordinary hand wobble — centre still **0.775**, but the edge is **0.482** (3.10 vs 16.66 px of smear). The whole-frame IoU is 0.587, so a single number hides that half the line is still readable.
- **The biggest single step is between 0.5° and 1°.** Edge IoU goes 0.933 → 0.804 while the centre goes 0.982 → 0.949. A twist five times smaller than a degree is already a quarter of the edge loss of a 2° twist.
- **Practical read:** when a sign fills the frame, a crop to the central half keeps the sharpest glyphs; and holding the phone steadier (or leaning it on something) pays most at the ends of a long line, not in the middle.

## The table

| Twist θ | Smear centre / mid / edge (px) | IoU centre | IoU mid | IoU edge | IoU whole frame |
|---:|---:|---:|---:|---:|---:|
| 0.5° | 0.39 / 1.14 / 2.08 | 0.982 | 0.955 | 0.933 | 0.954 |
| 1.0° | 0.78 / 2.29 / 4.16 | **0.949** | **0.872** | **0.804** | 0.864 |
| 1.5° | 1.16 / 3.43 / 6.25 | 0.899 | 0.783 | 0.704 | 0.781 |
| 2.0° | 1.55 / 4.58 / 8.33 | **0.865** | **0.740** | **0.616** | 0.721 |
| 3.0° | 2.33 / 6.87 / 12.49 | 0.818 | 0.647 | 0.519 | 0.639 |
| 4.0° | 3.10 / 9.15 / 16.66 | **0.775** | **0.570** | **0.482** | 0.587 |

Zones: centre |x − cx| < 80 px, middle 80–180 px, edge ≥ 180 px. Smear = mean radius of the zone × θ in radians. IoU is computed inside each zone against the unrotated lens-blurred reference mask.

## What the measurement actually did

1. Render the receipt line with PIL `ImageFont.truetype("NotoSansCJKkr-Regular", 32)` at native size on white, 12 px margin.
2. Apply the lens softness: Gaussian blur σ = 0.8 px.
3. For each θ ∈ {0.5, 1.0, 1.5, 2.0, 3.0, 4.0} degrees, take 9 copies rotated by θ(k/8 − ½) around the image centre with `cv2.getRotationMatrix2D` and `cv2.warpAffine`, and average them (a box shutter of 9 samples).
4. Otsu threshold (`THRESH_BINARY_INV + THRESH_OTSU`) on the 8-bit averaged frame. Reference mask = Otsu on the step-2 frame (θ = 0).
5. Score per zone: IoU of twisted vs reference mask restricted to the zone; whole-frame IoU for comparison.

## Limits

Synthetic, one printed typeface, one line, one glyph size (32 px), one line width (592 px), one lens blur, no sensor noise, no JPEG step, no perspective, no OCR model after the mask. Rotation is taken about the image centre; a real hand pivots around the wrist, which is usually outside the frame, so the gradient in a real photo can be flatter or steeper. The angle of a real wobble is unknown — 0.5–4° is a range to show the curve, not a measured phone. The numbers describe the mechanism (twist blur is radial) and where the knee sits at this size, not a camera specification.

If you photograph Korean receipts, signs or price boards and want the text read, translated (Korean, English, Chinese, Japanese) and spoken aloud on the phone, I maintain **Photo Read**, a free Android app that does it on the device.

- Google Play: https://play.google.com/store/apps/details?id=io.cho.photo_read
- TinyLaunch: https://www.tinylaunch.com/launch/33726-photo-read
