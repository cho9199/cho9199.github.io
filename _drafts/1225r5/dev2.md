# Why indoor LED lights band your selfie: a rolling-shutter PWM model and the "f ≥ 1/T" rule

Take a selfie under an LED panel in a café, a subway car, or a shop changing room and you may find horizontal stripes across your face and the wall — alternating bright and dark bands that drift when you move the phone. The lights are not flickering to your eye: they are **PWM-dimmed LEDs**, switched on and off many times a second with a fixed duty cycle, and the phone's sensor does not expose the whole frame at one instant. This post models that interaction and measures when the bands appear, because a camera app that has no manual shutter (mine, **BboshaCam**, deliberately has none) still inherits whatever the automatic exposure picks.

Short version, rolling-shutter model with 1080 rows read out over 1/30 s (row time 30.9 µs), square-wave PWM at duty 0.5 unless stated, brightness of each row = mean of the PWM signal over that row's exposure window:

- **The rule is exposure time against PWM period.** Banding is negligible (≤ 1 %) when the exposure spans at least one full PWM period, **T ≥ 1/f**, and jumps to ~100 % contrast when T is well under it. With duty 0.5, the first frequency that drops banding under 5 % is **60 Hz at T = 1/30 s, 120 Hz at 1/120 s, 240 Hz at 1/250 s, 480 Hz at 1/500 s and 960 Hz at 1/1000 s** — i.e. f ≈ 1/T.
- **Auto exposure hides it in dim rooms and causes it in bright ones.** At 1/30 s (dim room) banding is **0.0–0.8 %** from 60 Hz to 3840 Hz. At 1/1000 s (bright room, LED panel at full brightness) it is **100 % at 60, 120, 240 and 480 Hz**, and only falls to 4.2 % at 960 Hz. So the same lamp looks fine in the evening and stripes in daylight.
- **Dimmed lamps are worse than bright ones.** At duty 0.25 the 1/250 s exposure needs **3840 Hz** to get under 5 % (240 Hz gives 100 %), whereas at duty 0.5 the same exposure is already at 4.2 % with 240 Hz. A lamp at 20–30 % dimming has a short "on" pulse that the exposure window can miss entirely.
- **Band spacing is the row time against the period.** Phase advance per row is (T_read / H) / P: at 240 Hz one full band every **135 rows** → about **8 bands** across a 1080-row frame; 480 Hz: 68 rows, 16 bands; 960 Hz: 34 rows, 32 bands; 3840 Hz: 8 rows, 135 bands (fine stripes that read as texture).
- **Near the threshold the contrast is small but not zero.** When T is just short of P (e.g. T = 4 ms at 240 Hz, P = 4.17 ms) the worst row sees about 96 % of the average brightness and the best 100 % → **4.2 % contrast** — visible on a flat wall, easy to miss on a selfie.

## The numbers

Banding depth = (max row brightness − min row brightness) / (max + min), in percent, across 1080 rows. Duty 50 %:

| Exposure | 60 Hz | 120 Hz | 240 Hz | 480 Hz | 960 Hz | 1920 Hz | 3840 Hz |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1/30 s (auto, dim room) | 0.0 | 0.0 | 0.1 | 0.2 | 0.8 | 0.8 | 0.8 |
| 1/60 s | 0.0 | 0.0 | 0.1 | 0.2 | 0.2 | 0.8 | 0.8 |
| 1/120 s | 100.0 | 0.1 | 0.1 | 0.1 | 0.3 | 0.2 | 0.8 |
| 1/250 s | 100.0 | 100.0 | 4.2 | 4.2 | 4.2 | 4.2 | 2.4 |
| 1/500 s | 100.0 | 100.0 | 100.0 | 4.2 | 4.2 | 4.2 | 4.2 |
| 1/1000 s (auto, bright room) | 100.0 | 100.0 | 100.0 | 100.0 | 4.2 | 4.2 | 4.2 |

Duty 25 % (a lamp at low dimming):

| Exposure | 60 Hz | 120 Hz | 240 Hz | 480 Hz | 960 Hz | 1920 Hz | 3840 Hz |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1/30 s | 0.0 | 0.0 | 0.1 | 0.2 | 0.8 | 0.8 | 0.8 |
| 1/120 s | 100.0 | 0.1 | 0.1 | 0.1 | 0.3 | 0.2 | 0.8 |
| 1/250 s | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 4.2 |
| 1/500 s | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 |
| 1/1000 s | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 |

(The 0.1–0.8 % cells are sampling residue: the row window is evaluated at 4001 points, so a window that is an exact multiple of the period still shows a fraction of a percent.)

## How the model works

- Frame: H = 1080 rows, read out in T_read = 1/30 s, so row *i* starts its exposure at t_i = i · T_read / H.
- Light: PWM with period P = 1/f and duty d: signal = 1 when ((t mod P) / P) < d, else 0.
- Row brightness: B_i = (1/T) ∫ from t_i to t_i + T of the signal dt, computed on 4001 samples.
- Banding depth = (max B − min B) / (max B + min B).

Two consequences follow directly and are worth remembering:

1. If **T ≥ P**, every row integrates at least one complete on/off cycle → B_i is the same for every row → no bands. The exposure time is the thing to control.
2. If **T < P**, the rows sample different phases: the phase advances by (T_read/H)/P cycles per row, so the bands repeat every P·H/T_read rows. Higher PWM frequency → more, finer bands; lower PWM frequency → few wide bands (at 60 Hz and 1/250 s: one band over 540 rows, a half-frame gradient).

## What a camera app with no manual shutter can do

BboshaCam (뽀샤캠, a free Android camera: 4 modes — portrait, photo, landscape, night — light and skin-tone filters, dog and cat filters, and brightness, colour, skin-tone, sharpness sliders on the same screen; no manual ISO, exposure or shutter) cannot set the shutter speed. In practice that leaves three things:

- **Use the night mode in a bright room, or dim the LED your face is lit by** — the automatic exposure lengthens T and pushes it past the PWM period. Counter-intuitive, but the fix is often "less light".
- **Keep the light uniform**: step away from a single dim panel and let two lamps or window light fill the face; banding is contrast, and a second, unmodulated source lowers it.
- **Take 2–3 frames** — slight hand movement changes the phase, and a band that landed across the eyes in one shot often lands on the cheek in the next.

## Limits

This is a simulation, not a measured sensor: square-wave PWM, a global reset within each row, constant row time, no rolling-shutter jitter, no electronic banding correction, no HDR frame stacking. Typical indoor LED panels are dimmed at 120 Hz–4 kHz; phone auto exposure in a bright room can go well below 1/1000 s (the phone's own flash and very bright daylight do). The point is the order of magnitude and the direction of the rule — T ≥ 1/f hides the banding, shortening T reveals it, and dimming the lamp makes the window shorter than it looks.

---

If you want a free Android camera with 4 modes and light/skin-tone filters rather than manual exposure controls, **BboshaCam** is on Google Play and AppRater:

- Google Play: https://play.google.com/store/apps/details?id=io.cho.bbocam
- AppRater: https://apprater.net/a/bboshacam
