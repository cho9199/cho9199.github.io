# What night-mode denoising does to skin texture: a bilateral sweep on a synthetic 256×256 skin patch (measured)

Every phone camera now ships a "night mode" that denoises the frame before you ever see it — and the first thing a strong denoiser eats on a face is not colour or brightness, it is **texture**: pores, fine lines, the small variation that makes skin look like skin instead of a smooth gradient. This post measures that trade-off on one synthetic patch: how much noise a bilateral filter removes at night light levels, and how much fine texture it takes with it.

The patch is 256×256 px of light-medium skin (sRGB 196, 146, 118) with a gentle shading gradient, a correlated fine texture (Gaussian-blurred σ = 1.1 px, ±5 levels) and 30 small darker pores. Noise is a per-channel Poisson photon model with γ 2.2: 100, 40, 20 and 10 photons per pixel at white, plus 1.5 LSB of read noise. The denoiser is OpenCV's `bilateralFilter(d = 9, sigmaColor ∈ {10, 25, 50, 100, 200}, sigmaSpace = 9)`.

Two numbers carry the story: the **high-pass σ** (std of grey − Gaussian blur σ 3 — "how much fine detail and noise is in there") and its ratio to the clean patch, whose high-pass σ is **2.59**. That ratio is 1.0 for the clean patch. A ratio above 1.0 means noise still outweighs texture; below 1.0 means the filter is removing texture as well.

Short version:

- **No noise, clean texture: high-pass σ 2.59.** At 100 photons the noisy patch is **8.57 (3.3× clean)** — mostly noise. At 40: **13.32 (5.1×)**; at 20: **19.28 (7.4×)**; at 10: **30.55 (11.8×)**.
- **A mild bilateral does almost nothing.** sigmaColor 10: 7.77 / 13.06 / 19.17 / 30.50 → texture ratio still 3.0, 5.0, 7.4, 11.8. sigmaColor 25 is the first step that moves: **3.88 (1.50× clean) at 100, 9.40 (3.63×) at 40, 16.81 (6.49×) at 20, 29.33 (11.3×) at 10**.
- **The level that actually cleans the patch also erases texture.**
  - 100 photons: sigmaColor **50** → high-pass σ **1.71 (0.66× clean)** — noise gone, ~a third of the texture gone with it; sigmaColor 100 → **1.18 (0.45×)**.
  - 40 photons: sigmaColor **100** → **1.92 (0.74×)**; sigmaColor 50 → 4.30 (1.66×, still noisy).
  - 20 photons: sigmaColor **200** → **2.16 (0.83×)**; sigmaColor 100 → 4.01 (1.55×).
  - 10 photons: even sigmaColor **200** only reaches **4.59 (1.77×)** — the filter can't get the patch back to its clean texture level.
- **Mean colour shifts little until it gets very dark.** ΔE76 of the patch mean: 0.0 at 100 photons, 1.07 at 40, 1.84 at 20, 5.18 at 10 (before filtering). The bilateral changes the mean by at most ~0.3 ΔE at 100–40 and ~0.0–0.2 elsewhere. Denoising at night is a texture problem, not a white-balance problem.
- **Practical read:** at 32 px-class detail on a face, a bilateral that pulls noise down to the clean texture level costs 17–34 % of the high-pass energy at 100–20 photons, and there is no setting in this sweep that recovers texture at 10 photons. In the dark, the fix that keeps texture is more light (or a longer hand-held stack), not a stronger filter.

## The table (high-pass σ, clean = 2.59)

| Photons | none | sC 10 | sC 25 | sC 50 | sC 100 | sC 200 |
|---:|---:|---:|---:|---:|---:|---:|
| 100 | 8.57 | 7.77 | 3.88 | **1.71** | 1.18 | 1.12 |
| 40 | 13.32 | 13.06 | 9.40 | 4.30 | **1.92** | 1.50 |
| 20 | 19.28 | 19.17 | 16.81 | 10.31 | 4.01 | **2.16** |
| 10 | 30.55 | 30.50 | 29.33 | 24.22 | 12.11 | 4.59 |

Numbers in bold are the first setting at that light level that brings the high-pass σ down to the clean texture level (≤ 2.59). Full rows, including texture ratio and ΔE, are in `dev2_denoise_skin_result.json`.

## What the measurement actually did

1. Build the clean patch: base colour × (shading + correlated texture + pores), clipped to 0–255.
2. Add noise: linearise with γ 2.2, sample Poisson(linear × photons) per channel, de-linearise, add N(0, 1.5 LSB) read noise, clip.
3. Measure `highpass_std`: convert to 8-bit grey, subtract `GaussianBlur(σ 3)`, take the standard deviation over the patch.
4. Sweep bilateral: `d = 9`, `sigmaColor ∈ {10, 25, 50, 100, 200}`, `sigmaSpace = 9`; recompute the high-pass σ and the mean-colour ΔE76 for each.
5. Report ratio = high-pass σ / clean high-pass σ. One noise realisation per level (fixed seed 7), one patch.

## Limits

This is a generic illustration of what any edge-preserving denoiser does at low photon counts — not a reverse-engineering of the app's image pipeline, and not a test of any particular phone. One 256×256 patch, one skin tone, one texture amplitude, one filter family (bilateral), one noise seed, no chroma noise model, no multi-frame stacking (real night modes average several frames, which is how they keep texture better than a single-frame bilateral can). The absolute numbers depend on the texture amplitude chosen (5 levels); the trade-off — noise below the texture level always costs texture in roughly the same proportion — does not.

If you take selfies in low light and want a camera that adjusts brightness, colour, skin tone and sharpness on the same screen, I maintain **BboshaCam**, a free Android camera app (four modes: portrait, photo, landscape, night; light and skin-tone filters; dog/cat filters).

- Google Play: https://play.google.com/store/apps/details?id=io.cho.bbocam
- AppRater: https://apprater.net/a/bboshacam
