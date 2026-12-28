# Two permissions, nine packages, one 1.30 MB web bundle: what Simple Mirror's Android project actually ships (read from source)

Simple Mirror (심플 거울) is a free Android mirror app: open it and the front camera becomes a mirror in 0 seconds. Earlier posts looked at how it handles gestures, timers, zoom geometry and the four-step camera permission ladder. This one steps back and asks a smaller, blunter question: what is actually in the build?

I went through the project files that produce the app — `AndroidManifest.xml`, `capacitor.config.ts`, `package.json`, the eight files under `src/` and the built `dist/` folder — on 2026-12-29. Nothing here is from the Play page; it is file content and byte counts.

Short version:

- **Two permissions, no more:** `android.permission.CAMERA` and `android.permission.INTERNET`. No storage, no location, no microphone, no media-library permission.
- **The camera is not required hardware.** `android.hardware.camera.any` is declared with `android:required="false"`, so a device without a camera can still install the app (and see the in-app "camera not found" card).
- **One activity, one provider.** A single `MainActivity` (`launchMode="singleTask"`) and the stock Capacitor `FileProvider`; one `<meta-data>` entry holds the AdMob app ID.
- **Nine runtime dependencies, six dev dependencies** — Vue, Ionic, the Capacitor core/android/app packages and the AdMob plugin. No analytics or crash-reporting SDK.
- **1,303,373 bytes in `dist/` across 12 files.** A 1,200,174-byte main JS chunk, a 50,082-byte stylesheet, and ten small lazy chunks, one of them 98 bytes.
- **1,405 lines in `src/`**, of which `MirrorPage.vue` is 935 and `useMirrorCamera.ts` is 170.

## 1. The manifest, line by line

`android/app/src/main/AndroidManifest.xml` is 52 lines and 2,202 bytes. The substance is small enough to list whole:

| Element | Value | What it means |
|---|---|---|
| `<uses-permission>` | `android.permission.CAMERA` | the mirror itself; the WebView's `getUserMedia` asks for it at runtime |
| `<uses-permission>` | `android.permission.INTERNET` | present for the ad SDK; the mirror does not need the network |
| `<uses-feature>` | `android.hardware.camera.any`, `required="false"` | installable on devices without a camera |
| `<application>` | `allowBackup="true"`, `supportsRtl="true"` | system backup allowed; RTL layouts supported |
| `<meta-data>` | `com.google.android.gms.ads.APPLICATION_ID` = `ca-app-pub-7200030200292009~1608887601` | AdMob app ID |
| `<activity>` | `.MainActivity`, `launchMode="singleTask"`, `exported="true"` | one activity, one launcher intent filter |
| `<provider>` | `androidx.core.content.FileProvider`, `exported="false"`, `grantUriPermissions="true"` | the default Capacitor file provider |

There is no `RECORD_AUDIO`, no `ACCESS_FINE_LOCATION`, no `READ_MEDIA_IMAGES`, no `FOREGROUND_SERVICE`. For an app whose one job is showing a camera preview, two permissions is as short as the list gets — and the second one is there for the banner, not for the mirror.

One detail worth flagging for anyone copying this manifest: `allowBackup="true"` is Capacitor's template default. The app stores nothing personal (no account, no history), so there is nothing sensitive in a backup — but it is still a choice, not an accident of the template.

## 2. `capacitor.config.ts`: 38 lines, four that matter

| Setting | Value | Why |
|---|---|---|
| `appId` | `io.cho.simplemirror` | must match the Play package name |
| `webDir` | `dist` | the built Vite output |
| `backgroundColor` (root and `android`) | `#000000` | a black start so a white flash never crosses the mirror |
| `android.webContentsDebuggingEnabled` | `false` | no remote debugging in release |
| `server.androidScheme` | `https` | serves the app from `https://localhost` so `getUserMedia` runs in a secure context |

The `androidScheme: 'https'` line is the one that is load-bearing: on a plain `http://localhost` WebView, `navigator.mediaDevices` is undefined and the camera code never gets to ask for permission. The rest of the file is comments.

## 3. Dependencies: nine and six

`package.json` lists:

| Runtime dependencies (9) | Version |
|---|---|
| `@capacitor-community/admob` | ^8.4.2 |
| `@capacitor/android` | ^8.6.2 |
| `@capacitor/app` | ^8.1.2 |
| `@capacitor/core` | ^8.6.2 |
| `@ionic/vue` | ^9.0.12 |
| `@ionic/vue-router` | ^9.0.12 |
| `ionicons` | ^8.0.13 |
| `vue` | ^3.5.45 |
| `vue-router` | ^4.6.5 |

Dev dependencies (6): `@capacitor/cli`, `@types/node`, `@vitejs/plugin-vue`, `typescript`, `vite`, `vue-tsc`.

There is no HTTP client, no analytics package, no crash reporter and no state library. The only thing in the list that talks to the network is the AdMob plugin. That matches the store page's claim that the camera view stays on the device: there is no library in the project that could upload it.

## 4. The source: 1,405 lines in eight files

| File | Lines | Bytes | Role |
|---|---:|---:|---|
| `src/views/MirrorPage.vue` | 935 | 24,537 | the whole screen: video element, controls, ring light, zoom, freeze, brightness, error cards |
| `src/composables/useAdMobBanner.ts` | 184 | 6,975 | banner timing, retry, pause on background |
| `src/composables/useMirrorCamera.ts` | 170 | 4,574 | camera ladder, error classification, start/stop/retry |
| `src/theme/variables.css` | 38 | 1,308 | CSS variables |
| `src/main.ts` | 28 | 796 | app bootstrap |
| `src/router/index.ts` | 23 | 551 | a single route |
| `src/env.d.ts` | 18 | 591 | types |
| `src/App.vue` | 9 | 164 | `<ion-app><ion-router-outlet/></ion-app>` |

One screen, one route. The router file is 23 lines because there is exactly one page to route to — the app has no menus, no settings screen, no onboarding.

## 5. `dist/`: 12 files, 1,303,373 bytes

| File | Bytes |
|---|---:|
| `assets/index-p90xqaCk.js` | 1,200,174 |
| `assets/index-BqHa6K0K.css` | 50,082 |
| `assets/p-DZnVmCdW-C1aEvs5g.js` | 37,611 |
| `assets/p-CGPlqk2U-Cn5MkzrP.js` | 4,662 |
| `assets/p-CEQhyzEV-DPzCVoou.js` | 3,684 |
| `assets/web-DofGKof_.js` | 2,550 |
| `assets/p-BAId-lif-DlapvFV2.js` | 1,573 |
| `assets/web-B1rp8ASs.js` | 844 |
| `assets/p-CvJCRpUX-DNeS2kJQ.js` | 617 |
| `assets/p-BjZLJLiN-B6fbe3qJ.js` | 489 |
| `assets/p-ZjP4CjeZ-DJ1DGIsW.js` | 98 |
| `index.html` | 989 |

The 1.2 MB main chunk is Ionic + Vue + the page itself. The ten `p-*` and `web-*` files are the lazy pieces Vite splits out for the Capacitor plugin bridges (AdMob, App, Preferences, Filesystem and friends) — the largest, 37,611 bytes, is the AdMob web bridge; the smallest is 98 bytes. Total web payload is 1.30 MB; the app's whole job is one `<video>` element fed by `getUserMedia`.

## 6. Reading the manifest as a privacy statement

The interesting comparison is not against other mirror apps (I have not measured those) but against the app's own store description. The description says: no account, no login, camera view processed only on the device and never sent or saved, works offline. The project files agree with each claim in a checkable way:

- **No account/login:** no auth dependency, no HTTP client, no account screen in `src/`.
- **Camera on device:** `CAMERA` is the only sensor permission; there is no storage or media permission to write a photo even if the code tried.
- **Offline:** the only network dependency is AdMob; `dist/` is bundled, not fetched.
- **Camera optional:** `required="false"` plus the `not-found` error card in `useMirrorCamera.ts`.

The one thing that does reach the network is the banner, and the manifest says so with `INTERNET` and the AdMob app ID. A reviewer who diffs the two gets the same answer both ways.

## 7. What is worth copying

- **Declare only the permissions the feature needs.** Two lines in the manifest is the cheapest privacy review you will ever pass.
- **Make optional hardware optional in the manifest.** `required="false"` plus a clear in-app error is friendlier than a filtered-out install.
- **Set the WebView scheme deliberately.** `https` is what makes `getUserMedia` exist; the comment in the config explains that to the next person.
- **Keep the black background in the native config, not only in CSS.** The flash before the first frame is a native window, not your page.
- **Let the file count be small.** Eight source files, one route, 1,405 lines — a one-purpose app that reads in an afternoon.

## 8. Limits

- File content and byte counts were read from the project on 2026-12-29; a later release can add permissions or dependencies.
- I did not decompile the APK for this post — the numbers are from the source tree and `dist/` build output, not from the Play download. They can differ if the store build sets extra flags.
- The "what is worth copying" list is my reading of one small app, not a benchmark against others.
- Whether the banner actually loads depends on the AdMob account state at runtime; this post only says the SDK is declared and initialised.

Simple Mirror is free, ad-supported, and on Google Play: <https://play.google.com/store/apps/details?id=io.cho.simplemirror> — guides are at <https://cho9199.github.io/mirror-ko.html> (Korean), <https://cho9199.github.io/mirror-tr.html> (Turkish) and <https://cho9199.github.io/mirror-it.html> (Italian).
