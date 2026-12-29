# An 8-second banner clock, a 30-second retry and four states: reading Simple Mirror's 184-line AdMob composable

Simple Mirror (심플 거울) is a free Android mirror app: open it and the front camera is a mirror in 0 seconds. Its Play listing promises "no full-screen ads between the mirror" — instead, "after a moment, one quiet banner appears at the bottom". Earlier posts read the project's manifest and bundle sizes, its camera permission ladder, its gesture timings and its 2× zoom geometry. This post reads the code behind that one sentence about the banner.

The material is two files from the project on 2026-12-29: `src/composables/useAdMobBanner.ts` (184 lines, 6,975 bytes) and the banner clock inside `src/views/MirrorPage.vue` (935 lines, 24,537 bytes). Numbers below are measured with `dev2_measure.py` (`dev2_result.json`).

Short version:

- **The banner waits 8,000 ms** after the camera becomes active before it is first requested (`BANNER_DELAY_MS = 8_000`).
- **The clock only runs while the mirror is on screen.** Backgrounding pauses it and accumulates the elapsed time; coming back resumes from where it stopped, not from zero.
- **A failed load is retried after 30,000 ms**, and only if the request was not already taken by the one-shot gate.
- **Four states, four methods:** `show()`, `hide()`, `resume()`, `remove()` — hide on background, resume on foreground, remove on exit (back button).
- **50 dp is reserved before the SDK reports the real height** (`DEFAULT_BANNER_HEIGHT_DP = 50`), then replaced by the `SizeChanged` event; a `FailedToLoad` resets the height to 0 so no empty gap remains.
- **The ad unit switches by an env flag:** sample unit `ca-app-pub-3940256099942544/6300978111` unless `VITE_REAL_ADS === 'true'` (and not forced back by `VITE_FORCE_TEST_ADS`), then the real unit `ca-app-pub-7200030200292009/2670687835`.
- **Android native only:** `isSupported = Capacitor.isNativePlatform() && Capacitor.getPlatform() === 'android'`.

## 1. Why the banner is delayed

The Play sentence "after a moment" is a constant:

```ts
/** 거울이 켜진 뒤 하단 배너가 처음 나오기까지의 시간(ms). 8000 = 8초 */
const BANNER_DELAY_MS = 8_000;
```

Eight seconds from the moment the camera stream is active. The rest of the screen's timings are much shorter — controls fade after 3,000 ms, a double tap is 280 ms — so the banner is deliberately the slowest thing in the app: fast enough that a free app still earns its keep, slow enough that the first thing you see is a mirror, not an ad.

## 2. A clock that counts only while the camera is on

The delay is not a `setTimeout(show, 8000)` fired at page load. It is a small clock with three variables and three functions in `MirrorPage.vue`:

```ts
let bannerTimer: number | undefined;
let bannerStartedAt = 0;
let bannerElapsed = 0;

function startBannerClock() { /* record Date.now(), schedule remaining */ }
function pauseBannerClock() { /* clear timeout, add Date.now() - startedAt to elapsed */ }
function scheduleBanner(elapsed) { /* setTimeout for max(0, 8000 - elapsed) */ }
```

A `watch(cameraActive)` starts the clock when the stream becomes active and pauses it when the camera stops. So if the user opens the app (2 seconds), gets a permission prompt, backgrounds the app for a minute, then comes back, the eight seconds are counted from **active camera time**, not wall-clock time. That also means the banner never pops up on the first frame after a resume: the remaining time is scheduled on the next active change.

## 3. The 30-second retry

When the timer fires, `revealBanner()` asks for the banner. If the call returns false, the conditions for a retry are checked:

```ts
const shown = await showBanner();
if (!shown && adsSupported && !hasBeenRequested.value) {
  // 광고 로딩 실패 → 30초 뒤 한 번 더 시도한다.
  bannerTimer = window.setTimeout(() => { void revealBanner(); }, 30_000);
}
```

The comment says it: "ad failed to load → try once more after 30 seconds". If the gate (`hasBeenRequested`) is already true, there is no retry loop — the state machine in the composable has taken over.

## 4. The one-shot gate and the height bookkeeping

Inside `useAdMobBanner.ts`, `show()` does four things in order:

1. returns false if the platform is not Android native (`isSupported`) or if `hasBeenRequested` is already true;
2. sets `hasBeenRequested = true` **before** the await, so two screens or two calls can never request two banners;
3. initialises AdMob once (`initialize({ initializeForTesting: USE_TEST_ADS })`, cached in `initPromise`) and attaches two listeners;
4. calls `showBanner({ adId, adSize: ADAPTIVE_BANNER, position: BOTTOM_CENTER, margin: 0, isTesting: USE_TEST_ADS })`.

If any of that throws, `hasBeenRequested` is set back to false ("so a later attempt can try again") and `lastError` keeps the message.

The two listeners are the whole layout story:

| Event | What the composable records | Why |
|---|---|---|
| `SizeChanged` | `height = Math.max(0, Math.round(size.height))` | the real height in dp (`dp == CSS px` on Android WebView) replaces the 50 dp default |
| `FailedToLoad` | `isVisible = false; height = 0` | no empty gap at the bottom when there is no ad |

The default is `DEFAULT_BANNER_HEIGHT_DP = 50`, used "until SizeChanged arrives so the UI does not cover the banner". The page reads it as a CSS variable (`--banner-height`) and uses it twice: the lower controls sit at `calc(var(--banner-height, 0px) + var(--app-safe-bottom, 0px) + 96px)` and the bottom hint at `+ 18px`. That is how the "quiet banner" stays out of the way of the mirror UI: the layout makes room for it as a number, not by guessing.

## 5. Four states: show, hide, resume, remove

| Method | AdMob call | Local state |
|---|---|---|
| `show()` | `showBanner(...)` | `isVisible = true`, `hasBeenRequested = true`, height defaults to 50 |
| `hide()` | `hideBanner()` | `isVisible = false` (the ad object is kept) |
| `resume()` | `resumeBanner()` | `isVisible = true` — only if a request was already made and it is hidden |
| `remove()` | `removeBanner()` | `isVisible = false`, `height = 0`, `hasBeenRequested = false`, both listeners removed |

`MirrorPage.vue` wires them to the Android lifecycle:

- `appStateChange` → when `isActive` is true: `camera.start()` and `resumeBanner()`; when false: `pauseBannerClock()`, `hideBanner()`, `unfreeze()`, `camera.stop()`.
- Back button (`backButton` listener): `exitApp()` with an `isExiting` guard — `hideControls()`, `pauseBannerClock()`, `unfreeze()`, `camera.stop()`, then `await removeBanner()` in a `try` whose `finally` is `App.exitApp()`.
- Unmount: `camera.stop()`, `removeBanner()`, and removal of the two plugin listener handles.

The comment at the top of the composable states the scope in one line: this is a single bottom banner and **the app has no full-screen ads** ("전면 광고는 이 앱에서 쓰지 않는다"). There is no interstitial or rewarded code in this file.

## 6. Sample ads by default

The switch is a single exported boolean:

```ts
export const USE_TEST_ADS =
  import.meta.env.VITE_FORCE_TEST_ADS === 'true' || import.meta.env.VITE_REAL_ADS !== 'true';
```

Read that as: sample ads unless the build explicitly sets `VITE_REAL_ADS=true`, and never if `VITE_FORCE_TEST_ADS=true` sits in the environment. So `npm run dev` and a plain `npm run build` both show the Google sample unit (`ca-app-pub-3940256099942544/6300978111`); only a build made with the flag uses the app's own unit (`ca-app-pub-7200030200292009/2670687835`). The same boolean is passed twice to AdMob — `initialize({ initializeForTesting: USE_TEST_ADS })` and `showBanner({ isTesting: USE_TEST_ADS })` — so the SDK is told the same thing at init time and at request time. A comment next to the flag warns that clicking your own live ad is a policy violation; that is why the default is the sample.

## 7. What the numbers say

- **One boolean, two listeners, 184 lines.** A "simple" ad integration is mostly not about showing the banner; it is about all the moments when you must not (background, exit, unmount, second call).
- **The gate before the await is the fix for the classic double banner.** `hasBeenRequested = true` before the async call, reset only on failure.
- **Time-based UI needs a clock, not a timeout.** Splitting `bannerTimer` / `bannerStartedAt` / `bannerElapsed` is five more lines and makes the 8-second delay survive background pauses.
- **Layout anticipates the ad.** Reserving 50 dp before `SizeChanged` and resetting to 0 on `FailedToLoad` is what keeps the controls from sitting under a banner that is not there yet.

Measured from `/workspace/work/simple-mirror-app` on 2026-12-29 (`dev2_measure.py` → `dev2_result.json`); this is the Android project source, and the numbers are file contents and byte counts, not from the Play listing.
