# Two copies of the same web app: measuring Photo Read's iOS bundle, modern vs legacy

**Photo Read (포토리드)** is a free Android photo translator: you photograph small print, it recognises the text (OCR), translates it into Korean, English, Chinese or Japanese, and reads it aloud. An earlier post here measured the 1,218,603-byte main JavaScript file of its iOS release folder. This one looks at the other half of that folder: **a complete second, "legacy" copy of the same app** that ships next to the modern build.

The folder is `ios-work/iPhone-Releases/PhotoRead/ios/App/App/public` — 26 files, **2,764,807 bytes** before the icon and splash assets. Half of it is duplication.

## The whole folder, split three ways

| Group | Files | Bytes | Share of folder |
|---|---:|---:|---:|
| Modern build (main JS, 10 chunks, CSS) | 11 | 1,339,569 | 48.4% |
| Legacy build (legacy main JS, 10 chunks, polyfills) | 12 | 1,416,886 | 51.2% |
| Shared shell (`index.html`, `favicon.png`) | 2 | 8,352 | 0.3% |
| **Total** | **26** | **2,764,807** | 100% |

The modern main file is `assets/index-CEKrzWFB.js` at **1,218,603 bytes**. The legacy one is `assets/index-legacy-q53s8eIa.js` at **1,287,918 bytes** — 69,315 bytes larger (+5.7%). On top of that, the legacy side adds `polyfills-legacy-Dilw2CUN.js` (74,249 bytes) and slightly larger copies of all ten chunks.

## Every chunk exists twice

Vite's legacy plugin re-emits the lazy chunks under a `-legacy-` suffix with its own hash. Pairing them by name prefix:

| Chunk (modern) | Bytes | Chunk (legacy) | Bytes | Δ |
|---|---:|---|---:|---:|
| p-Ct2aBEue-Gm5kNagk.js | 36,768 | p-Ct2aBEue-legacy-CcEqkyNo.js | 37,888 | +1,120 |
| p-YNnH1_Hs-DI-cosG4.js | 4,678 | p-YNnH1_Hs-legacy-_NEEhfMd.js | 4,810 | +132 |
| p-B4IBdPVJ-l0iWJPAb.js | 3,672 | p-B4IBdPVJ-legacy-BPP6xcDC.js | 3,743 | +71 |
| p-C1AxSUnp-Cwl7gUw8.js | 1,573 | p-C1AxSUnp-legacy-BVQBrnVl.js | 1,675 | +102 |
| p-BVNUhOOf-Drs0N6Cp.js | 617 | p-BVNUhOOf-legacy-VZAjcvc0.js | 716 | +99 |
| p-DD92Fw3n-ReHRSAqd.js | 489 | p-DD92Fw3n-legacy-BlDJydvZ.js | 589 | +100 |
| p-ZjP4CjeZ-DJ1DGIsW.js | 98 | p-ZjP4CjeZ-legacy-ClCrdaHU.js | 172 | +74 |
| **p-* chunks total** | **47,895** | | **49,593** | +1,698 |

Three small `web-*` chunks are also emitted twice (modern 2,333 + 844 + 1,683 = 4,860 bytes; legacy 1,771 + 2,423 + 932 = 5,126 bytes). Their hashes do not line up by name, so they are shown as totals rather than pairs. Chunks overall: **52,755 → 54,719 bytes** (+1,964).

CSS is **not** duplicated: one `index-_SvpNj0J.css`, 68,211 bytes.

## How `index.html` chooses between them

The 2,572-byte `index.html` is a Vite + `@vitejs/plugin-legacy` output:

- A modern `<script type="module" crossorigin src="/assets/index-CEKrzWFB.js">` plus three `<link rel="modulepreload">` for the chunks it needs immediately.
- A tiny inline module that throws unless `import.meta.resolve`, dynamic `import()` and async generators work, and sets `window.__vite_is_modern_browser = true`.
- `<script nomodule crossorigin id="vite-legacy-polyfill" src="/assets/polyfills-legacy-Dilw2CUN.js">` and `<script nomodule id="vite-legacy-entry" data-src="/assets/index-legacy-q53s8eIa.js">System.import(...)`.
- The usual Safari 10.1 `nomodule` fix snippet.

In a browser that supports ES modules, the `nomodule` scripts are simply ignored; the legacy files are downloaded only if the module probe fails.

## Why have legacy at all when the app targets iOS 18?

The Xcode project sets `IPHONEOS_DEPLOYMENT_TARGET = 18.0` (four occurrences in `project.pbxproj`). Any WKWebView on iOS 18 is a modern browser: `import.meta`, module scripts and async generators are all supported, so the `nomodule` fallback should never fire on a supported device.

Yet the legacy copy is **1,416,886 bytes — 51.2% of the web folder** — and the manifest does not exclude it. plugin-legacy emits it by default; shipping it is a choice to opt out of, not to opt in to. On a Korean-market, Android-first app whose iOS build is only submitted at 1.0, trimming it is one config line and about 1.4 MB.

## What the legacy build actually changes

A quick token count on the two main files shows the transform is conservative — most syntax is left alone because the code and its dependencies are already ES5-friendly:

| Token | Modern `index-CEKrzWFB.js` | Legacy `index-legacy-q53s8eIa.js` |
|---|---:|---:|
| `=>` | 2,449 | 2,444 |
| `?.` | 305 | 287 |
| `??` | 163 | 134 |
| `class ` | 100 | 100 |
| `async ` | 212 | 211 |

So the +69,315 bytes is not a rewrite but mostly the legacy entry/loader plumbing (SystemJS registration for every chunk, and helpers), plus the 74,249-byte polyfill file.

## What is worth copying

- If you use `@vitejs/plugin-legacy` with a modern minimum (Capacitor 6/7 + iOS 15+ or Android System WebView), check whether the legacy output is actually reachable before you ship it — count the `nomodule` targets.
- Measure both builds and compare hashes by chunk name prefix: the legacy build re-hashes, so a naive diff looks like ten new files.
- The module probe (`__vite_is_modern_browser`) is a good pattern even without legacy: it fails fast on old WebViews instead of a white screen.

## Limits

These numbers are file sizes on disk in the iOS release folder (as shipped in the 1.0 build submitted for review); they are not the App Store binary size, which applies thinning and compression, and I did not check whether the Xcode build phase excludes any files. The app's Android side (four recognition languages, on-device processing) is described on Google Play: [Photo Read (포토리드)](https://play.google.com/store/apps/details?id=io.cho.photo_read).
