# A 6.36 MB dex, 527 entries, zero .so files: what else the 1.0.2 Photo Size Reducer APK holds

Photo Size Reducer (사진 용량 줄이기, `com.cho.uploadready`) is a free Android app that compresses a photo to a target size in KB or MB and, optionally, to exact pixel dimensions such as 413×531. A previous post dug into the web bundle inside the 1.0.2 APK — 957,968 bytes of JavaScript. This one asks the other question: if the JavaScript is only a quarter of the bytes, what is the rest?

I opened `photo-size-reducer-universal-3.apk` (4,015,226 bytes, SHA-256 prefix `43ac368bdf7c69de`) with Python's `zipfile` plus a small binary-XML string-pool reader on 2026-12-29 (`dev2_measure.py` → `dev2_result.json`). Nothing here is from a running app or a staging build.

Short version:

- **527 entries; 8,446,974 bytes uncompressed, 3,883,816 bytes compressed.**
- **One dex, 6,363,844 bytes uncompressed** (2,780,347 compressed) — 75.3% of the uncompressed total, and the single biggest file.
- **No native libraries:** zero `lib/` entries and zero `.so` files anywhere in the archive. The app is Java/Kotlin plus a WebView.
- **`assets/public` is 15 files, 1,001,563 bytes** — the 957,968-byte main JS chunk, a 19,706-byte stylesheet, 7 lazy chunks, 3 web shims and a 393-byte `index.html`; `cordova.js` and `cordova_plugins.js` are 0 bytes.
- **The manifest names 9 permissions** — three Privacy Sandbox ad-services permissions plus INTERNET, network state, wake lock, foreground service, job service and dump; there is **no CAMERA, no storage and no media permission**.
- **`resources.arsc` is 455,380 bytes and stored uncompressed**; `res/` holds 434 files in 42 directories.

## 1. The whole archive by group

| Group | Files | Compressed B | Uncompressed B |
|---|---:|---:|---:|
| `classes.dex` | 1 | 2,780,347 | 6,363,844 |
| `assets/public` | 15 | 223,132 | 1,001,563 |
| `resources.arsc` | 1 | 455,380 | 455,380 |
| `res/…` (all densities and layouts) | 434 | — | 512,127 |
| `assets/native-bridge.js` | 1 | 9,532 | 53,102 |
| `AndroidManifest.xml` | 1 | 4,159 | 18,552 |
| `kotlin/kotlin.kotlin_builtins` | 1 | 5,129 | 18,653 |
| everything else (META-INF, etc.) | 73 | — | — |

The dex is 13.3× the compressed size of the main JS chunk (2,780,347 vs 209,239) — the JavaScript compresses extremely well (223 KB compressed for the whole 1.00 MB `assets/public` folder), the dex much less so (6.36 MB → 2.78 MB). The dex alone is 71.6% of the archive's compressed payload and 75.3% of its uncompressed total.

## 2. What a 6.36 MB dex is made of

The dex is one file and the app's Java/Kotlin code plus whatever libraries are bundled: AdMob (the manifest's ad-services permissions point there), Capacitor and its plugins, and Kotlin runtime data (`kotlin/kotlin.kotlin_builtins`, 18,653 bytes, is in the APK as a separate entry). There are no split dex files: `classes2.dex`, `classes3.dex` do not exist in the archive.

That is why the "no native code" claim is safe to make: with zero `.so` files, image resizing, EXIF stripping and encoding in this app all happen in JVM code and in WebView JavaScript — there is no libjpeg-turbo or similar C library shipped to compare against.

## 3. assets/public: the web layer, 15 files, 1,001,563 bytes

| File (under `assets/public/`) | Uncompressed B | Role |
|---|---:|---|
| `assets/index-Ci8Q9TEe.js` | 957,968 | main chunk (Vue, Ionic, Capacitor, all screens) |
| `assets/index-HN1mKi7q.css` | 19,706 | stylesheet |
| `assets/p-DX5m9g56-CougRSmX.js` | 10,468 | lazy chunk |
| `assets/p-DmzFY5IC-DPfPLZ2-.js` | 4,841 | lazy chunk |
| `assets/p-BV-zKay--BcX7piEK.js` | 1,615 | lazy chunk |
| `assets/web-BzixtAGo.js` | 1,557 | web shim |
| `assets/p-D6Ynv7Xh-DkSFyQTj.js` | 1,253 | lazy chunk |
| `assets/web-C-uUqR7n.js` | 1,245 | web shim |
| `assets/p-Dw7GNDKq-HxsqOfy0.js` | 1,015 | lazy chunk |
| `assets/p-CgkrslTX-BRxQQ75J.js` | 674 | lazy chunk |
| `assets/p-Ck0lEczL-C4XdpYSa.js` | 467 | lazy chunk |
| `index.html` | 393 | page shell |
| `assets/web-FL4wqQOK.js` | 361 | web shim |
| `cordova.js` | 0 | empty placeholder |
| `cordova_plugins.js` | 0 | empty placeholder |

`assets/public/index.html` is 393 bytes — smaller than the one in Simple Mirror's iOS folder (989 bytes). Three web shims (361 to 1,557 bytes) are the desktop-browser stubs for the Capacitor plugins. The two zero-byte Cordova files are the only "empty" entries in the folder.

Outside `assets/public`, `assets/native-bridge.js` is 53,102 bytes (9,532 compressed) — Capacitor's bridge script, about 1/18th the size of the main chunk.

## 4. The manifest: 9 permissions, 143 strings

The compiled `AndroidManifest.xml` is 18,552 bytes and its string pool holds 143 strings. The permissions that come out of it:

| Permission | What it is for |
|---|---|
| `android.permission.INTERNET` | ads and loading |
| `android.permission.ACCESS_NETWORK_STATE` | connectivity checks |
| `android.permission.WAKE_LOCK` | keep the screen on while processing / Ads |
| `android.permission.FOREGROUND_SERVICE` | AdMob's foreground service |
| `android.permission.BIND_JOB_SERVICE` | job scheduling from a library |
| `android.permission.DUMP` | declared by a bundled SDK |
| `android.permission.ACCESS_ADSERVICES_AD_ID` | Privacy Sandbox ad ID |
| `android.permission.ACCESS_ADSERVICES_ATTRIBUTION` | Privacy Sandbox attribution |
| `android.permission.ACCESS_ADSERVICES_TOPICS` | Privacy Sandbox topics |

What is **not** in the list: `CAMERA`, `READ_EXTERNAL_STORAGE`, `READ_MEDIA_IMAGES`, `WRITE_EXTERNAL_STORAGE`, `RECORD_AUDIO`. The photo picker goes through the system file chooser, so the app never asks the user for a runtime permission — only for the ads-related ones the ad SDK merges in.

The manifest's string pool also contains `1.0.2` (the versionName). The APK file itself is 4,015,226 bytes; its compressed payload is 3,883,816 bytes (the file adds headers and the signature block), and its uncompressed total is 8,446,974 bytes.

## 5. What the numbers say

- **The app is 1 MB of web UI and 6.4 MB of runtime.** Its own logic (resize, EXIF, formats) is inside the 958 KB main chunk; the dex is the tax for Capacitor, AdMob and Kotlin on Android.
- **Zero `.so` files is a design choice with a cost and a benefit.** No native image code to maintain and no ABI splits to build; the price is a 6.36 MB dex and 2.78 MB compressed that every install carries.
- **No camera or storage permission is what lets it work offline-first.** With only ads and connectivity permissions, the privacy claim ("all processing on the device") is consistent with a manifest that cannot read your whole gallery.
- **455 KB of resources.arsc plus 512 KB of res/ files stored uncompressed** is the price of shipping the framework's layouts (`res/layout`: 46 files), animations (`res/anim`: 24 files) and 83 `res/drawable` files — together 967 KB, more than four times the compressed web layer (223 KB).

All numbers come from reading the APK on disk: `dev2_measure.py` → `dev2_result.json` (2026-12-29). The file's SHA-256 prefix is `43ac368bdf7c69de`.
