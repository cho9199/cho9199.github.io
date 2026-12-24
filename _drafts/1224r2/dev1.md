# A linear polariser in front of a glossy Korean menu: Fresnel s/p reflectance and veiling glare, simulated

A laminated menu or a phone screen in a restaurant window throws a reflection on top of the text. The question I wanted a number for: **if you hold a linear polariser in front of the phone camera, how much of that reflection is left, and how much contrast does it buy back for Korean fine print?**

Short version: for a glossy dielectric surface (n = 1.50) at **60° incidence**, the s-polarised reflectance is **0.1766** and the p-polarised one **0.0018**. A polariser aligned to block s passes only **1.01 %** of the unpolarised glare — but it also halves the diffuse scene (one stop). On a synthetic 32 px Hangul render, when glare adds as much light as the paper itself (veil = 1.0), the WCAG-style contrast ratio falls **9.65 → 1.81** without a polariser but stays at **8.24** with one; at veil 4.0 it is **1.22 vs 5.86**. A global Otsu threshold on the clean synthetic text, on the other hand, barely noticed — F1 stayed above 0.95 up to veil 16.6 — which is itself a warning about judging glare by a binarisation score alone.

## Setup

- Surface: single air → dielectric interface, refractive index **n = 1.50** (glass cover / glossy laminate), unpolarised incident light.
- Fresnel reflectance per polarisation: `Rs = ((n1·cosθi − n2·cosθt)/(n1·cosθi + n2·cosθt))²` and `Rp = ((n2·cosθi − n1·cosθt)/(n2·cosθi + n1·cosθt))²`, with `sinθt = (n1/n2)·sinθi`.
- Polariser: a linear polariser in front of the lens passes one polarisation and blocks the other. Aligned to pass **p** (transmission axis in the plane of incidence) it blocks s, the dominant reflected component. The diffuse light from the paper is unpolarised, so it is **halved**.
- Scene: Noto Sans CJK KR at 32 px, four Korean lines on a white ground, rendered as an alpha mask. Ink diffuse reflectance 0.05, paper 0.85 (ratio 0.0588), composited in **linear** light, then encoded to sRGB 8-bit.
- Veil `g`: glare luminance divided by the paper luminance a camera without a polariser would see. Exposure is normalised per frame so the paper sits at 1.0 (the camera exposes the paper just below clipping).
- Metrics: Weber contrast `(Lp − Li)/Lp`, Michelson `(Lp − Li)/(Lp + Li)`, contrast ratio `(Lp + 0.05)/(Li + 0.05)`, the 8-bit gap between paper and ink, and Otsu F1 against the alpha > 0.5 glyph mask.

## Fresnel: where a polariser actually helps

| Angle θi | Rs (s) | Rp (p) | R avg (no polariser) | glare left with polariser, Rp/(Rs+Rp) |
|---:|---:|---:|---:|---:|
| 0° | 0.0400 | 0.0400 | 0.0400 | 50.0 % |
| 15° | 0.0438 | 0.0363 | 0.0401 | 45.3 % |
| 30° | 0.0578 | 0.0252 | 0.0415 | 30.4 % |
| 45° | 0.0920 | 0.0085 | 0.0502 | 8.4 % |
| 50° | 0.1120 | 0.0033 | 0.0577 | 2.8 % |
| 55° | 0.1393 | 0.0002 | 0.0697 | 0.13 % |
| 60° | 0.1766 | 0.0018 | 0.0892 | **1.01 %** |
| 65° | 0.2281 | 0.0130 | 0.1205 | 5.4 % |
| 70° | 0.2996 | 0.0425 | 0.1710 | 12.4 % |
| 75° | 0.3994 | 0.1068 | 0.2531 | 21.1 % |

At normal incidence the polariser does nothing special: the reflection is unpolarised, so it only halves it — the same factor as the scene, i.e. **zero contrast gain**. The p component nearly vanishes near Brewster's angle, `atan(1.50) = 56.3°`, which is why the curve bottoms out around 55° and not at 90°. Past 65° the s reflectance climbs fast (39.9 % at 75°) and the polariser becomes a 5–21 % help again, not a 1 % one.

## Veiling glare vs contrast (no polariser)

| Veil g | Weber | Michelson | Contrast ratio | 8-bit paper − ink | Otsu F1 |
|---:|---:|---:|---:|---:|---:|
| 0 | 0.941 | 0.889 | 9.65 | 186.4 | 0.963 |
| 0.25 | 0.753 | 0.604 | 3.53 | 118.8 | 0.986 |
| 0.50 | 0.627 | 0.457 | 2.48 | 90.7 | 0.989 |
| 1.00 | 0.471 | 0.308 | 1.81 | 62.6 | 0.991 |
| 2.00 | 0.314 | 0.186 | 1.43 | 39.1 | 0.995 |
| 3.00 | 0.235 | 0.133 | 1.29 | 28.5 | 0.996 |
| 4.00 | 0.188 | 0.104 | 1.22 | 22.4 | 0.987 |

Glare adds the same luminance to ink and paper, so linear contrast falls as `0.941 / (1 + g)`. At a veil equal to the paper luminance the 8-bit gap between paper and ink is already **63 levels** (68.6 → 192.4 on the ink side); at veil 4.0 it is **22 levels**, a ratio of 1.22.

## With the polariser at 60°: the same glare, one stop darker

| Veil g (no polariser) | Weber, polariser | Michelson, polariser | Contrast ratio | 8-bit paper − ink | ink (8-bit) |
|---:|---:|---:|---:|---:|---:|
| 0 | 0.941 | 0.889 | 9.65 | 186.4 | 68.6 |
| 0.25 | 0.936 | 0.880 | 9.25 | 183.7 | 71.3 |
| 0.50 | 0.932 | 0.872 | 8.88 | 181.1 | 73.9 |
| 1.00 | 0.923 | 0.856 | 8.24 | 176.4 | 78.6 |
| 2.00 | 0.905 | 0.826 | 7.22 | 168.0 | 87.0 |
| 3.00 | 0.887 | 0.798 | 6.46 | 160.7 | 94.3 |
| 4.00 | 0.871 | 0.771 | 5.86 | 154.3 | 100.7 |
| 6.00 | 0.839 | 0.723 | 4.99 | 143.5 | 111.5 |
| 8.00 | 0.810 | 0.681 | 4.38 | 134.4 | 120.6 |

The paper and the ink are both halved, so the loss of one stop does not change contrast by itself; what changes is the glare term, multiplied by 0.0101. At veil 4.0 the polariser keeps Weber at **0.871** against **0.188** without it (×4.6), and the 8-bit stroke gap at **154 levels** against 22.

## What a global threshold saw — and didn't

The Otsu F1 column above is the surprising part: on clean synthetic text it **rose** slightly with glare (0.963 → 0.996), and without a polariser it only fell below 0.95 at a veil of **16.6**. With the polariser it never fell below 0.95 within the search bound (up to 400). The reason is that per-frame exposure renormalises the paper to 255, the histogram stays two-peaked, and Otsu simply slides the threshold. A binarisation F1 on clean renders is not a glare metric. What actually moves — linearly, and at the very first percent of glare — is the **contrast** columns.

## What I take from this for Photo Read

These numbers come from the preprocessing side of **Photo Read** (포토리드), a free Android app that reads Korean, English, Chinese and Japanese text from a photo on the device and can speak it aloud.

1. **Angle matters more than the filter.** A polariser at 15–30° is an expensive piece of glass that does nothing. It earns its place only past roughly 45°, and the sweet spot in this model is 55–60°.
2. **Expect one stop of loss.** Halving the diffuse scene is fine in daylight and bad in a dim restaurant; the polariser trades light for contrast, and the trade is worth it only when the glare is strong.
3. **Take the picture from an angle instead of fighting the reflection.** Stepping 20–30° sideways moves you toward the Brewster region and moves the reflected lamp out of the frame at the same time.
4. **Do not trust a threshold score to tell you a photo is readable.** At veil 1.0 contrast is a third of clean and the 8-bit gap is 63 levels, while F1 is still 0.99. Judge contrast, not a segmentation score.

## Limits

- One interface, one index (n = 1.50), unpolarised source. A phone screen is a layered stack with a cover glass and a polariser of its own; a laminated menu is a film over paper.
- No surface roughness (diffuse reflection is assumed unpolarised), no multiple reflections, no dust or fingerprints, which depolarise.
- No camera noise, tone curve or local contrast enhancement; exposure is a single per-frame scale. Real cameras also clip and sharpen.
- Otsu is one simple baseline on a synthetic render at 32 px; a production model may use local thresholds or colour and behave differently.
- One font, one colour (black on white), four lines. The script prints every number in the tables.

The script is plain Python (Pillow + NumPy) and runs in a couple of seconds. If you want to try the app this preprocessing belongs to, it is [Photo Read on Google Play](https://play.google.com/store/apps/details?id=io.cho.photo_read) — free, on-device, four languages, no account — and it is on [TinyLaunch](https://www.tinylaunch.com/launch/33726-photo-read) until the launch ends.
