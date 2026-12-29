# Three classes of its own in a 10,113-class dex: Photo Size Reducer 1.0.2's ImageCompressorPlugin, read from bytecode

Photo Size Reducer (사진 용량 줄이기, `com.cho.uploadready`) shrinks a photo to a target KB size and optional pixel dimensions. Earlier posts here measured its 957 KB JavaScript bundle, its store page across 51 Play locales, and the zip layout of the 1.0.2 APK (`classes.dex` 6,363,844 bytes, no `.so` files). This post opens that `classes.dex` at the bytecode level and reads **the only app-specific classes that exist in it**.

Nothing here comes from a staging build or a running app. The APK measured is `photo-size-reducer-universal-3.apk` (4,015,226 bytes, SHA-256 prefix `43ac368bdf7c69de`); `classes.dex` inside it is 6,363,844 bytes (SHA-256 prefix `c10ba4c4b34b4a68`). A Python script (`dev2_measure.py`) parsed the DEX header and tables, walked each class's `class_data_item`, and swept the instruction stream of every method to collect the string, method and type references it uses.

Short version:

- **10,113 class definitions in the dex, and exactly 3 of them belong to the app:** `Lcom/cho/uploadready/ImageCompressorPlugin;`, its inner `...$a;`, and `MainActivity`. The other 10,110 come from Capacitor, AndroidX and the AdMob libraries, renamed to one-letter names by R8 (`Lcom/getcapacitor/V;`, `Lcom/getcapacitor/i;`, `Lu0/b;` ...).
- **The app's own bytecode is tiny:** 3 classes, 2 fields, 13 methods (counting constructors and one synthetic bridge), and **819 code units** (16-bit instruction words) in total. One method, `process`, holds 250 of them.
- **One public plugin entry point:** `compress(Lcom/getcapacitor/W;)V` (101 code units, 14 registers). Every other plugin method is private. It reads eight string constants: `path`, `targetKB`, `format`, `maxWidth`, `maxHeight`, `allowShrink` — plus the error text `path is required` and the default `jpeg`.
- **The result is written under a folder named `UploadReady`** with filenames starting `UR_` (plus `System.currentTimeMillis` and an extension among `jpg`, `png`, `webp`), and returned as a JSObject with keys `ok`, `path`, `size`, `width`, `height`.
- **Two failure strings in the whole plugin:** `path is required` (missing path) and `decode failed`; a wrapper adds `compress failed` with `Throwable.getMessage()`.
- **EXIF is handled in native code:** `load(String)` constructs `androidx.exifinterface.media.a` (renamed `ExifInterface`), reads the `Orientation` tag, and rotates through `Matrix.postRotate` before `Bitmap.createBitmap`.
- **`encode(Bitmap, String, int)`** picks `Bitmap.CompressFormat.PNG` for `png`, `WEBP` for `webp` (it checks `Build.VERSION.SDK_INT`), JPEG otherwise — writing into a `ByteArrayOutputStream`.
- **The inner class `$a`** is just a `byte[] a` and a `boolean b`, built by `ImageCompressorPlugin$a(byte[], boolean)`.

## 1. The dex header, in numbers

| Field | Value |
|---|---:|
| File size | 6,363,844 bytes |
| Header size | 112 bytes |
| `string_ids_size` | 31,385 |
| `type_ids_size` | 11,442 |
| `proto_ids_size` | 13,290 |
| `field_ids_size` | 28,656 |
| `method_ids_size` | 51,713 |
| `class_defs_size` | 10,113 |

Scanning those 10,113 class names for `com/cho/uploadready` returns the 3 classes below. The package string `com/cho/uploadready` occurs 3 times in the string pool; `ImageCompressorPlugin` occurs 2 times.

## 2. The three app classes

| Class | Access | Superclass | Fields | Methods |
|---|---|---|---|---:|
| `Lcom/cho/uploadready/ImageCompressorPlugin;` | public | `Lcom/getcapacitor/V;` (Capacitor `Plugin`) | 0 | 10 |
| `Lcom/cho/uploadready/ImageCompressorPlugin$a;` | package | `Ljava/lang/Object;` | 2 | 1 |
| `Lcom/cho/uploadready/MainActivity;` | public | `Lcom/getcapacitor/i;` (Capacitor `BridgeActivity`) | 0 | 2 |

`MainActivity.onCreate(android.os.Bundle)` is 9 code units. It calls `com/getcapacitor/i;->onCreate` and `com/getcapacitor/i;->C0`, and the only app type it references is `ImageCompressorPlugin` — the bridge registration. Its constructor is 4 code units, just calling the superclass.

The inner class `$a` has two instance fields — `a: [B` (a byte array) and `b: Z` (a boolean) — and an 8-code-unit constructor `(byte[], boolean)`.

The plugin itself has no fields at all. Its 10 methods:

| Method | Access | Signature | Registers | Code units | Strings it loads |
|---|---|---|---:|---:|---|
| `compress` | public | `(Lcom/getcapacitor/W;)V` | 14 | 101 | `path`, `targetKB`, `format`, `jpeg`, `maxWidth`, `maxHeight`, `allowShrink`, `path is required` |
| `process` | private | `(String, long, String, int, int, boolean) → Lcom/getcapacitor/J;` | 15 | 250 | `UploadReady`, `UR_`, `.`, `jpg`, `png`, `webp`, `ok`, `path`, `size`, `width`, `height` |
| `load` | private | `(String) → Landroid/graphics/Bitmap;` | 13 | 180 | `Orientation`, `decode failed` |
| `fit` | private | `(Bitmap, String, long) → Lcom/cho/uploadready/ImageCompressorPlugin$a;` | 13 | 94 | `png` |
| `open` | private | `(String) → Ljava/io/InputStream;` | 4 | 52 | `content://`, `file://` |
| `encode` | private | `(Bitmap, String, int) → [B` | 5 | 48 | `png`, `webp` |
| `render` | private | `(Bitmap, int, int, boolean) → Landroid/graphics/Bitmap;` | 7 | 28 | — |
| `lambda$compress$0` | private synthetic | `(PluginCall, String, long, String, int, int, boolean) → void` | 19 | 37 | `compress failed` |
| `o` | public static synthetic | `(ImageCompressorPlugin, PluginCall, String, long, String, int, int, boolean) → void` | 9 | 4 | — |
| `<init>` | public | `()V` | 1 | 4 | — |

Code units are the 16-bit instruction words stored per method in a `code_item`; registers is the `registers_size` field. Summed over the three classes the count is 819.

## 3. What `compress` reads from JavaScript

The public `compress` method takes one Capacitor `PluginCall` (`Lcom/getcapacitor/W;`, obfuscated) and pulls parameters with the call's `getString` / `getInteger` / `getBoolean` helpers (`W;->e`, `k`, `p`, `q`, `s`). Its eight string constants tell the parameter names directly:

`path` (required — when missing, the plugin answers with the literal `path is required`), `targetKB`, `format` (compared against `jpeg`), `maxWidth`, `maxHeight`, `allowShrink`.

Those names match the object the web layer sends: in the 957,968-byte JS bundle the call is `Rx({path, targetKB, format, maxWidth, maxHeight, allowShrink})`. On the native side, `compress` boxes integers with `Integer.valueOf`/`intValue`, checks a Boolean (`Boolean.TRUE`), creates a `java.lang.Thread`, and starts it with a runnable wrapper `Lu0/b;` — the work is done off the bridge thread, and the result comes back through `lambda$compress$0`, whose catch path reads `Throwable.getMessage()` and prefixes `compress failed`.

## 4. The private pipeline, method by method

**`open(String)` — where the photo comes from.** Two string checks: `content://` goes to `ContentResolver.openInputStream(Uri.parse(path))`, while `file://` (and plain paths) go through `Uri.parse(path).getPath()` into `new FileInputStream(new File(...))`. It needs only 4 registers and 52 code units.

**`load(String)` — decode and rotate.** It constructs `BitmapFactory.Options`, calls `BitmapFactory.decodeStream`, and on failure throws an `Exception` with message `decode failed`. It also constructs `androidx.exifinterface.media.a` (the R8-shortened `ExifInterface`), queries `Orientation` with `a;->c`, builds an `android.graphics.Matrix`, calls `isIdentity`, and if the orientation is not identity calls `postRotate` and `Bitmap.createBitmap`. It takes `Math.max` of the bitmap's width and height somewhere in that path. This is the heaviest helper after `process`: 180 code units, 15 method references.

**`render(Bitmap, int, int, boolean)` — fit to the target pixel box.** Its 28 code units reference `Bitmap.createScaledBitmap`, `Bitmap.createBitmap`, a `Canvas` constructor, `Canvas.drawColor`, `Canvas.drawBitmap` and `Bitmap$Config.ARGB_8888`. The method body is short, but both the scalar-resize call and a canvas-based draw exist in it, and it takes a boolean — consistent with a two-path "compose onto a canvas or scale directly" helper.

**`encode(Bitmap, String, int)` — format switch.** It compares the format string against `png` and `webp` (`String.equals`), reads `Bitmap$Config`/`Build$VERSION.SDK_INT`, and calls `Bitmap.compress` with the int quality argument into a `ByteArrayOutputStream`, returning `toByteArray()`. Three `CompressFormat` fields are referenced: `JPEG`, `PNG`, `WEBP`.

**`fit(Bitmap, String, long)` — hit the KB target.** 94 code units, 13 registers. It calls `encode` and `String.equals("png")`, and returns the inner `$a` pair `(byte[], boolean)`. The pair is the natural shape of "bytes produced, target met or not": `$a.a` is the encoded bytes and `$a.b` a boolean. (The loop arithmetic lives inside `fit`; this reading names what it references rather than decompiling every branch.)

**`process(...)` — write the file and build the JS result.** 250 code units, 15 registers, 26 method references and 11 string constants — the biggest method in the app's own code. It calls `getExternalFilesDir` and `mkdirs` for a folder whose name is the literal `UploadReady`, builds a file name from `UR_` + `System.currentTimeMillis()`, picks an extension from `jpg`/`png`/`webp`, writes with `FileOutputStream.write` and closes it, and returns `Lcom/getcapacitor/J;` (a JSObject) populated with `ok`, `path`, `size`, `width`, `height`. It also uses `Math.max`, `Math.min` and `Math.round` on the dimensions it reports.

So the whole native contract is: a path or `content://` URI in; a decoded, EXIF-rotated bitmap; a resized bitmap; a byte array aimed at `targetKB`; and a stored file under the app's external files directory called `UploadReady/UR_<millis>.<ext>`, returned to JavaScript as five JSON fields.

## 5. What the bytecode says is *not* there

- **No custom native libraries:** `lib/` in the APK holds no `.so` files (measured in the earlier zip post), and the plugin's method references stay in `android.graphics`, `android.content`, `android.net`, `java.io`, `java.lang`, `androidx.exifinterface`.
- **No storage or media permission code:** `open()` reads through a `ContentResolver` stream for `content://` URIs, which is how it can work from the system picker without broad storage access.
- **No network classes:** none of the app's own methods reference `java.net`, `okhttp` or similar; the web layer's privacy line ("photos are never uploaded to a server") is consistent with a native path that only touches `getExternalFilesDir`.
- **No extra plugin methods:** `compress` is the only public method on the plugin. Everything else is `private` plus one synthetic bridge.

## 6. What this read does not establish

This is a static read of one APK's `classes.dex`. It does not run the compression, does not measure output sizes, and does not prove the exact loop count inside `fit` (the branches were not fully decompiled). R8 renamed library classes and may have inlined or merged other code; the method names `compress`, `encode`, `load`, `fit`, `render`, `process` and `open` are the names present in this 1.0.2 build's dex.

### How this was measured

`dev2_measure.py` parses the DEX header (`string_ids`, `type_ids`, `proto_ids`, `field_ids`, `method_ids`, `class_defs`), decodes each `class_data_item` with ULEB128, and linearly sweeps every method's instruction array using the standard Dalvik opcode widths to collect `const-string`, `invoke-*`, field and type references. Class and method access flags are decoded from the raw flag bits (`public` 0x1, `private` 0x2, `static` 0x8, `synthetic` 0x1000, `constructor` 0x10000). All counts in the tables are from that script's JSON output; nothing was run or emulated.
