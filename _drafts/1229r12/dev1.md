# 1,218,603 bytes of main JS between a photo and a spoken translation: what Photo Read's web bundle contains

Photo Read (포토리드) is a free Android photo translator: you take a picture, it recognises the text (OCR), translates it into Korean, English, Chinese or Japanese, and reads the translation aloud after an ad. The Play listing also makes two promises that shape the code: photos and recognised text are processed on the device, and the language file is downloaded on first use.

An earlier post described the pipeline in the abstract. This one opens the actual build. I measured the `public/assets` folder of the iOS release project on 2026-12-29 — the Capacitor web layer that is shared by the app — with a small Python script (`dev1_measure.py`): 24 files, byte counts, string tables, plugin calls and every constant that appears in the main chunk.

Short version:

- **24 files, 2,756,455 bytes.** 23 JavaScript files (2,688,244 bytes) and one stylesheet (68,211 bytes).
- **The main chunk is 1,218,603 bytes** (`index-CEKrzWFB.js`, SHA-256 prefix `fabf7098078e0f5f`), plus a 1,287,918-byte legacy build, a 74,249-byte legacy polyfills file, and 7 lazy pairs of tiny chunks (98 bytes to 36,768 bytes).
- **Four languages, 38 strings each** — 152 strings in total, 2,556 characters across all four.
- **Three native plugins on the boundary:** `Camera`, `TextToSpeech`, and a custom `OcrTranslate` with three methods — `recognize`, `identify`, `translate`.
- **Script detection is three thresholds, not a model call:** 3 kana → Japanese, 2 Hangul → Korean, 2 Han → Chinese, otherwise the longest Latin field (then `identify`, then `und` → `en`).
- **Speech is chunked at 1,500 characters**, breaking at the last space, newline or `。` when that is past the halfway point, and checks the voice is installed before it starts.
- **The ad is one interstitial**, prepared in advance, re-prepared after it closes, with a different unit ID for iOS and Android.

## 1. What is in the folder

| File | Bytes | Role |
|---|---:|---|
| `index-CEKrzWFB.js` | 1,218,603 | main modern chunk: Vue, Ionic, Capacitor, i18n, all screens |
| `index-legacy-q53s8eIa.js` | 1,287,918 | legacy (pre-ES-module) build of the same app |
| `polyfills-legacy-Dilw2CUN.js` | 74,249 | legacy polyfills |
| `index-_SvpNj0J.css` | 68,211 | stylesheet |
| `p-Ct2aBEue-Gm5kNagk.js` | 36,768 | the largest lazy chunk (TTS / plugin bridge) |
| `p-YNnH1_Hs-DI-cosG4.js` | 4,678 | lazy chunk |
| `p-B4IBdPVJ-l0iWJPAb.js` | 3,672 | lazy chunk |
| `p-C1AxSUnp-Cwl7gUw8.js` | 1,573 | lazy chunk |
| `p-BVNUhOOf-Drs0N6Cp.js` | 617 | lazy chunk |
| `p-DD92Fw3n-ReHRSAqd.js` | 489 | lazy chunk |
| `p-ZjP4CjeZ-DJ1DGIsW.js` | 98 | lazy chunk (the smallest) |

The remaining 12 files are the legacy twins of the lazy chunks (172 to 37,888 bytes) and three tiny `web-*.js` shims (844, 1,683, 2,333 bytes) that let the Capacitor plugins run in a desktop browser. In short: 11 modern JS files and 12 legacy JS files.

## 2. Four languages, 38 strings each

The interface is not a translation service; it is a hand-written dictionary of 38 keys per language. The same 38 keys exist in all four dictionaries (`i18n_keys_same_set = true`):

| Language | Keys | Total characters | Longest string |
|---|---:|---:|---|
| Korean (`ko`) | 38 | 570 | 60 chars (`errTtsVoice`) |
| English (`en`) | 38 | 1,066 | 98 chars (`errTtsVoice`) |
| Chinese (`zh`) | 38 | 374 | 42 chars (`chooseLangSub`) |
| Japanese (`ja`) | 38 | 546 | 58 chars (`errTtsVoice`) |

The strings are where the guard rails live. `errTtsVoice` says, in each language, that the device has no voice for that language and points the user to Settings → Text-to-speech to install the voice data. `chooseLangSub` is the only place the four names appear together: "언어를 선택하세요 · 选择语言 · Select language · 言語を選択". The language picker order is fixed in the bundle: 한국어 → 中文 → English → 日本語, and the remembered choice is a single `localStorage` key, `targetLang`.

The voice table maps the same four codes to BCP-47 voice tags: `ko-KR`, `zh-CN`, `en-US`, `ja-JP`. The "read aloud" language is chosen with the same list the interface uses (`appLang`), which is why the menu shows native names rather than codes.

## 3. The native boundary: three plugins, three methods

The web layer never touches OCR, translation or speech directly. It calls a Capacitor plugin registered as `OcrTranslate`:

```js
const t = await wS.recognize({ uri });   // returns { korean, english, chinese, japanese, latin }
const { lang } = await wS.identify({ text: t.text });
const out = await wS.translate({ text: t.text, source: t.lang, target: n });
```

Three methods, in the order they run: `recognize` reads the image at `uri`, `identify` is only called when the script score could not decide the source language, and `translate` takes `{ text, source, target }` and returns `{ text }`. If source equals target, the function returns the text unchanged without a native call: translating Korean to Korean is a no-op.

The camera side is a single call, and a short one:

```js
const photo = await Camera.getPhoto({
  quality: 90,
  allowEditing: false,
  resultType: CameraResultType.Uri,
  source,          // camera or photo library
});
```

`allowEditing: false` means no crop screen — what the camera hands over is what OCR gets. That is a deliberate trade: one less tap for the user, and one less chance for a silently rotated crop.

## 4. Which script is this? Three thresholds and a fallback

The recogniser returns all four candidate strings at once, and a small function picks one by counting code points in Unicode blocks:

```js
function pickText(e) {
  const kana   = count(e.japanese, /[\u3040-\u30FF]/g);
  const hangul = count(e.korean,   /[\uAC00-\uD7A3]/g);
  const han    = count(e.chinese,  /[\u4E00-\u9FFF]/g);
  if (kana >= 3 && kana >= hangul) return { text: e.japanese.trim(), lang: 'ja' };
  if (hangul >= 2 && hangul >= han) return { text: e.korean.trim(),   lang: 'ko' };
  if (han >= 2)                     return { text: e.chinese.trim(),  lang: 'zh' };
  return { text: e.latin.trim() || longestOf(e), lang: null };
}
```

The asymmetry is the interesting part. Japanese needs **3 kana** and must beat Hangul, because kanji alone cannot distinguish Japanese from Chinese: a Japanese sentence with only kanji will fall through to the Chinese branch or be identified later. Korean needs **2 Hangul syllables** and must beat Han, because Korean text can contain Han characters (names, official terms). Han characters need **2** — one stray Han glyph should not decide the language. Only when none of the three fires does the code fall back to the `latin` field (or the longest string in the result) and ask the native `identify`; when that returns `und` (undetermined), the app calls it English.

## 5. Speech: 1,500-character chunks and a voice you may not have

Long text is not fed to TTS in one call. A chunker cuts it into pieces of at most **1,500 characters**:

```js
function chunk(text, size = 1500) {
  const rest = Array.from(text.trim());
  const out = [];
  while (rest.length > size) {
    const head = rest.slice(0, size).join('');
    const cut = Math.max(head.lastIndexOf(' '), head.lastIndexOf('\n'), head.lastIndexOf('。'));
    const at = cut > size / 2 ? Array.from(head.slice(0, cut + 1)).length : size;
    out.push(rest.slice(0, at).join(''));
    rest.splice(0, at);
  }
  if (rest.length) out.push(rest.join(''));
  return out;
}
```

A cut only moves back to a sentence or word boundary if that boundary sits **past the halfway point** (750 characters); otherwise the chunk is cut hard at 1,500. For Korean and Chinese, which do not space words the same way, `。` is the only punctuation the code looks for.

Before speaking, the app asks the engine whether the voice is installed: `isLanguageSupported({ lang: 'ko-KR' })`. If it is not, it throws `TTS_VOICE_MISSING`, which maps to the `errTtsVoice` string — the "install voice data in Settings" message. Plays are `rate: 1, pitch: 1, volume: 1`, one chunk at a time, and a single counter increments on every "stop" or new "speak": when the counter changes, the loop between chunks stops. That is how the Stop button cuts a long read in the middle without waiting for the current sentence to finish.

## 6. The ad that sits between the text and the voice

The user flow says: check the translation, press [OK], "an ad will play first, then the text will be read aloud". In code that is one interstitial, prepared ahead of time:

- the plugin is `AdMob`; the unit ID depends on platform — iOS `ca-app-pub-7200030200292009/8904268121`, Android `ca-app-pub-7200030200292009/5877445880`;
- `AdMob.initialize()` at startup, then `prepareInterstitial({ adId, isTesting: false })` so the ad is loaded before the user reaches the button;
- when the button is pressed, `showInterstitial()`; listeners for `Dismissed` and `FailedToShow` both resolve the promise, drop the handles and call `prepareInterstitial` again for the next read;
- if preparing failed earlier, `show` first tries to prepare, and if that still fails the promise resolves immediately — the reading continues without an ad.

There is no consent-form call in this bundle (`requestConsentInfo` / `showConsentForm` count: 0); the ad flow here is just initialize → prepare → show → re-prepare.

## 7. What the numbers say

- **The app is mostly framework, not OCR.** 1.22 MB of main chunk for 152 interface strings and a handful of functions: Vue, Ionic and Capacitor account for most of it, and the actual recognition and translation live behind the native plugin. That is why the bundle can be this large while the photo never leaves the phone — the expensive models are not in JavaScript.
- **Four languages is a design budget, not a limitation to apologise for.** 38 strings per language is small enough to keep all four translations in one file and to keep the "which language is this" logic to three thresholds.
- **Legacy builds cost more than the modern one.** The legacy twin of the main chunk is 69,315 bytes larger than the modern one, and the legacy polyfills add another 74,249 bytes — worth remembering when sizing an "offline" bundle.
- **The voice is a system dependency.** One boolean check (`isLanguageSupported`) and one explicit error string are what stand between a correct translation and a silent screen.

These figures are from the iOS release folder's `public/assets` on 2026-12-29 (`dev1_measure.py`, `dev1_result.json`); the Android build may carry different plugin versions, but the web layer and the constants above are the same app.
