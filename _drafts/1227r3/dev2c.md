# A cafe candle 30 cm away gives about 3 lux at 1900 K: even a tungsten white balance leaves skin at delta E 60 (modelled)

A tea-light on a café table is the classic "warm" selfie light: it is orange, it is close, and it is dim. Two questions decide what the phone writes: how much light actually lands on the cheeks, and what colour it is after the camera's white balance. I modelled the candle as a 1 cd point source (the order of a tea-light), its flame 5 cm above the table, the face centre 40 cm above the table, and measured illuminance with the inverse-square and cosine falloff; then I ran the 1900 K blackbody through six skin albedos at five white-balance temperatures. It is a model (Planck blackbody illuminants, Wyman et al. 2013 analytic CIE 1931 colour matching functions, sRGB primaries), not a photograph and not the app's internal pipeline.

Setup in one line: candle intensity 1 cd; flame 5 cm above the table; face centre 40 cm above the table; horizontal offset d from 20 to 80 cm; cheek offset ±6 cm; illuminance E = I · cosθ / r² where θ is the angle from the flame to the face relative to the face normal (facing the camera); colour = blackbody at 1900 K, skin = six flat linear-sRGB albedos (light to deep) with the D65 reference Lab, white balance simulated as a von Kries channel gain that neutralises a blackbody at 6500 / 5000 / 4000 / 3200 / 2850 K.

Short version:

- **A candle gives single-digit lux on the face.** At 1 cd, the illuminance at the face centre peaks at about **3.05–3.06 lux** around 20–30 cm from the flame, falls to 2.66 lux at 40 cm, 2.20 at 50 cm and 1.20 at 80 cm.
- **Too close is also worse:** at 20 cm the flame is below the face line and the angle is shallow (cosθ 0.50), so the near cheek gets less than the far cheek (2.61 against 3.14 lux, ratio 0.83). From 30 cm outward the near cheek wins by 1.10–1.28× (at 50 cm, 2.48 against 1.94 lux).
- **It is not much light.** 2.7–3 lux is roughly a thirteenth to a fifteenth of what a phone screen at 30 cm puts out (about 40 lux in an earlier simulation on this blog), so the camera compensates with slow shutter and high ISO, and candle flicker averages out over a 1/15–1/8 s exposure while hand shake does not.
- **1900 K is far beyond what any white balance can neutralise.** With the white balance left at 5000 K, a white napkin renders (255, 150, 0) and skin sits at CCT 1817 K, ΔE76 77.4 from its daylight colour. Even at the warmest setting modelled (2850 K, tungsten) the skin is CCT 2398 K, ΔE76 60.3; a neutral white patch is still clipped to (255, 193, 0).
- **A tungsten lamp is a different story:** a 2700 K bulb under a 2850 K white balance gives skin CCT 4044 K and ΔE76 9.0, and a 4000 K light gives ΔE76 3.7. The candle's problem is its colour temperature, not the brightness alone.

## Illuminance on the face (1 cd candle, flame 5 cm, face 40 cm above the table)

| Horizontal offset d | Distance to face r | cosθ | Face centre E | Near cheek (±6 cm) | Far cheek | Near / far |
|---:|---:|---:|---:|---:|---:|---:|
| 20 cm | 40.3 cm | 0.496 | 3.05 lux | 2.61 lux | 3.14 lux | 0.83 |
| 30 cm | 46.1 cm | 0.651 | 3.06 lux | 3.14 lux | 2.84 lux | 1.10 |
| 40 cm | 53.2 cm | 0.753 | 2.66 lux | 2.93 lux | 2.38 lux | 1.23 |
| 50 cm | 61.0 cm | 0.819 | 2.20 lux | 2.48 lux | 1.94 lux | 1.27 |
| 60 cm | 69.5 cm | 0.864 | 1.79 lux | 2.03 lux | 1.58 lux | 1.28 |
| 80 cm | 87.3 cm | 0.916 | 1.20 lux | 1.35 lux | 1.07 lux | 1.26 |

With the candle held in the hand the same geometry gives 2.07 lux at 10 cm (cos 0.27), 2.72 lux at 15 cm (cos 0.39) and 3.05 lux at 20 cm (cos 0.50). The peak is broad and flat — between 20 and 30 cm there is almost no gain — and beyond 50 cm the inverse-square term takes over.

## Colour: skin under a 1900 K flame at five white balances

| White balance | Gain R / B | White patch (sRGB) | Skin CCT mean (range) | ΔE76 mean | ΔE76 max | Lab L mean |
|---:|---|---|---:|---:|---:|---:|
| 6500 K (daylight) | 0.94 / 0.95 | 255, 139, 0 | 1717 K (1658–1789) | 84.7 | 96.0 | 78.4 |
| 5000 K | 0.80 / 1.26 | 255, 150, 0 | 1817 K (1727–1920) | 77.4 | 88.4 | 75.2 |
| 4000 K | 0.66 / 1.74 | 255, 163, 0 | 1971 K (1846–2107) | 70.4 | 81.3 | 72.1 |
| 3200 K | 0.52 / 2.68 | 255, 181, 0 | 2220 K (2057–2391) | 63.5 | 74.3 | 68.7 |
| 2850 K (tungsten) | 0.45 / 3.60 | 255, 193, 0 | 2398 K (2215–2586) | 60.3 | 71.2 | 66.9 |

Gain is per-channel in linear sRGB with green fixed at 1. ΔE76 is the CIE 1976 colour difference between each skin albedo lit by the 1900 K flame under that balance and the same albedo under D65. The white patch is the neutral (albedo 1) clipped to the sRGB gamut after the white-balance gain and normalised so the red channel reaches 255 — the blue channel is already gone.

## For comparison: a matched white balance on a lamp

| Light | White balance used | Skin CCT (S2 albedo) | ΔE76 |
|---|---|---:|---:|
| Candle 1900 K | 2850 K | 2377 K | 59.8 |
| Tungsten bulb 2700 K | 2850 K | 4044 K | 9.0 |
| 4000 K lamp | 4000 K | 4461 K | 3.7 |
| Daylight 6500 K | 6500 K | 4461 K | 2.8 |

A phone's auto white balance can reach roughly tungsten (2850 K) at best; it does not go to 1900 K. That is why a candle-lit face is not just "warm" but red-orange on almost every phone, and why the warmest built-in preset still leaves ΔE around 60.

## How the numbers were made

1. Geometry: dz = 0.40 − 0.05 = 0.35 m; r = sqrt(d² + dz²); cosθ = d / r (face normal horizontal, toward the camera); E = 1 cd · cosθ / r². Near and far cheeks evaluated at d ± 0.06 m with their own distance and cosine.
2. Colour matching: CIE 1931 2° x̄, ȳ, z̄ from the Wyman, Sloan and Shirley (2013) analytic fit, 380–780 nm in 5 nm steps; blackbody SPD from Planck's law; XYZ = Σ SPD · CMF / Σ SPD.
3. Light in linear sRGB: M_XYZ2RGB · XYZ, normalised to Y = 1.
4. White balance: gain_c = 1 / light(T_wb)_c normalised so gain_G = 1; output linear RGB = albedo · light(1900 K) · gain.
5. Skin: six flat linear-sRGB albedos (0.58/0.37/0.27 to 0.82/0.65/0.54, plus one deep 0.45/0.27/0.19); reference Lab under D65; ΔE76 = Euclidean distance in Lab; skin CCT from the output xy via McCamy's cubic approximation.
6. The white patch uses albedo 1 and the same gains; values are sRGB-encoded after dividing by the maximum channel.

## Limits

This is a lighting and colour model, not a photograph: the candle is an ideal point source at 1 cd (a tea-light is roughly in that range, a pillar candle more), a real flame flickers and its colour varies with the wick, and the face is a flat patch with no shading falloff along its height. The 1900 K figure is a nominal candle colour temperature. Skin colours are flat albedos, not a spectral reflectance curve, so the skin CCT and ΔE show direction and size, not exact values for a person. Auto white balance in a real phone is a scene-dependent algorithm that may land anywhere between daylight and tungsten, and night mode may also lift shadows and apply denoise. The numbers say how much light a table candle leaves and how far outside a normal white balance its colour sits.

For café and night selfies, **BboshaCam (뽀샤캠)** is a free Android camera with 4 modes (portrait, photo, landscape, night), light and skin-tone filters, dog and cat filters, and brightness, colour, skin-tone and sharpness sliders on the same screen; there is no manual ISO, exposure or shutter. Free with ads, no account, and Google Play «Data safety» says the app does not collect or share data.

- Google Play: https://play.google.com/store/apps/details?id=io.cho.bbocam
- AppRater: https://apprater.net/a/bboshacam

This is a lighting and colour model and not a reverse-engineered app pipeline.
