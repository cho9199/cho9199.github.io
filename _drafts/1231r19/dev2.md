# One localStorage key and one canvas frame: what Simple Mirror keeps between launches (read from source)

**Simple Mirror (심플 거울)** is a free Android mirror app: you open it and the front camera is already a mirror, with a 3-level edge ring light, a mirror/real-view toggle, 2× zoom, freeze and brightness by swipe. Earlier posts here took apart its camera-request ladder, its four controls, its zoom geometry and its iOS shell. This one asks a narrower question: **what does the app keep, and what does it throw away?**

The answer, from the 1,387 lines of the source (Vue + TypeScript, seven files under `src/` excluding type declarations): **one localStorage key, one `'1'`**. The freeze frame never becomes a file.

## The only persistent value in the app

`views/MirrorPage.vue` defines a single storage key:

```ts
const HINT_STORAGE_KEY = 'simple-mirror:seen-hint';
```

It is read once when the camera becomes active, and written 4.5 seconds after the hint is shown:

```ts
function maybeShowHint(): void {
  let seen = false;
  try { seen = localStorage.getItem(HINT_STORAGE_KEY) === '1'; } catch { seen = false; }
  if (seen) return;

  hintVisible.value = true;                       // "화면을 탭하면 버튼 · 두 번 탭하면 2배"
  window.setTimeout(() => {
    hintVisible.value = false;
    try { localStorage.setItem(HINT_STORAGE_KEY, '1'); } catch {}
  }, 4_500);
}
```

That is the whole storage story:

- The key holds the string `'1'` — not JSON, no timestamp, no counter.
- A search of `src/` shows **no other `localStorage`, `sessionStorage` or `indexedDB` call** and no cookie use.
- The camera error code, zoom, mirror flip, ring-light level and brightness all start from constants on every launch: `isMirrored = true`, `zoom = 1`, `isFrozen = false`, `brightness = 1`, `ring = 'off'`.
- Both the read and the write sit in `try/catch` — if storage is blocked, the app simply shows the hint again next time ("다음에 한 번 더 보일 뿐", says the code comment).

## Freeze is a canvas copy, not a screenshot

The freeze button calls `toggleFreeze()`, which either captures or resumes:

```ts
function captureFrame(): void {
  const video = videoEl.value;
  const canvas = canvasEl.value;
  if (!video || !canvas || video.videoWidth === 0) return;

  canvas.width  = video.videoWidth;
  canvas.height = video.videoHeight;

  const context = canvas.getContext('2d');
  if (!context) return;

  context.drawImage(video, 0, 0, canvas.width, canvas.height);
  isFrozen.value = true;
  video.pause();
}

function unfreeze(): void {
  if (!isFrozen.value) return;
  isFrozen.value = false;
  const video = videoEl.value;
  if (video && cameraActive.value) void video.play().catch(() => undefined);
}
```

A few things follow from those 20 lines:

- **The canvas matches the stream's own frame size** (`video.videoWidth × video.videoHeight`), not the CSS size. The camera ladder asks for 1920 × 1080 first, then 1280 × 720, then just `facingMode: 'user'`. At 1920 × 1080 an RGBA canvas is 2,073,600 pixels, about **7.9 MiB** of temporary memory — one frame, held until you unfreeze or leave.
- **The frozen image exists only in that canvas element** (`<canvas v-show="isFrozen" class="camera freeze-frame">`). There is **no `toDataURL`, `toBlob` or file write** in the component — nothing to find in the gallery, nothing to delete.
- **It inherits the view transforms.** The canvas sits inside the same `.video-layer` whose inline style is `transform: scale(zoom) scaleX(isMirrored ? -1 : 1); filter: brightness(1…2.2)`. So a paused frame keeps the 2× zoom, the mirror flip and the brightness you set, because those are CSS on the layer, not pixels in the buffer.
- **Unfreeze is just `video.play()`** — the paused `<video>` continues from the live stream; no re-capture.
- **Any tap on a frozen screen resumes it** (`if (isFrozen.value) { unfreeze(); showControls(); return; }`).

## Nothing survives the app going to the background

The Android lifecycle listener in the same file does this on `isActive === false`:

```ts
pauseBannerClock();
await hideBanner();
unfreeze();
camera.stop();
```

and on `isActive === true`: `await camera.start(); await resumeBanner();`.

The back-button exit path is the same plus `removeBanner()` and `App.exitApp()`: hide controls, pause the banner clock, unfreeze, stop the camera, then exit. So the camera track is released whenever the app is not on screen, and the frozen canvas is cleared on the way out.

## What this means for a one-purpose camera app

- **"We don't store your photos" is verifiable from the code**: one 23-character localStorage key holding `'1'`, no file API, no network call in the component.
- **A freeze button does not need a screenshot pipeline.** `drawImage` + `video.pause()` is enough, and it is free of storage permissions.
- **If you want the frozen frame to stay zoomed/flipped/bright**, put the transforms on a wrapper element rather than baking them into the canvas.
- **Guard `video.videoWidth === 0`** before drawing; on Android WebView the first frames can arrive before dimensions are known.

## Limits

This is the Vue/TypeScript source of Simple Mirror as it sits in the project (Android package `io.cho.simplemirror`, free on Google Play, no sign-in). It does not cover the native Capacitor plugins (AdMob banner, App) or the iOS release folder, which were written up separately. Line counts exclude `env.d.ts` and generated files. The app is on Google Play: [Simple Mirror (심플 거울)](https://play.google.com/store/apps/details?id=io.cho.simplemirror).
