# Night-mode stacking on skin: +1 stop per frame doubling with a still hand — and half the fine texture gone with a 2 px drift (simulated)

Night mode on a phone is usually frame stacking: take several short exposures and average them. Averaging N frames of uncorrelated noise cuts the noise by √N — +0.5 stop at 2 frames, +1 stop at 4, +1.5 at 8, +2 at 16, +2.5 at 32. That is the promise on the box. The cost is that the frames must line up: the hand moves between exposures, and the alignment step that puts them back on top of each other resamples the picture. This post measures both halves on a synthetic 256 × 256 skin patch: how much the noise actually falls at dark photon levels with a still hand, and how much fine skin texture survives when each frame is shifted by a random sub-pixel offset before averaging.

The patch is light-medium skin (RGB 196, 146, 118) with a gentle shading gradient, correlated fine texture (Gaussian-blurred noise, σ 1.1 px, amplitude ±5 levels, clean high-pass σ = 2.60) and 30 small pores. Each frame is Poisson shot noise per channel at 100 / 40 / 20 / 10 photons per pixel at white, γ 2.2, plus 1.5 LSB read noise. N frames from 1 to 32 are averaged; with drift > 0 every frame after the first is resampled by a Gaussian offset (σ = 0.5, 1.0 or 2.0 px, bilinear). Metrics: error = std of (average − clean signal) in LSB; gain = log2(error of one noisy frame / error of the average); texture = high-pass σ of the average ÷ clean high-pass σ (1.0 = texture as clean as the original, > 1 = noise still dominating).

Short version:

- **A still hand gives exactly the textbook +1 stop per doubling.** At 100 photons/pixel the error falls **12.4 → 8.8 → 6.2 → 4.4 → 3.1 → 2.2 LSB** at 1, 2, 4, 8, 16, 32 frames: **0.50, 1.00, 1.50, 2.00, 2.49 stops.** The same curve at 40 photons (19.9 → 3.6 LSB), 20 photons (29.7 → 5.4 LSB) and 10 photons (46.9 → 9.1 LSB).
- **The gain does not depend on how dark it is** — 0.49–0.50 stops at 2 frames, 0.98–1.00 at 4, 1.47–1.50 at 8, 1.94–2.00 at 16, 2.37–2.49 at 32, identical across a 10× range of photon counts. Only the *absolute* noise floor differs: at 10 photons even 32 aligned frames leave **9.1 LSB** of error, **2.33×** the clean texture, so the frame is still visibly grainy.
- **Drift does not make the noise number worse — and that is the trap.** With 1 px drift, 32 frames at 40 photons show a *better* error (2.64 LSB, 2.91 stops) than the aligned stack (3.55 LSB, 2.48 stops). Bilinear resampling averages four neighbouring pixels, which smears noise and texture together.
- **The texture ratio shows the price.** At 100 photons, 32 frames: **1.146 with a still hand, 0.906 at 0.5 px drift, 0.731 at 1 px, 0.535 at 2 px** — with a 2 px wobble roughly half of the clean high-pass detail is gone. At 40 photons: 1.344 → 1.085 → 0.925 → 0.681. At 8 frames the drop is already visible: 100 photons 1.495 (still) → 0.871 (2 px).
- **Practical read:** stacking buys stops only as long as the phone is held still (or braced). Every pixel of drift trades skin texture for what looks like a cleaner number. And in near-dark light, stacking alone does not save the shot: get closer to a lamp first, then let the stack work.

## Table A — still hand (drift 0)

| Photons/px | Error 1 frame (LSB) | 2 | 4 | 8 | 16 | 32 | Gain at 32 frames |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 100 | 12.41 | 8.78 | 6.21 | 4.40 | 3.11 | 2.21 | +2.49 stops |
| 40 | 19.87 | 14.11 | 9.99 | 7.05 | 4.99 | 3.55 | +2.48 stops |
| 20 | 29.73 | 21.06 | 14.93 | 10.58 | 7.54 | 5.40 | +2.46 stops |
| 10 | 46.92 | 33.37 | 23.72 | 16.93 | 12.27 | 9.06 | +2.37 stops |

High-pass texture ratio (clean = 1.0) at the same settings: 100 photons 3.29 → 1.15 (1→32 frames); 40 photons 5.09 → 1.34; 20 photons 7.39 → 1.66; 10 photons 11.69 → 2.33.

## Table B — drift, 32 frames

| Photons/px | Drift σ | Error (LSB) | Gain vs 1 frame | Texture ratio |
|---:|---:|---:|---:|---:|
| 100 | 0 px | 2.21 | +2.49 | 1.146 |
| 100 | 0.5 px | 1.64 | +2.92 | 0.906 |
| 100 | 1.0 px | 1.97 | +2.66 | 0.731 |
| 100 | 2.0 px | 2.57 | +2.27 | 0.535 |
| 40 | 0 px | 3.55 | +2.48 | 1.344 |
| 40 | 0.5 px | 2.72 | +2.87 | 1.085 |
| 40 | 1.0 px | 2.64 | +2.91 | 0.925 |
| 40 | 2.0 px | 3.29 | +2.59 | 0.681 |
| 10 | 0 px | 9.06 | +2.37 | 2.332 |
| 10 | 2.0 px | 7.22 | +2.70 | 1.500 |

## What the measurement actually did

1. Build the 256 × 256 clean patch (RGB base × shading × (1 + (texture + pores)/255)).
2. For each photon level, capture frames: Poisson(linear × photons), back through γ 2.2 to 8-bit, add Gaussian read noise σ 1.5 LSB.
3. With drift, shift each frame after the first by an independent Gaussian offset (σ as tabulated) with `cv2.warpAffine`, bilinear, reflected border.
4. Average the first N frames in order (N = 1, 2, 4, 8, 16, 32) and record std(average − clean) over all pixels/channels, and high-pass σ (grey − Gaussian blur σ 3 px).
5. gain = log2(error of the single noisy frame of that photon level / error of the average).

## Limits

Synthetic skin, one patch, one texture amplitude, one read-noise value, no colour denoising, no sharpening after the merge, no de-ghosting. The drift here is a fresh random Gaussian offset per frame that keeps growing the blur — a real night mode aligns frames first (feature or gyroscope based) and then merges, so its drift is sub-pixel after alignment, or produces visible seams if alignment fails. Bilinear resampling is the only interpolation used here. The numbers describe the mechanism — the √N gain and the texture/blur trade — not a particular phone's night mode.

If you shoot selfies at night and want the skin tone to stay natural — light and tone filters, nothing more — I maintain **BboshaCam**, a free Android camera with four modes (portrait, photo, landscape, night), light and skin-tone filters, brightness / tint / skin-tone / sharpness sliders, and no account.

- Google Play: https://play.google.com/store/apps/details?id=io.cho.bbocam
- AppRater: https://apprater.net/a/bboshacam
