# A two-person selfie under one ceiling lamp: the friend 30 cm behind gets 0.5–0.8 stops less — inverse-square, simulated

A group selfie is usually two faces at different distances from the same lamp: the person holding the phone is at arm's length, and a friend leans in 30–50 cm behind. Both faces are lit by the same ceiling lamp, but the friend is further from it. How much darker is the friend, and does tapping the face on the screen help?

I modelled the geometry instead of photographing a room. Lamp 2.4 m above the floor, faces at 1.55 m (vertical drop h = 0.85 m). Front face at horizontal offset x₁ from the lamp axis, back face at x₂ = x₁ + gap. Illuminance from a point source scales as 1 ÷ (x² + h²). Camera side: the phone is 0.45 m from the front face (arm's length) and the back face is 0.30 m or 0.50 m further (0.75–0.95 m from the lens), so the front face covers (0.75/0.45)² = 2.78× the pixel area — 73.5% and 26.5% of the two faces (81.7% / 18.3% for a 0.50 m gap). Average metering scales the scene so the pixel-area-weighted mean of the two faces sits at 0.18 linear. Skin albedo linear sRGB (0.76, 0.57, 0.45), D65, CIELAB (ΔE76).

Short version:

- **The friend behind loses 0.41–0.84 stops, depending on where the lamp is.** Lamp 0.60 m in front of the front face (behind the camera), gap 0.30 m: back ÷ front illuminance **0.706** (**−0.50 EV**). Same lamp, gap 0.50 m: **0.560 (−0.84 EV)**. Lamp almost overhead (0.30 m offset), gap 0.30 m: **0.751 (−0.41 EV)**.
- **In CIELAB the gap is 6–12 L\*.** Average metering with the lamp behind the camera: front face **L\* 51.3**, friend **L\* 43.9** — a **7.4 L\* gap**, ΔE76 **7.4** between the two faces. With a 0.50 m gap: **51.4 vs 39.5 (11.8 L\*, ΔE 12.0)**.
- **Tapping the face only shifts the whole exposure, it does not equalise the two faces.** Metering on the back face raises both (front 51.3 → 57.5, back 43.9 → 49.5) and leaves an **8.0 L\* gap**; metering on the front face leaves 7.2 L\*. The friend stays behind in every metering mode.
- **Getting the friend to the same offset (both at 0.60 m) removes it completely:** 49.5 vs 49.5, gap **0.0**. That is the only change that removes the falloff — position, not a tap.
- **Practical rule:** in a group selfie under one lamp, have the second person lean their head to the same distance from the lamp as yours (stand side by side, not one behind the other), or turn so the lamp is roughly above/between the faces rather than far behind the camera. If they must stay behind, adding brightness afterwards is treating the symptom; the light really is 30–44% lower on their face.

## Measured cases

Average metering = pixel-area-weighted mean of the two faces at 0.18 linear. "Tap" rows meter on one face only. Reference single face at 0.60 m from the lamp axis: L\* 79.4 (unattenuated, for scale).

| Scene (h = 0.85 m, arm's length 0.45 m) | E(back)/E(front) | Stops on friend | Front L\* | Back L\* | L\* gap | ΔE76 between faces |
|---|---:|---:|---:|---:|---:|---:|
| A. Lamp behind camera 0.60 m, gap 0.30 m, average metering | 0.706 | −0.50 | 51.3 | 43.9 | 7.4 | 7.4 |
| B. Lamp behind camera 0.60 m, gap 0.50 m, average metering | 0.560 | −0.84 | 51.4 | 39.5 | 11.8 | 12.0 |
| C. Lamp 0.30 m in front (almost overhead), gap 0.30 m, average | 0.751 | −0.41 | 51.0 | 44.9 | 6.1 | 6.2 |
| D. Tap the friend's face (meter on back), gap 0.30 m | 0.706 | −0.50 | 57.5 | 49.5 | 8.0 | 8.1 |
| E. Friend steps to the same offset (both at 0.60 m) | 1.000 | 0.00 | 49.5 | 49.5 | 0.0 | 0.0 |
| F. Tap the front face (meter on front), gap 0.30 m | 0.706 | −0.50 | 49.5 | 42.3 | 7.2 | 7.2 |

## What the model did

1. Illuminance E(x) = 1 ÷ (x² + 0.85²); the horizontal-plane proxy ignores the cosine of incidence on a vertical face.
2. Scene linear RGB = skin albedo × E. Metering: average = 0.735·luma(front) + 0.265·luma(back) for a 0.30 m gap (0.817/0.183 for 0.50 m), pixel areas from 1 ÷ distance² at 0.45 m and 0.45 + gap m. Gain = 0.18 ÷ metered luma.
3. Linear RGB → XYZ (sRGB D65 matrix) → CIELAB; L\* and ΔE76 are computed for each face and between the two faces.
4. Stops = log₂(E_back ÷ E_front).

## Limits

A point-source lamp on a flat plane is an approximation: real ceiling lamps are panels, there is bounce light from walls and from the phone screen, and a vertical face has a cosine factor that can differ between the two people. Skin is one constant albedo, with no specular highlight, no sensor noise and no phone HDR or face-brightness adjustment — recent phones often lift a detected second face, which would reduce the gap the model shows. The arm's length and gap are nominal. The numbers describe the direction and the size of the falloff, not any particular phone or room.

For group selfies indoors, **BboshaCam (뽀샤캠)** is a free Android camera with 4 modes (portrait, photo, landscape, night), light and skin-tone filters, brightness / colour / skin-tone / sharpness sliders and dog & cat filters — no account, no manual ISO, exposure or shutter. The order it is built around: position against the light first, sliders next, one light filter last.

- Google Play: https://play.google.com/store/apps/details?id=io.cho.bbocam
- AppRater: https://apprater.net/a/bboshacam
