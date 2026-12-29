# Four recognition languages, three methods, one "Busy" guard: Photo Read's 104-line iOS bridge

Photo Read (포토리드, `io.cho.photo_read`) is a free Android app that turns a photo of small print into a translation read aloud, in four languages: Korean, English, Chinese and Japanese. The iOS release folder of the same app keeps the whole Capacitor project in plain text, so the native side can be read line by line. This post measures only that native bridge: `AppDelegate.swift` (104 lines, 5,462 bytes) and the handful of files around it in `ios/App`.

Nothing here comes from a staging build or from a running app: the numbers are file sizes, line counts and string constants read from `ios-work/iPhone-Releases/PhotoRead/ios/App` (AppDelegate SHA-256 prefix `e38c5b805a6f7fe4`).

Short version:

- **One custom plugin, `OcrTranslate`, with three promise methods:** `recognize`, `identify`, `translate`. It is registered in `PhotoBridgeController.capacitorDidLoad()`, and `Main.storyboard` points its view controller at `PhotoBridgeController`.
- **Six imports, four of them Apple frameworks:** `UIKit`, `Capacitor`, `Vision`, `NaturalLanguage`, `SwiftUI`, `Translation`.
- **`recognize` asks Vision for `.accurate` text in `ko-KR`, `ja-JP`, `zh-Hans`, `en-US`** with `automaticallyDetectsLanguage = true`, then returns the *same* joined string under four keys: `latin`, `korean`, `chinese`, `japanese`.
- **`identify` is one line of `NLLanguageRecognizer`:** dominant language of the text, `"und"` when unknown, cut to two letters.
- **`translate` is Apple's `Translation` framework behind a SwiftUI `ProgressView().translationTask`**, presented over the web view with `.overFullScreen`, and it refuses to start while any view controller is already presented (`"Busy"`).
- **Four rejection strings in total:** `Missing image`, `Invalid image`, `Missing language`, `Busy`.
- **`Info.plist` declares exactly two usage descriptions** — camera and photo library — plus the AdMob app ID; no microphone, location or tracking key.

## 1. What is in the release folder

| File | Lines | Bytes |
|---|---:|---:|
| `App/AppDelegate.swift` (native bridge + plugin) | 104 | 5,462 |
| `App/SceneDelegate.swift` | 24 | 899 |
| `App/Info.plist` | 76 | 2,484 |
| `CapApp-SPM/Package.swift` | 39 | 2,004 |
| `App/capacitor.config.json` | 1 | 232 |
| `App/public/index.html` | 40 | 2,572 |
| `App/public/assets/*` (24 files) | — | 2,756,455 |

`SceneDelegate.swift` is stock Capacitor: it creates a window with `CAPBridgeViewController()` and forwards `openURLContexts` / `continue userActivity` to `SceneDelegateProxy`. The interesting class sits in the same file as the app delegate.

## 2. How the plugin is wired in

`AppDelegate.swift` holds both the stock `AppDelegate` and a small subclass:

```swift
class PhotoBridgeController: CAPBridgeViewController {
    override func capacitorDidLoad() {
        bridge?.registerPluginInstance(OcrTranslate())
    }
}
```

`Main.storyboard` sets `customClass="PhotoBridgeController"` on its view controller, so the storyboard-based launch path loads the subclass and registers the plugin instance. `SceneDelegate` (used by the scene manifest in `Info.plist`) creates a plain `CAPBridgeViewController()` — both launch paths exist in the folder.

The plugin itself is declared with `@objc(OcrTranslate)` and conforms to `CAPPlugin, CAPBridgedPlugin`:

| Property | Value |
|---|---|
| `identifier` | `OcrTranslate` |
| `jsName` | `OcrTranslate` |
| `pluginMethods` | `recognize`, `identify`, `translate` — all `.map`ped to `CAPPluginMethod(name:returnType: CAPPluginReturnPromise)` |

Three names, three promise methods. No event listeners, no `notifyListeners` calls.

## 3. `recognize`: Vision, `.accurate`, four recognition languages

The method takes a single argument, `uri`:

1. `guard let path = call.getString("uri") else { call.reject("Missing image"); return }`
2. `let url = path.hasPrefix("/") ? URL(fileURLWithPath: path) : URL(string: path)`
3. `guard let url, url.isFileURL else { call.reject("Invalid image"); return }`

So a bare `/…` path is treated as a file path, anything else must parse as a URL and still be a file URL — an `http(s)` link is rejected as `Invalid image` before any work starts.

Recognition runs on `DispatchQueue.global(qos: .userInitiated)` with one request:

| Setting | Value |
|---|---|
| Request | `VNRecognizeTextRequest()` |
| `recognitionLevel` | `.accurate` |
| `recognitionLanguages` | `["ko-KR", "ja-JP", "zh-Hans", "en-US"]` |
| `automaticallyDetectsLanguage` | `true` |
| Handler | `VNImageRequestHandler(url: url, options: [:])` |
| Text | `request.results?.compactMap { $0.topCandidates(1).first?.string }.joined(separator: "\n")` |

The result is resolved under four keys, all holding the same string:

```swift
call.resolve(["latin": text, "korean": text, "chinese": text, "japanese": text])
```

That is the part worth flagging: Vision returns one text for the whole image; the native method does not run four separate recognitions. The four keys exist as a shape for the web layer (which knows which language the user picked), and each gets the identical `text`. The only per-call cost is one `VNRecognizeTextRequest` with four recognition languages enabled.

Errors are the framework's own: the `catch` calls `call.reject(error.localizedDescription)`.

## 4. `identify`: one line

```swift
let lang = NLLanguageRecognizer.dominantLanguage(for: call.getString("text") ?? "")?.rawValue ?? "und"
call.resolve(["lang": String(lang.prefix(2))])
```

Feed it `text`, get back a two-letter code: `ko`, `ja`, `zh`, `en`, or `un` (from `"und"`) when nothing is recognised. Empty input is not rejected — it is passed to `dominantLanguage(for: "")`, whose result falls back to `"und"`.

## 5. `translate`: Apple's Translation framework, one busy guard

The method takes `text`, `source` and `target`:

- **Missing argument** → `"Missing language"` (one message covers all three).
- **`source == target`** → resolves `["text": text]` with no UI.
- Otherwise it hops to `DispatchQueue.main` and checks one thing first:

```swift
guard let vc = self.bridge?.viewController, vc.presentedViewController == nil else { call.reject("Busy"); return }
```

While anything is presented over the web view, translation is rejected immediately with `"Busy"` instead of stacking another presentation.

The translation itself is SwiftUI inside UIKit:

```swift
let view = ProgressView().translationTask(source: Locale.Language(identifier: source),
                                          target: Locale.Language(identifier: target)) { session in
    do {
        let result = try await session.translate(text)
        await MainActor.run { vc.dismiss(animated: false) { call.resolve(["text": result.targetText]) } }
    } catch {
        await MainActor.run { vc.dismiss(animated: false) { call.reject(error.localizedDescription) } }
    }
}
let host = UIHostingController(rootView: view)
host.modalPresentationStyle = .overFullScreen
host.view.backgroundColor = .clear
vc.present(host, animated: false)
```

Counted in the file: one `ProgressView`, one `translationTask`, one `UIHostingController`, two `dismiss(animated: false)` calls (success and failure), and `modalPresentationStyle = .overFullScreen` with a clear background. The progress overlay is invisible; the system's translation UI does the visible work. The `source` and `target` codes are whatever the JS layer passes — the Swift side only wraps them in `Locale.Language(identifier:)`.

## 6. What `Info.plist` asks for

21 top-level keys. Two are privacy usage descriptions, both in Korean:

| Key | String |
|---|---|
| `NSCameraUsageDescription` | `번역할 글자를 촬영합니다.` ("Photographs the text to translate.") |
| `NSPhotoLibraryUsageDescription` | `글자를 인식할 사진을 선택합니다.` ("Selects the photo whose text will be recognised.") |

The rest that matters:

- `GADApplicationIdentifier` = `ca-app-pub-7200030200292009~2526562035`
- `CFBundleDevelopmentRegion` = `en`, `CFBundleDisplayName` = `포토리드`
- iPhone orientations: portrait, landscape left, landscape right (no upside-down); iPad: all four
- `UIRequiredDeviceCapabilities` = `armv7`

No location, microphone, contacts, tracking or notification key appears.

## 7. The Capacitor shell around it

`capacitor.config.json` (232 bytes):

```json
{"appId": "io.cho.photo-read", "appName": "포토리드", "webDir": "dist",
 "packageClassList": ["AdMobPlugin", "TextToSpeechPlugin", "AppPlugin",
   "CAPCameraPlugin", "HapticsPlugin", "KeyboardPlugin", "StatusBarPlugin"]}
```

`Package.swift` declares `swift-tools-version: 5.9`, `.iOS(.v15)`, Capacitor pinned `exact: "8.5.3"`, and seven local packages — AdMob, Text-to-Speech, App, Camera, Haptics, Keyboard, StatusBar. That is the full plugin list: OCR and translation are not third-party packages, they are the 104-line `OcrTranslate` class; text-to-speech is the community plugin.

`index.html` loads three assets up front:

| Script | Role |
|---|---|
| `/assets/index-CEKrzWFB.js` | module entry |
| `/assets/polyfills-legacy-Dilw2CUN.js` | legacy polyfills (`nomodule`) |
| `/assets/index-legacy-q53s8eIa.js` | legacy entry, loaded by `System.import` when `import.meta.resolve` is missing |

The page title is still the Capacitor default `Ionic App`, and `config.xml` is a 5-line Cordova stub with `<access origin="*" />`.

## 8. What the bridge tells you about the app

- **All four recognition languages are handled by one Vision request** with `automaticallyDetectsLanguage = true`; the four-field result object is a contract with the JS layer, not four OCR runs.
- **The only network-dependent step is translation**: it hands text to Apple's Translation framework. OCR and the language ID run with Vision and NaturalLanguage on-device.
- **Concurrency is one boolean in disguise**: `presentedViewController == nil` is the whole lock; a second tap while the translation sheet is up gets `"Busy"`.
- **Two permissions, in Korean only**, matching a 4-language UI whose default development region is `en`.
- **Version floor is iOS 15.0 in `Package.swift`**, although `Translation.translationTask` is a newer framework API — the folder is a source snapshot, so what App Store review allows is a separate question.

The 104 lines are small enough to read in one sitting, and that is the point: a four-language photo translator's native side is one Vision call, one recognizer call and one SwiftUI `translationTask` behind three promise methods.
