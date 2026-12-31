# 434 files, 512 KB uncompressed: what res/ holds inside the 1.0.2 Photo Size Reducer APK

**Photo Size Reducer (사진 용량 줄이기)** is a free Android app that compresses a photo to a target KB or MB and, optionally, to exact pixels such as 413×531. Earlier posts here looked at its 957,968-byte JavaScript bundle, its `ImageCompressorPlugin` bytecode, its store page and the rest of the APK. One corner was left: **`res/`**, the Android resource folder.

The APK measured is `photo-size-reducer-universal-3.apk` (version 1.0.2, package `com.cho.uploadready`): 4,015,226 bytes on disk, 527 entries, **8,446,974 bytes uncompressed** across the archive.

## The size of `res/`

| Measure | Value |
|---|---:|
| Entries under `res/` | **434** |
| Uncompressed bytes | 512,127 (6.1% of the APK's uncompressed total) |
| Compressed bytes in the zip | 393,385 |
| File types | 216 `.xml`, 203 `.png`, 15 `.webp` |

So resources are the small part: the 6.36 MB `classes.dex` is twelve times larger. But with 434 entries, `res/` is the largest group of files in the archive by count.

## Where the 434 files sit

| Folder | Files | Uncompressed bytes |
|---|---:|---:|
| `drawable/` (no density) | 83 | 74,231 |
| `layout/` | 46 | 47,024 |
| `mipmap-xxxhdpi-v4/` | 3 | 49,762 |
| `drawable-xxhdpi-v4/` | 39 | 28,191 |
| `anim/` | 24 | 26,712 |
| `mipmap-xxhdpi-v4/` | 3 | 36,112 |
| `drawable-xhdpi-v4/` | 45 | 21,506 |
| `drawable-hdpi-v4/` | 46 | 18,780 |
| `mipmap-xhdpi-v4/` | 3 | 21,966 |
| `mipmap-hdpi-v4/` | 3 | 16,180 |
| `drawable-mdpi-v4/` | 44 | 13,442 |
| `mipmap-mdpi-v4/` | 3 | 9,842 |
| `color/` + `color-v23/` | 25 | 14,040 |
| `animator/` + `interpolator/` | 13 | — |
| splash PNGs (port/land × 5 densities + 1) | 11 | 84,332 |
| everything else (`xml/`, `layout-v21/`, `ldrtl`, `watch`, …) | rest | rest |

(The five `mipmap-*` rows plus the two adaptive-icon XML files add up to 134,958 bytes — about a quarter of `res/`.)

## The app's own art: 15 WebP icons and 11 splash PNGs

Photo Size Reducer ships its launcher icon as **WebP**, three files per density:

| Density | `ic_launcher.webp` | `ic_launcher_round.webp` | `ic_launcher_foreground.webp` |
|---|---:|---:|---:|
| mdpi | 48×48 · 2,660 B | 48×48 · 3,702 B | 108×108 · 3,480 B |
| hdpi | 72×72 · 4,330 B | 72×72 · 5,980 B | 162×162 · 5,870 B |
| xhdpi | 96×96 · 5,902 B | 96×96 · 8,210 B | 216×216 · 7,854 B |
| xxhdpi | 144×144 · 8,998 B | 144×144 · 13,396 B | 324×324 · 13,718 B |
| xxxhdpi | 192×192 · 12,376 B | 192×192 · 18,362 B | 432×432 · 19,024 B |

Two XML files in `mipmap-anydpi-v26/` (`ic_launcher.xml`, `ic_launcher_round.xml`) tie the foreground and background together for adaptive icons, so Android 8+ devices read no legacy PNG from `mipmap-*` at all.

The splash screen is PNG in 11 copies: a default `drawable/splash.png` (3,127 B) plus five landscape and five portrait sizes. Largest: `drawable-port-xxxhdpi-v4/splash.png`, 1280 × 1920 at 11,158 bytes; smallest named: `drawable-port-mdpi-v4/splash.png`, 320 × 480 at 3,237 bytes. On API 31+ the system splash is handled by two XML drawables (`compat_splash_screen.xml`, 1,216 B, and a no-icon-background variant) plus `layout/splash_screen_view.xml` (616 B).

## Everything else is library chrome

Names like `abc_search_view.xml` (3,472 B — the largest layout), `abc_alert_dialog_material.xml` (2,648 B), `abc_fade_in.xml`, `abc_spinner_mtrl_am_alpha.9.png` and the `layout-watch-v20/` pair come from AndroidX AppCompat / Material, pulled in by the Capacitor activity and the AdMob SDK. `res/xml/` has just four files: `config.xml`, `file_paths.xml`, `image_share_filepaths.xml` and `splits0.xml` (8,404 B).

That is the shape of a small Capacitor app's `res/`: almost all of the files, and a quarter of the bytes, are the launcher icon and splash; the rest is inherited widgets.

## What is worth copying

- **Ship adaptive icons as WebP.** 15 files total 134,958 bytes for five densities, including a 432 × 432 foreground — the PNG equivalents would be several times larger.
- **Do not hand-write splash PNGs for every density** unless you need to: 11 files cost 84,332 bytes before the API 31 XML pair.
- **Check `res/` as part of an APK audit** — it is small, but the file count tells you which libraries (AppCompat, watch layouts, RTL drawables) came along.

## Limits

This is a read of the universal APK file on disk (1.0.2), not of a Play-delivered split APK, which would carry fewer densities per device. Sizes are zip entry sizes; image dimensions were read with Pillow. The app is free, has no sign-up, processes photos on the device and is on Google Play: [Photo Size Reduction (사진 용량 줄이기)](https://play.google.com/store/apps/details?id=com.cho.uploadready).
