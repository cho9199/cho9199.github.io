# A backlit face needs an 8.3× lift to match open light — and the window clips 100%: four tone fixes compared (simulated)

Stand with a bright window behind you and the camera's average meter does what it is told: it exposes the whole frame, window and all. The window lands in the midtones and the face, two stops down, lands dark. A camera app then has a few choices — expose up (one gain for everything), roll the highlights off (a curve), lift the gamma, or lift only the shadows (a local gain map). Each gives the face back its lightness, and each pays for it somewhere.

So I modelled the scene in linear light and compared the four fixes in CIELAB. Synthetic, not a camera: the numbers show what each choice costs, not what any particular phone does.

Setup in one line: 480 × 320 px linear-sRGB scene — a window band across the top (luminance 1.0 → 0.75 gradient, 25% of pixels), a flat face patch (skin albedo 0.76 / 0.57 / 0.45 linear × 0.25 ambient, 15%), a room wall at 0.22 (60%). Average metering scales the frame so the mean maps to 0.18 (base gain 0.4822). Reference = the same skin with no backlight (CIELAB L* 81.9). Sensor noise σ = 0.004 linear. Metrics: face L*, face ΔE76 against the reference, window clipped share (display value ≥ 254.5/255), window gradient retention (display-space std of the window's top-to-bottom gradient after ÷ before), noise in L* on the face, and the halo (wall row 0–8 px below the window minus the wall interior, in L*).

Short version:

- **With no correction the face sits at L* 32.4 against a well-lit 81.9 — ΔE76 50.1.** The window is fine (0% clipped) and the face is simply dark. Base noise on the face is ΔL* 0.32.
- **Exposure lift gets the colour exactly right and clips the whole window.** Bringing the face to L* 81.9 takes **8.3× (+3.1 EV)**; every window pixel goes to 255 (**100% clipped**, gradient retention 0.00) and the face noise doubles to ΔL* 0.65. ΔE drops to 0.0 because a uniform gain in linear light is exactly the missing light.
- **Reinhard highlight roll-off keeps every window pixel, but needs 20.4× and flattens the window.** Face L* 81.9, **0% clipped**, window gradient retention **0.188** (vs 0.738 uncorrected), noise ΔL* 0.28, and the face shifts **ΔE76 8.7** because the shoulder is applied per channel.
- **Display-gamma lift (p = 0.185) is the cleanest for noise and the worst for colour.** Face L* 81.9, 0% clipped, retention 0.187, **noise ΔL* 0.14** (less than no correction, because the gamma slope is small at the bright end), but **ΔE76 11.9** — the face's saturation and hue move.
- **Local shadow lift keeps the face colour and the window — and leaves a halo.** A 25 px blurred-luma gain (14.0× where the scene is below 0.30) brings the face to L* 81.9 with **ΔE76 1.0**, 0% clipped and window retention **0.723**. But the wall ring just below the window is lifted less than the wall further away: **L* 59.6 vs 86.1, a −26.5 band** (the uncorrected difference was 0.0). Face noise is ΔL* 0.65.
- **So the order is: get the light right before you tone-map.** Tapping the face to meter (or a face-weighted exposure) avoids the 8.3× lift altogether. If you only get to tone-map afterwards, a local lift protects colour and the window at the cost of a halo; a global roll-off protects the window but needs 20× and shifts colour; a gamma lift is quiet for noise but shifts colour the most.

## The five results

Gain is the multiplier on the metered linear frame; L* and ΔE76 are on the face patch; retention is the window's display-space gradient std after ÷ before (uncorrected = 0.738); noise is the std of L* on the face with σ = 0.004 sensor noise; halo is wall L* (row 0–8 px under the window) minus wall interior L* (uncorrected 0.0).

| Fix | Gain / parameter | Face L* | Face ΔE76 | Window clipped | Window gradient retention | Face noise (ΔL* std) | Halo (L*) |
|---|---:|---:|---:|---:|---:|---:|---:|
| No correction | 1.0× | 32.4 | 50.1 | 0.0% | 0.738 | 0.32 | 0.0 |
| Exposure lift | 8.3× (+3.1 EV) | 81.9 | 0.0 | **100.0%** | 0.000 | 0.65 | — |
| Reinhard roll-off | 20.4× (W = 1.05 × window) | 81.9 | 8.7 | 0.0% | 0.188 | 0.28 | — |
| Display gamma lift | p = 0.185 | 81.9 | 11.9 | 0.0% | 0.187 | **0.14** | — |
| Local shadow lift | 14.0× (25 px blur, T = 0.30) | 81.9 | **1.0** | 0.0% | 0.723 | 0.65 | **−26.5** (ring 59.6 / wall 86.1) |

## What the measurement actually did

1. Linear-sRGB scene (480 × 320): window band rows 0–79 with a vertical luminance gradient 1.0 → 0.75; face patch rows 120–279, cols 168–311 at skin albedo (0.76, 0.57, 0.45) × ambient 0.25; wall at (0.22, 0.22, 0.22).
2. Average metering: mean linear luminance of the frame → 0.18 (gain 0.4822). All five methods start from that metered frame.
3. Exposure lift: multiply by k until the face L* equals the reference (8.296).
4. Extended Reinhard: y = x(1 + x/W²) / (1 + x), x = frame × BASE × k, W = 1.05 × the brightest window pixel; k bisected until the face L* hits the reference (20.366).
5. Display gamma: raise the 8-bit sRGB values to p (bisected: 0.185), decode back to linear.
6. Local lift: gain g = 1 + (k − 1)·(1 − L_blur / 0.30)² with L_blur = 25 px box mean of linear luminance; k bisected until the face matches (13.992).
7. CIELAB from linear sRGB with the D65 white; ΔE76 = Euclidean distance in (L*, a*, b*) to the well-lit skin reference (L* 81.9). Window clipped = display RGB min channel ≥ 254.5. Noise = std of L* inside the face with fresh N(0, 0.004) noise added to the scene before the method.

## Limits

Flat colour patches with no skin texture, no specular highlight and no real lens point-spread function; one rectangular window with a linear gradient instead of a real window or sky; average metering only (a face-tap or spot meter would already expose the face correctly and remove the need for any of this); no camera tone profile, sharpening, denoiser or JPEG. The blur box for the local gain is a single 25 px average, not a guided filter, and the halo is measured on a single row band. Numbers here describe the direction and size of each trade-off, not any particular phone.

For a backlit selfie — a café window, a bright storefront, a night street sign — **BboshaCam (뽀샤캠)** is a free Android camera with 4 modes (portrait, photo, landscape, night), light and skin-tone filters, and brightness / colour / skin-tone / sharpness sliders on one screen; tap the face on the screen to meter it, and keep filters to one at the end. No account, no subscription.

- Google Play: https://play.google.com/store/apps/details?id=io.cho.bbocam
- AppRater: https://apprater.net/a/bboshacam
