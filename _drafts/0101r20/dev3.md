# Three regexes and a 1,500-character split: how Photo Read decides what language it just read, and how it says it

**Photo Read (포토리드)** is a free Android camera-translation app: you photograph text, it runs OCR, translates and reads the result aloud. It recognises four languages — Korean, English, Chinese, Japanese — and earlier posts here took apart its OCR preprocessing, its 1.2 MB web bundle, its 104-line iOS bridge and its bundle's modern/legacy split.

This post is about the small JavaScript layer that sits between the native OCR result and the phone's text-to-speech engine. I read it out of the app's main web bundle (`assets/index-*.js`, 1,218,603 bytes, the same 1.2 MB of main JavaScript an earlier post measured).

## The four voices are a fixed table

```js
const SS = [
  { code: 'ko', label: '한국어',   voice: 'ko-KR' },
  { code: 'zh', label: '中文',     voice: 'zh-CN' },
  { code: 'en', label: 'English',  voice: 'en-US' },
  { code: 'ja', label: '日本語',   voice: 'ja-JP' },
];
```

The `code` is what the translation call uses; the `voice` is what the TTS engine is asked for. There are exactly four — the same four the Play listing names — and the list is also used to validate a language code (`code => list.some(…)`).

## Step 1: the OCR plugin hands back fields, not text

The native `OcrTranslate` plugin's `recognize({uri})` resolves to an object with one field per script: `japanese`, `korean`, `chinese`, `latin`. The JS counts characters inside each field with three regexes:

```js
const count = (s, re) => (s.match(re) || []).length;

function pickScript(r) {
  const ja = count(r.japanese, /[\u3040-\u30FF]/g);   // kana
  const ko = count(r.korean,   /[\uAC00-\uD7A3]/g);   // Hangul syllables
  const zh = count(r.chinese,  /[\u4E00-\u9FFF]/g);   // CJK ideographs
  if (ja >= 3 && ja >= ko) return { text: r.japanese.trim(), lang: 'ja' };
  if (ko >= 2 && ko >= zh) return { text: r.korean.trim(),   lang: 'ko' };
  if (zh >= 2)             return { text: r.chinese.trim(),  lang: 'zh' };
  return { text: r.latin.trim() || Object.values(r).sort((a, b) => b.length - a.length)[0].trim(), lang: null };
}
```

(Full source names: `ES` in the bundle, 5 lines.)

The thresholds are tiny and asymmetric, and they have visible consequences:

| Check | Range counted | Threshold | Why it matters |
|---|---|---|---|
| Japanese | `U+3040–U+30FF` — hiragana + katakana **only** | ≥ 3 kana and ≥ Korean count | A Japanese line written almost entirely in kanji (`東京都議会議員選挙`) has zero kana, falls through and is labelled Chinese if it has ≥ 2 ideographs |
| Korean | `U+AC00–U+D7A3` — precomposed Hangul syllables only | ≥ 2 and ≥ Chinese count | Compatibility jamo (`ㄱ`, `ㅏ`, U+3130–318F) are not counted; a line built from separated jamo can fall through to "unknown" |
| Chinese | `U+4E00–U+9FFF` | ≥ 2 | The catch-all of the three: anything with two ideographs and no kana/Hangul claim ends up here |
| Otherwise | `latin` field | — | If `latin` is empty, the longest field wins, and the language is left `null` |

## Step 2: the unknown case goes to the native identifier

```js
async function readImage(uri) {
  if (!uri || !isNative) throw Error('OCR_UNAVAILABLE');
  const pick = pickScript(await OcrTranslate.recognize({ uri }));
  if (!pick.text) return { text: '', lang: null };
  const lang = pick.lang ?? (await OcrTranslate.identify({ text: pick.text })).lang;
  return { text: pick.text, lang: lang === 'und' ? 'en' : lang };
}
```

So a Latin-script photo is not guessed in JS at all: the plugin's `identify({text})` returns a language code, and the BCP-47 "undetermined" answer is mapped to `en`. Anything the identifier cannot name becomes English.

## Step 3: translation skips when source equals target

```js
async function translate(text, source, target) {
  if (!text.trim() || !source) throw Error('INVALID_TRANSLATION');
  if (source === target) return text;
  return (await OcrTranslate.translate({ text, source, target })).text;
}
```

Two guards: empty text or a missing source throws `INVALID_TRANSLATION` (which the UI shows as the failed-translation message), and if the detected language is already the one you asked to read, **the text is returned untouched and the native translate call never happens**.

## Step 4: 1,500 code points, cut at the last space, newline or 。

The speech function does not send the whole page to the engine at once:

```js
function chunk(text, limit = 1500) {
  const out = [];
  let rest = Array.from(text.trim());           // code points, not UTF-16 units
  while (rest.length > limit) {
    const head = rest.slice(0, limit).join('');
    const cut = Math.max(head.lastIndexOf(' '), head.lastIndexOf('\n'), head.lastIndexOf('。'));
    const n = cut > limit / 2 ? Array.from(head.slice(0, cut + 1)).length : limit;
    out.push(rest.slice(0, n).join(''));
    rest = rest.slice(n);
  }
  if (rest.length) out.push(rest.join(''));
  return out;
}
```

- The unit is **1,500 code points** (`Array.from`), so an emoji or a CJK extension character is one, not two UTF-16 units.
- It looks for the last space, newline or Japanese full stop `。` in the first 1,500.
- **If that break is past the halfway mark (750) it cuts there** and the next chunk starts a sentence; if the only break is earlier than halfway, it prefers a hard cut at 1,500 to a very short chunk.
- A 4,000-character page becomes three chunks (1,500 / 1,500 / 1,000) at most — and the chunk boundaries follow sentence ends whenever the text allows.

## Step 5: a session counter is the stop button

```js
let session = 0;
const newSession = () => ++session;

async function speak(text, code, id) {
  const voice = SS.find(x => x.code === code).voice;
  const { supported } = await TextToSpeech.isLanguageSupported({ lang: voice });
  if (!supported) throw Error('TTS_VOICE_MISSING');
  for (const part of chunk(text)) {
    if (id !== session) return;                  // someone pressed stop
    await TextToSpeech.speak({ text: part, lang: voice, rate: 1, pitch: 1, volume: 1 });
  }
}
```

Each "read aloud" gets a fresh session number; the loop checks it before every chunk, so pressing stop between chunks stops the reading at the next boundary. Stop also calls the native `TextToSpeech.stop()`. The voice is checked **before** speaking — an unsupported voice throws `TTS_VOICE_MISSING`, which the UI turns into the Korean message about installing voice data in the phone's text-to-speech settings.

## The small things this design decides

- A menu photo in Japanese with enough kana is read as Japanese; a signboard that is 90 % kanji is read as Chinese — and if that was wrong, the translation source is wrong too.
- English is the default answer for anything unidentified, including `und`.
- Asking to read text that is already in the language you chose skips translation entirely.
- Speech is chunked at sentence ends and can be stopped at the next boundary.
- All of this runs on the phone; the bundle contains no translation endpoint and no upload call — the OCR and translation calls go through the native plugin, which the Play listing says processes photos and recognised text only on the device.

I build small free Android apps alone in Korea. **Photo Read** is on Google Play (`io.cho.photo_read`, free, contains ads, 4 languages). Earlier posts on its OCR preprocessing and bundle contents are on this profile.
