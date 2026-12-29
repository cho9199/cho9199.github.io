# One app, 51 Play locales, two UI languages: measuring Photo Size Reducer's store page

Photo Size Reducer (사진 용량 줄이기, `com.cho.uploadready`) is a free Android app that compresses a photo to a target size in KB or MB and, optionally, to exact pixel dimensions such as 413×531. The app's own UI ships **two dictionaries** — `ko` and `en` (19 strings each) — in a 957,968-byte Capacitor JS bundle inside the 1.0.2 APK (`photo-size-reducer-universal-3.apk`, 4,015,226 bytes).

The Google Play page, however, speaks far more languages. On 29 December 2026 I fetched the listing for this one app in **51 locale pairs** (`hl` + `gl`), once each, and parsed the store title (`h1`) and the full description from each page. This is what the store page looks like from the outside.

Short version:

- **51 pages fetched, 51 answered.** Every `hl`/`gl` pair returned a full listing page.
- **19 of 51 show a localized app title; 32 still show the Korean title** `사진 용량 줄이기 - 여권·증명사진 KB 조절`. The 19 localized titles are 16 distinct strings (pt-BR and pt-PT share one; id and ms share one; tg repeats the Russian one).
- **49 of 51 have a localized description.** The two Korean ones are `ko` (expected) and `uz` (Uzbek) — the Uzbek page has a Korean title *and* a Korean description.
- **Two description templates are live at the same time.** A longer one (30 locales) lists **six presets** 100/200/300/500 KB, 1 MB, 2 MB and mentions the **413×531** pixel example; a shorter one (21 locales) lists **four presets** 100/200/500 KB, 1 MB and never mentions 413×531.
- **EXIF appears in all 51 descriptions**; a 500-size mention exists in 46 (counted across KB, Ko, КБ).
- **The description is localized while the title stays Korean in 30 locales** — nearly all of Eastern Europe, Central Asia, plus he, sw, tl, my, km, si, mn, ta, ur, fa, bn, ne, am.
- **`tg` (Tajik) is Russian**: the Tajik page returns the same 1,257-character Russian description as `ru`.

## 1. How the 51 pages break down

| Group | Locales | Count |
|---|---|---:|
| Localized title + localized description | en, ja, zh-CN, zh-TW, de, fr, es, pt-BR, pt-PT, it, ru, tr, id, th, vi, hi, ar, ms, tg | 19 |
| Korean title + localized description | nl, pl, ro, cs, hu, el, sk, bg, hr, sr, lt, lv, et, uk, fa, he, bn, sw, tl, my, km, ne, si, mn, kk, az, ky, am, ta, ur | 30 |
| Korean title + Korean description | ko, uz | 2 |
| **Total** | | **51** |

The 30 in the middle row are the interesting ones: someone wrote a local description for them, but the app name that sits in search results and the listing header is still the Korean string. For example `cs-CZ`, `hu-HU`, `ro-RO`, `pl-PL` and `nl-NL` all carry a 1,899–2,132-character local description, and all five still show `사진 용량 줄이기 - 여권·증명사진 KB 조절` as the title.

## 2. Two templates, side by side

| | Long template (30 locales) | Short template (21 locales) |
|---|---|---|
| Presets listed | 100 / 200 / 300 / 500 KB, 1 MB, 2 MB (6) | 100 / 200 / 500 KB, 1 MB (4) |
| 413×531 pixel example | yes (29 of 30; ko through ur list) | no |
| Description length | 756 – 2,262 chars | 463 – 1,803 chars |
| Locales | ko, en, ja, nl, pl, ro, cs, hu, el, sk, bg, hr, sr, lt, lv, et, uk, he, sw, tl, my, km, si, mn, uz, kk, az, ky, ta, ur | zh-CN, zh-TW, de, fr, es, pt-BR, pt-PT, it, ru, tr, id, th, vi, hi, ar, fa, bn, ms, ne, tg, am |

Notes from the rows:

- The long template's shortest entry is `ja-JP` (756 chars) and `ko-KR` itself is 975; the longest are `my-MM` 2,262 and `tl-PH` 2,260.
- The short template covers the older, big Western/Asian store languages (de, fr, es, it, pt, ru, tr, id, th, vi, hi, ar, zh-CN, zh-TW) plus ms, fa, bn, ne, tg, am.
- `uz-UZ` looks like an unfinished entry: Korean title, Korean 778-character description — the only locale where the description falls back to Korean.
- `tg-TJ` has a localized-looking Russian title `Уменьшить фото - Сжать` and the Russian 1,257-character description, identical in length to `ru-RU`.
- `am-ET` sits between the two: Amharic description of 1,271 chars that does include the 413×531 line, but only the short preset list.

## 3. Every locale, as fetched

| Locale | Store title (h1) | Title | Description | Chars | Presets | 413×531 |
|---|---|---|---|---:|---|---|
| ko-KR | 사진 용량 줄이기 - 여권·이력서·이미지 압축·KB | KO | KO | 975 | 6 | yes |
| en-US | Compress Photo - Resize to KB | localized | localized | 1,693 | 6 | yes |
| ja-JP | 写真の容量を減らす - 画像圧縮・KB指定 | localized | localized | 756 | 6 | yes |
| zh-CN | 照片压缩 - 图片大小调整 | localized | localized | 467 | 4 | — |
| zh-TW | 照片壓縮 - 調整圖片大小 | localized | localized | 463 | 4 | — |
| de-DE | Fotos verkleinern - Bildgröße | localized | localized | 1,383 | 4 | — |
| fr-FR | Réduire photos - Compresser | localized | localized | 1,428 | 4 | — |
| es-ES | Reducir tamaño de fotos | localized | localized | 1,390 | 4 | — |
| pt-BR | Reduzir fotos - Comprimir | localized | localized | 1,362 | 4 | — |
| pt-PT | Reduzir fotos - Comprimir | localized | localized | 1,362 | 4 | — |
| it-IT | Ridurre foto - Comprimere | localized | localized | 1,299 | 4 | — |
| ru-RU | Уменьшить фото - Сжать | localized | localized | 1,257 | 4 | — |
| tr-TR | Fotoğraf boyutu küçültme | localized | localized | 1,301 | 4 | — |
| id-ID | Perkecil ukuran foto - Kompres | localized | localized | 1,270 | 4 | — |
| th-TH | ลดขนาดรูปภาพ - บีบอัดรูป | localized | localized | 1,029 | 4 | — |
| vi-VN | Giảm dung lượng ảnh - Nén ảnh | localized | localized | 1,172 | 4 | — |
| hi-IN | फोटो साइज़ कम करें - कंप्रेस | localized | localized | 1,300 | 4 | — |
| ar-SA | تصغير حجم الصور - ضغط الصور | localized | localized | 1,103 | 4 | — |
| nl-NL | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 2,073 | 6 | yes |
| pl-PL | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 2,038 | 6 | yes |
| ro-RO | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 2,132 | 6 | yes |
| cs-CZ | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 1,899 | 6 | yes |
| hu-HU | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 1,971 | 6 | yes |
| el-GR | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 2,145 | 6 | yes |
| sk-SK | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 1,945 | 6 | yes |
| bg-BG | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 2,121 | 6 | yes |
| hr-HR | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 1,974 | 6 | yes |
| sr-RS | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 1,906 | 6 | yes |
| lt-LT | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 2,019 | 6 | yes |
| lv-LV | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 1,957 | 6 | yes |
| et-EE | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 1,832 | 6 | yes |
| uk-UA | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 2,009 | 6 | yes |
| fa-IR | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 1,743 | 4 | — |
| he-IL | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 1,456 | 6 | yes |
| bn-BD | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 1,760 | 4 | — |
| sw-KE | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 1,899 | 6 | yes |
| ms-MY | Perkecil ukuran foto - Kompres | localized | localized | 1,270 | 4 | — |
| tl-PH | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 2,260 | 6 | yes |
| my-MM | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 2,262 | 6 | yes |
| km-KH | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 1,740 | 6 | yes |
| ne-NP | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 1,803 | 4 | — |
| si-LK | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 1,739 | 6 | yes |
| mn-MN | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 1,855 | 6 | yes |
| uz-UZ | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | KO | 778 | 6 | yes |
| kk-KZ | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 2,011 | 6 | yes |
| az-AZ | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 1,963 | 6 | yes |
| ky-KG | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 2,037 | 6 | yes |
| tg-TJ | Уменьшить фото - Сжать | localized | localized | 1,257 | 4 | — |
| am-ET | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 1,271 | 4 | yes |
| ta-IN | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 2,251 | 6 | yes |
| ur-PK | 사진 용량 줄이기 - 여권·증명사진 KB 조절 | KO | localized | 1,815 | 6 | yes |

## 4. What the store page claims, per template

The 30 long-template locales all include the same promise set (I read `cs`, `hu` and `el` line by line):

- fast presets 100 / 200 / 300 / 500 KB, 1 MB, 2 MB, or a custom KB value;
- width and height in pixels, with the **413×531** example and "under 500 KB";
- batch compression; **more than 5 images needs one ad**;
- JPG / PNG / WebP conversion;
- before/after size and a reduction percentage;
- gradual automatic adjustment of quality and resolution;
- on-device processing, the original saved as a new file, **EXIF location removed**, no sign-up, works offline, contains ads.

The 21 short-template locales describe the same app in four presets (100 / 200 / 500 KB, 1 MB) and never give the 413×531 example. `fr-FR` says "Préréglages 100 Ko, 200 Ko, 500 Ko et 1 Mo", `ru-RU` says "Быстрый выбор 100 КБ, 200 КБ, 500 КБ и 1 МБ", `de-DE` says "Schnellauswahl 100 KB, 200 KB, 500 KB und 1 MB". So a German or French user reads about four presets, while a Czech or Hungarian user reads about six and the passport-size example — for the same 1.0.2 build.

## 5. Why this matters for a one-person app

- **The description is the part that got translated twice.** The long template is clearly the newer copy (six presets, pixel example, ad gate); it landed in 30 locales — but of those 30 only `en` and `ja` got a localized title (plus Korean for `ko`), and the other 27 kept the Korean title.
- **Title and description can drift apart.** A user in `cs-CZ` or `pl-PL` sees a Korean app name in the results list and a fully localized explanation after tapping. The first impression is still the Korean string.
- **Fallbacks are silent.** `uz-UZ` returns the Korean description; `tg-TJ` returns Russian. Neither locale shows an error — the page just serves what exists.
- **The UI stays two languages.** Whatever the store page says in 49 locales, the bundle's dictionary has only `ko` and `en`, so a Czech user reads the description in Czech and then meets English buttons.

I did not touch the listing; this is only a read of the public pages on one day. If you maintain a small app's store presence, the cheap check is one loop over ~50 `hl`/`gl` pairs: count localized titles, localized descriptions, and which description version each locale serves. It took one request per locale and made the gaps (`uz`, `tg`, the Korean-title half of the long template) obvious.
