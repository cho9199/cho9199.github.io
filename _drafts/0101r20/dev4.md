# One screen, five photos and a reward gate: what Photo Size Reducer's only screen actually does (read from the 1.0.2 bundle)

**Photo Size Reduction (사진 용량 줄이기)** is a free Android utility that shrinks photos to a target KB/MB size and, optionally, to given pixel dimensions. Earlier posts here opened its 1.0.2 APK: the 957,968-byte JS bundle, the 434 files in `res/`, the 6.36 MB dex, the three-class `ImageCompressorPlugin`, its 51 Play locales against two UI languages.

This post stays inside the web bundle and reads the **single Vue component the whole app is**: `HomePage`, one screen, its state and the calls it makes.

## One file, two languages

The entire string table is an object with two keys, `ko` and `en`, about twenty entries each:

```js
const strings = {
  ko: { title: '사진파일용량줄이기', pick: '사진 선택하기', picked: '{n}장 선택됨', /* … */ },
  en: { title: 'Photo Size Reducer', pick: 'Select photos',   picked: '{n} selected', /* … */ },
};

const lang = ref(navigator.language?.toLowerCase().startsWith('ko') ? 'ko' : 'en');
```

- The initial language is **`ko` only when the device locale starts with `ko`**, otherwise `en`. A manual choice (the KO / EN buttons in the header) is written to `Preferences` under the key `lang` and restored at start; `document.documentElement.lang` is kept in sync.
- `t(key, vars)` does a plain `{name}` replacement, e.g. `picked: '{n} selected'` → "3 selected".
- The Chinese/Japanese/… Play listings all land on this same English screen — the 51 store locales and the 2 UI languages are the same app.

## The picker call: `limit: 0` means no limit

```js
const { files } = await FilePicker.pickImages({ limit: 0 });
photos.value = files.filter(f => f.path).map(f => ({ path: f.path, name: f.name, size: f.size }));
```

Files without a `path` are dropped (a web picker returns objects without one). Each kept item carries only `path`, `name` and `size` — nothing is read into memory at pick time.

## The form is four inputs with small defaults

| Field | State | Default | Notes |
|---|---|---|---|
| Target size | `target` (KB) | **200** | Segmented presets `[100, 200, 500, 1024]`, the last labelled "1 MB", plus a free number field |
| Width | `width` (px) | `null` → sent as `0` | optional |
| Height | `height` (px) | `null` → sent as `0` | optional |
| Auto-reduce resolution | `allowShrink` | `true` | on by default: "Auto-reduce resolution if the size is too large" |
| Output format | `format` | `jpeg` | `jpeg` · `png` · `webp` — WebP is rendered only when the platform is not iOS |

The preset list in this bundle is worth a note: the Play listing advertises 100 KB / 200 KB / 300 KB / 500 KB / 1 MB / 2 MB; **the screen's own quick picks in 1.0.2 are 100, 200, 500 and 1024 KB**, and everything else (300 KB, 2 MB …) goes through the numeric field, which is always visible. Default with no typing: **200 KB, JPEG, shrink allowed**.

## The 5-photo gate

There is one threshold constant in the component:

```js
const BATCH_FREE_LIMIT = 5;

async function compressAll() {
  if (photos.value.length > BATCH_FREE_LIMIT && !ads.batchUnlocked) {
    if (!(await ads.showRewarded())) return toast(t('needAd'));
    ads.batchUnlocked = true;
  }
  // …
}
```

- Up to **5 photos**, the job starts immediately.
- **6 or more**, and `batchUnlocked` is not yet set, the app shows a rewarded video first. If it is not completed, the toast is the `needAd` string — "Watch the full ad to unlock batch processing." — and nothing is compressed.
- `batchUnlocked` is an in-memory flag on the ad manager (`this.batchUnlocked = false` in its constructor): once a reward is watched, **the whole rest of this app session** is unlocked, and the next launch asks again.

This is the code behind the Play listing's line "Batch processing of more than 5 images requires watching an ad."

## One native call per photo, in a `for` loop

```js
for (const p of photos.value) {
  const r = await ImageCompressor.compress({
    path: p.path,
    targetKB: target.value || 200,
    format: format.value,
    maxWidth: width.value || 0,
    maxHeight: height.value || 0,
    allowShrink: allowShrink.value,
  });
  results.value.push({ name: p.name, before: p.size, after: r.size, ok: r.ok, out: r.path, w: r.width, h: r.height });
  done.value++;
  saveHistory({ name: p.name, before: p.size, after: r.size, at: Date.now() });
}
```

- The loop is **sequential** — one `await` per photo — and the button label is a live progress string `busy: 'Processing… ({done}/{total})'` with a progress bar bound to `done / total`.
- A rejection is caught per photo and stored as an error row (`ok: false`, `err`), so one bad file does not stop the batch.
- The native side returns five fields: `size`, `ok`, `path`, `width`, `height`. Nothing else crosses the bridge.
- `ok: false` shows the `failFit` string: "Could not reach the target size. Turn on auto-reduce resolution or raise the size."

## What the result list shows

Each row is a Card with a thumbnail of the output path, then:

- **before → after** with `formatBytes`: `1,048,576` and above become `x.x MB`, everything else `Math.round(n / 1024)` KB;
- the reduction as `Math.round((1 − after / before) × 100)` → "p% smaller", shown only when `after < before`;
- `width×height px` when the plugin returned them;
- an error line instead when `ok` is false;
- a **Save / Share** button that calls the Share plugin with `file://` + the output path (the only exit for the files — the app does not show a "saved to gallery" toast itself, it hands the file to the system share sheet).

## Ads after the job

The ad manager keeps a counter and a minimum gap:

```js
const INTERSTITIAL_EVERY = 1;   // jobs
const INTERSTITIAL_GAP_MS = 0;

async afterJob() {
  this.jobs++;
  if (this.jobs < this.every || Date.now() - this.last < this.gap) return;
  await AdMob.showInterstitial();
  this.jobs = 0; this.last = Date.now(); this.prepareInterstitial();
}
```

With `every = 1` and `gap = 0` (the minified bundle carries them as `Hx = 1`, `Wx = 0`), **each completed compression job is followed by an interstitial** when one is prepared. The banner is an adaptive banner at the bottom; consent info is requested at init and the consent form is shown if required; the rewarded video for the batch gate comes from its own ad unit.

## A 50-entry history nobody reads back

After each photo the component appends `{ name, before, after, at }` to a `Preferences` key called `history`, newest first, capped with `.slice(0, 50)`:

```js
const next = [...entries, ...(await readHistory())].slice(0, 50);
await Preferences.set({ key: 'history', value: JSON.stringify(next) });
```

In the 1.0.2 bundle `readHistory` is called only by this writer — the screen never displays the list. It is a ledger that is kept, not a feature that is shown.

## What the bundle does not contain

No network calls, no upload endpoint, no account. The screen's own footer string says it in both languages: "Your originals are never changed, and photos are never uploaded to a server." Everything above is the whole surface of the app: pick → set a size → optional pixels → compress one by one → show before/after → share.

I build small free Android apps alone in Korea. **Photo Size Reduction** is on Google Play (`com.cho.uploadready`, free, contains ads: an interstitial after each compression job, and one rewarded video per session to lift the 5-photo batch limit).
