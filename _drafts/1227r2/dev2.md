# At arm's length your nose looks 11 percent wider at 25 cm than at 1 m: front-camera perspective at 25-100 cm (simulated)

The biggest change a selfie makes to a face is not a filter — it is the distance. A front camera is a wide lens (24–28 mm equivalent) held 25–50 cm from the nose, and anything closer to the lens grows faster than what is behind it. The nose tip sits about 2.5 cm in front of the cheek plane, so relative to the cheeks the nose is magnified by (d + 2.5) / d — 10 % at 25 cm, 5 % at 50 cm, 2.5 % at 1 m. I calculated the pinhole projection for a 24 mm-equivalent front camera on a 1080-px-wide frame: cheek width 140 mm, nose width 35 mm, nose tip 25 mm in front of the cheek plane, ears 150 mm wide 100 mm behind the nose tip.

Setup in one line: pinhole model; frame 1080 px wide; 24 mm-equivalent mapped to the 36 mm short side gives a 73.74° horizontal field of view and f = 720 px; distance d measured from the lens to the nose tip (25–150 cm); apparent width = f × real width / distance; nose at d, cheeks at d + 2.5 cm, ears at d + 10 cm; geometry only, no lens distortion, no photo.

Short version:

- **The true nose share of face width is 25 % (35 mm / 140 mm). At 25 cm it projects to 27.5 % — 10 % wider than life.** At 30 cm it is 27.08 % (+8.3 %), at 35 cm 26.79 % (+7.1 %), at 40 cm 26.56 % (+6.2 %), at 50 cm 26.25 % (+5.0 %), at 70 cm 25.89 % (+3.6 %), at 1 m 25.62 % (+2.5 %) and at 1.5 m 25.42 % (+1.7 %).
- **Measured against the ears the effect is larger.** With the ears 10 cm behind the nose tip, the nose-to-ear ratio is **1.40× life at 25 cm, 1.33× at 30 cm, 1.25× at 40 cm, 1.22× at 45 cm, 1.20× at 50 cm and 1.10× at 1 m**. The face reads as narrower and the nose as more prominent because the ears are farther from the lens than the nose.
- **The focal length does not change the ratio, only the crop.** A 28 mm-equivalent front camera (65.5° field, f = 840 px) puts a 32.1 cm-wide frame at 25 cm where the 24 mm puts 37.5 cm, but the nose share at the same distance is the same 27.5 %. The proportion depends on distance and geometry only.
- **How much fits in frame:** the frame width at the nose plane is 38 cm at 25 cm, 45 cm at 30 cm, 52 cm at 35 cm, 60 cm at 40 cm, 75 cm at 50 cm, 90 cm at 60 cm, 150 cm at 1 m. At 25–40 cm the face fills the shorter side, which is why people end up holding the phone that close.
- **In pixels (1080 px frame, f = 720 px):** at 25 cm the nose is 100.8 px and the face 366.5 px wide; at 40 cm 63.0 and 237.2 px; at 50 cm 50.4 and 192.0 px; at 1 m 25.2 and 98.3 px.
- **A mirror selfie at 50 cm is a 1 m distance** (the image is 100 cm away): nose share 25.62 %, +2.5 % — the same as a photo taken from 1 m.
- **Practical rule:** the proportion is set by the distance, not by the lens or a slider. Step the phone back to 50–60 cm (or hold it at 40 cm and accept +6 %) and the nose sits within 4–5 % of its life-size share; at 25–30 cm it is 8–10 % wider than life.

## Distance and apparent proportions (24 mm-equivalent, 1080 px frame, f = 720 px)

| Distance (lens to nose tip) | Frame width at nose | Nose (px) | Face (px) | Nose share of face | vs life size | Nose vs ears (x life) |
|---:|---:|---:|---:|---:|---:|---:|
| 25 cm | 38 cm | 100.8 | 366.5 | 27.50 % | +10.0 % | 1.40 |
| 30 cm | 45 cm | 84.0 | 310.2 | 27.08 % | +8.3 % | 1.33 |
| 35 cm | 52 cm | 72.0 | 268.8 | 26.79 % | +7.1 % | 1.29 |
| 40 cm | 60 cm | 63.0 | 237.2 | 26.56 % | +6.2 % | 1.25 |
| 45 cm | 68 cm | 56.0 | 212.2 | 26.39 % | +5.6 % | 1.22 |
| 50 cm | 75 cm | 50.4 | 192.0 | 26.25 % | +5.0 % | 1.20 |
| 60 cm | 90 cm | 42.0 | 161.3 | 26.04 % | +4.2 % | 1.17 |
| 70 cm | 105 cm | 36.0 | 139.0 | 25.89 % | +3.6 % | 1.14 |
| 100 cm | 150 cm | 25.2 | 98.3 | 25.62 % | +2.5 % | 1.10 |
| 150 cm | 225 cm | 16.8 | 66.1 | 25.42 % | +1.7 % | 1.07 |

"vs life size" is the projected nose share divided by the true 25 % share. "Nose vs ears" is the projected nose-to-ear ratio (nose 35 mm at d, ear width 150 mm at d + 10 cm) divided by the true 35 / 150 = 0.233 ratio. The frame width is the horizontal field at the nose plane: 2 d tan(36.87°).

## Why the ears move more than the nose

Every part of the head is magnified by f / distance. The nose tip is the closest point (d), the cheek plane is 2.5 cm farther (d + 2.5 cm), the ear plane about 10 cm farther (d + 10 cm). At 25 cm the magnification ratio nose : cheek : ear is 1 : 0.909 : 0.714; at 1 m it is 1 : 0.976 : 0.952. That is the whole mechanism: at arm's length the face is a stack of planes at noticeably different distances, and the wide lens turns the depth difference into a width difference.

## 28 mm-equivalent front camera: same share, tighter crop

| Distance | Frame width, 24 mm (f = 720 px) | Frame width, 28 mm (f = 840 px) | Nose (px), 28 mm | Face (px), 28 mm | Nose share |
|---:|---:|---:|---:|---:|---:|
| 25 cm | 38 cm | 32.1 cm | 117.6 | 427.6 | 27.50 % |
| 40 cm | 60 cm | 51.4 cm | 73.5 | 276.7 | 26.56 % |
| 50 cm | 75 cm | 64.3 cm | 58.8 | 224.0 | 26.25 % |
| 100 cm | 150 cm | 128.6 cm | 29.4 | 114.7 | 25.62 % |

The focal length changes the pixel count and how much of the shoulders and background is in frame; the proportion at a given distance does not change, because the (d + 2.5) / d term has no f in it.

## How the numbers were made

1. Chose a 1080 px frame and mapped a 24 mm full-frame equivalent to the 36 mm short side: half field atan(18 / 24) = 36.87°, horizontal field 73.74°, focal length f = (1080 / 2) / tan(36.87°) = 720 px.
2. For each distance d (25–150 cm, lens to nose tip): apparent width = f × real width / distance, with the nose at d, the cheek plane at d + 2.5 cm and the ear plane at d + 10 cm.
3. Nose share = nose px / face px; "vs life size" = share / 0.25; nose vs ears = (nose px / ear px) / (35 / 150).
4. Repeated the geometry for a 28 mm-equivalent lens (half field atan(18 / 28) = 32.74°, f = 840 px) and for a mirror at 50 cm, where the image is 100 cm from the face.

## Limits

Pinhole geometry only: no lens distortion (wide phone lenses add some barrel distortion at the edges), no roll or yaw of the head, no face asymmetry, no cropping or zoom, no image processing. The measurements (140 mm cheek width, 35 mm nose width, 25 mm protrusion, 150 mm ear width, ears 10 cm behind the nose tip) are typical adult values used as a model — they differ from person to person. The distances are lens to nose tip; a phone case or a grip changes it by a centimetre. This is a geometry model and not a measurement of any particular phone's camera or of any app's pipeline.

**BboshaCam (뽀샤캠)** is a free Android camera with 4 modes (portrait, photo, landscape, night), light and skin-tone filters, dog & cat filters, and brightness, colour, skin-tone and sharpness sliders on the same screen — no manual ISO, exposure or shutter; free with ads, no account, and Google Play «Data safety» says no data is collected or shared. The app leaves the proportions of the face as the lens and the distance draw them.

- Google Play: https://play.google.com/store/apps/details?id=io.cho.bbocam
- AppRater: https://apprater.net/a/bboshacam

This is a pinhole geometry model and not a measurement of any app's camera pipeline.
