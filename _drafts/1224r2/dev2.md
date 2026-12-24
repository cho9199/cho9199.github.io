# Stacking a warm filter and a saturation boost: the order changes skin colour by up to ΔE 5.3 (measured)

Most camera apps let you stack a light filter on top of a colour slider and never tell you that **the order is part of the recipe**. A warm light filter is (to first order) a diagonal gain per channel; a saturation boost is a matrix with off-diagonal terms. Diagonal matrices and general matrices do not commute — so "warm first, then colour" and "colour first, then warm" are two different pictures.

I modelled both orders on **six Fitzpatrick skin swatches** in linear sRGB and measured CIE L*a*b* (D65) differences. Short version: the two orders differ by **ΔE 3.3 to 5.3** (mean 4.53, max 5.33 at Fitzpatrick V #9E6646), and both differ from the untouched swatch by **ΔE 12–24** — so the order is a fifth to a third of the whole filter's effect. Warm + brightness gamma differs by up to **ΔE 2.27**; saturation + brightness by up to **ΔE 2.11**.

## Model

- Colours: six skin swatches, `#F8D5C2`, `#F1C2A5`, `#E0AC85`, `#C68664`, `#9E6646`, `#62402D` (Fitzpatrick I–VI approximations), converted with the standard sRGB transfer function to linear RGB.
- **Warm light filter**: diagonal gain in linear RGB, `(R ×1.10, G ×1.01, B ×0.84)`. B is pulled down most, which is what a warm lamp filter does.
- **Saturation boost**: `out = s·x + (1 − s)·L(x)·1` with `s = 1.30` and `L` the Rec.709 luma weights (0.2126, 0.7152, 0.0722), applied in linear RGB.
- **Brightness lift**: a gamma on the sRGB-encoded value, `γ = 0.85` (brighter), then back to linear.
- Order **AB** means filter A first: `f_B(f_A(x))`; order **BA** means B first.
- Colour difference: CIE L*a*b* with D65, **ΔE76** (plain Euclidean), from linear sRGB → XYZ (IEC sRGB matrix) → Lab. Output RGB shown as clipped sRGB 8-bit to show where a channel saturates.

## Warm filter ↔ saturation: order changes the result by ΔE 3.3–5.3

| Swatch | ΔE to original, warm→sat | ΔE to original, sat→warm | ΔE between orders | RGB warm→sat | RGB sat→warm |
|---|---:|---:|---:|---|---|
| Fitzpatrick I #F8D5C2 | 18.01 | 14.27 | 3.92 | 255, 211, 164 | 255, 212, 171 |
| Fitzpatrick II #F1C2A5 | 20.68 | 16.56 | 4.38 | 255, 191, 131 | 255, 192, 139 |
| Fitzpatrick III #E0AC85 | 23.40 | 18.66 | 5.03 | 246, 169, 93 | 245, 169, 104 |
| Fitzpatrick IV #C68664 | 24.25 | 19.45 | 5.23 | 220, 129, 60 | 219, 130, 71 |
| Fitzpatrick V #9E6646 | 23.38 | 18.43 | **5.33** | 176, 97, 30 | 176, 98, 42 |
| Fitzpatrick VI #62402D | 15.03 | 11.99 | 3.29 | 110, 61, 23 | 109, 62, 29 |
| **Mean / max** | | | **4.53 / 5.33** | | |

The commutator of the two matrices has a Frobenius norm of **0.0453** — small, as it should be for two gentle filters, but it lands directly on the blue channel, which is where skin tone is most sensitive.

The reason is simple once written out: saturation re-adds a **grey equal to the luma of whatever it is given**. Warm-then-saturate computes that grey from already-warmed channels; saturate-then-warm warms a grey that was computed from the original colours. The blue channel is pulled down by the warm filter (×0.84) but its share of luma is only 0.0722, so the saturation step does not compensate it.

Notice also that **warm→sat is the stronger order** in every row (ΔE to original 15.0–24.3 against 12.0–19.5): warming first and boosting saturation after amplifies the warm shift. And in the two lightest swatches the red channel clips at 255 in both orders — any comparison above that point is between clipped colours.

## Warm filter ↔ brightness lift: up to ΔE 2.27

| Swatch | ΔE to original, warm→γ | ΔE to original, γ→warm | ΔE between orders |
|---|---:|---:|---:|
| Fitzpatrick I | 6.22 | 7.82 | **2.27** |
| Fitzpatrick II | 5.69 | 6.77 | 1.26 |
| Fitzpatrick III | 5.41 | 6.23 | 1.12 |
| Fitzpatrick IV | 6.20 | 6.78 | 0.96 |
| Fitzpatrick V | 6.99 | 7.43 | 0.76 |
| Fitzpatrick VI | 7.77 | 8.10 | 0.50 |
| **Mean / max** | | | **1.15 / 2.27** |

Gamma is applied to the sRGB-encoded value, so it is non-linear in linear light: brightening first changes how much the warm gain moves the mid-tones. The gap shrinks as the skin gets darker (0.50 at Fitzpatrick VI) because γ 0.85 acts less on already-low encoded values.

## Saturation ↔ brightness lift: up to ΔE 2.11

| Swatch | ΔE to original, sat→γ | ΔE to original, γ→sat | ΔE between orders |
|---|---:|---:|---:|
| Fitzpatrick I | 2.72 | 2.83 | 0.31 |
| Fitzpatrick II | 4.90 | 4.70 | 0.37 |
| Fitzpatrick III | 8.06 | 7.38 | 0.91 |
| Fitzpatrick IV | 10.58 | 9.57 | 1.40 |
| Fitzpatrick V | 13.44 | 11.78 | **2.11** |
| Fitzpatrick VI | 10.81 | 10.19 | 1.02 |
| **Mean / max** | | | **1.02 / 2.11** |

## Single filters, for reference

| Swatch | warm only | saturation only | brightness γ only |
|---|---:|---:|---:|
| Fitzpatrick I | 9.18 | 5.40 | 2.91 |
| Fitzpatrick II | 8.43 | 8.45 | 4.05 |
| Fitzpatrick III | 7.46 | 11.73 | 4.88 |
| Fitzpatrick IV | 6.49 | 13.59 | 5.71 |
| Fitzpatrick V | 5.25 | 14.06 | 5.94 |
| Fitzpatrick VI | 3.85 | 8.58 | 6.22 |

A single saturation boost at 1.30 already moves dark skin by ΔE 13–14; stacking a warm filter in front of it moves the same swatch by ΔE 23.4 (warm→sat) or 18.4 (sat→warm). If you are tuning by eye, the top of that range is not a subtle adjustment.

## What I do about it in BboshaCam

BboshaCam (뽀샤캠) is a free Android camera that does its adjustments on the capture screen: four modes (portrait, photo, landscape, night), light and skin-tone filters, dog and cat filters, and sliders for brightness, colour, skin tone and sharpness. The results above come from the order question that comes up whenever two of those are used together.

1. **Pick one filter, then move one slider.** Every extra stacked step changes what the previous one means; the order differences here (ΔE up to 5.3) are about the size of a visible shift on a face.
2. **If you stack, know the direction.** Warm first, saturation after, gives the stronger warm result; the reverse is milder (ΔE 18.4 vs 23.4 on Fitzpatrick V at these settings).
3. **Watch the red channel on light skin.** The two lightest swatches hit 255 in R before anything else clips; once a channel clips, later steps cannot undo it.
4. **Decide light before colour in the scene.** The cheapest filter is still where you stand: narrowing the light mix in the room moves skin tone more than any matrix in this table.

## Limits

- The parameter values (R ×1.10, G ×1.01, B ×0.84; saturation 1.30; γ 0.85 applied to sRGB) are illustrative — this is a linear-algebra model of *how such filters behave*, not a reverse-engineering of any app's private pipeline.
- ΔE76 (not CIEDE2000), D65 white, six swatches sampled from typical Fitzpatrick sRGB values rather than measured faces; no metamerism, no camera colour matrix, no tone curve or highlight roll-off beyond the 8-bit clipping shown.
- Sharpness (a spatial operator) is not included; it changes local contrast and would need a different measurement.
- The script is plain Python (NumPy), takes a fraction of a second, and prints every number in these tables.

BboshaCam is on [Google Play](https://play.google.com/store/apps/details?id=io.cho.bbocam) — free, with ads, no account — and the app is listed on [AppRater](https://apprater.net/a/bboshacam) where you can rate it.
