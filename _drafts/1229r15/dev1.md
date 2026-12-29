# 44 lines of AppDelegate, 24 of SceneDelegate, two Korean usage strings: Simple Mirror's iOS shell

Simple Mirror (심플 거울, `io.cho.simplemirror`) is a free Android mirror app whose iOS release project sits in `ios-work/iPhone-Releases/Mirror`. An earlier post on this blog measured its web bundle: a 1.2 MB iOS JavaScript layer with four camera constraint attempts and a CSS brightness filter. This post stays out of the web layer and reads the **native shell** — the Xcode project, Swift files, plists and asset catalogs that wrap that bundle.

Nothing here comes from a staging build or from a running app. The numbers are file sizes, line counts, plist keys, SHA-256 prefixes and string constants read from the release folder on 2026-12-29 with a small Python script (`dev1_measure.py`).

Short version:

- **32 files in the release folder.** 12 are web assets under `public/` (1,306,239 bytes). The other **20 shell files total 1,418,637 bytes**, and 1,391,857 of those are images: one 1024×1024 app icon (1,268,038 bytes) and three byte-identical splash PNGs (41,273 bytes each, same SHA-256).
- **The remaining 16 text files hold 26,780 bytes.** `AppDelegate.swift` is 44 lines (2,504 bytes), `SceneDelegate.swift` 24 lines (899 bytes), `Info.plist` 76 lines (2,525 bytes) with **21 top-level keys**.
- **Exactly two usage descriptions**, both in Korean: camera ("전면 카메라로 실시간 거울 화면을 표시합니다.") and photo-library add ("촬영한 사진을 사진 보관함에 저장합니다."). No location, microphone or tracking key.
- **The AppDelegate does almost nothing:** seven `func` declarations, 27 non-empty non-comment lines, eight comment lines; every lifecycle body is empty and the only real work is handing the scene to `SceneDelegate`.
- **The SceneDelegate** sets `CAPBridgeViewController()` as the window's root and forwards three scene callbacks to `SceneDelegateProxy.shared`.
- **Deployment target iOS 15.0, Swift 5.0**, version `1.0` (build `1`), device family `"1,2"` (iPhone and iPad). Release signing is Manual, team `PHZX4GW4C2`, identity `Apple Distribution`, profile `Mirror Store`.
- **Three npm dependencies and three Swift packages:** `@capacitor/core` 8.6.2, `@capacitor-community/admob` 8.4.2, `@capacitor/app` 8.1.2; `CapApp-SPM` pins `capacitor-swift-pm` at exact `8.6.2` and adds the other two from local `node_modules` paths.
- **`capacitor.config.json` (289 bytes)** lists exactly two plugins in `packageClassList`: `AdMobPlugin`, `AppPlugin`.

## 1. What is in the release folder

| File (under `ios-work/iPhone-Releases/Mirror/`) | Lines | Bytes | SHA-256 (16) |
|---|---:|---:|---|
| `package.json` | 1 | 129 | `8e17fe3f57238260` |
| `ios/App/App.xcodeproj/project.pbxproj` | 380 | 15,057 | `4d588dfb09229578` |
| `ios/App/App.xcodeproj/.../IDEWorkspaceChecks.plist` | 8 | 238 | `dfa0f9bb85b95ccb` |
| `ios/App/App/AppDelegate.swift` | 44 | 2,504 | `481e2ad8672b14ac` |
| `ios/App/App/SceneDelegate.swift` | 24 | 899 | `738b9b96bb71d34d` |
| `ios/App/App/Info.plist` | 76 | 2,525 | `4a0d9391151ef477` |
| `ios/App/App/config.xml` | 5 | 185 | `e9dcda493e663c5c` |
| `ios/App/App/capacitor.config.json` | 1 | 289 | `2906e19011061c6a` |
| `ios/App/App/Base.lproj/Main.storyboard` | 19 | 1,019 | `7b7dc7acc67134bf` |
| `ios/App/App/Base.lproj/LaunchScreen.storyboard` | 32 | 1,994 | `87a42e842164d75f` |
| `ios/App/App/Assets.xcassets/Contents.json` | 6 | 62 | `972ec1fd42325872` |
| `ios/App/App/Assets.xcassets/AppIcon.appiconset/Contents.json` | 14 | 220 | `0a7bf9622f596d4d` |
| `ios/App/App/Assets.xcassets/AppIcon.appiconset/Store-1024.png` | — | 1,268,038 | `86d8ad579c6a5258` |
| `ios/App/App/Assets.xcassets/Splash.imageset/Contents.json` | 22 | 403 | `041481917eb24953` |
| `ios/App/App/Assets.xcassets/Splash.imageset/splash-2732x2732{,-1,-2}.png` | — | 41,273 ×3 | `1b5002b74a5500e6` (all three) |
| `ios/App/CapApp-SPM/Package.swift` | 29 | 1,061 | `b48dafc80123e53c` |
| `ios/App/CapApp-SPM/Sources/CapApp-SPM/CapApp-SPM.swift` | 1 | 33 | `70bf9dafddc35e38` |
| `ios/App/CapApp-SPM/README.md` | 5 | 162 | `42c535861f4a866e` |

The web layer is 12 files worth 1,306,239 bytes (`public/index.html` 989 bytes plus 11 files under `public/assets`: one 1,201,089-byte main JS, one 52,033-byte CSS, seven lazy chunks and two web fallbacks). It was covered in the earlier web-bundle post and is not repeated here.

## 2. AppDelegate: 44 lines, seven functions, empty bodies

`AppDelegate.swift` imports `UIKit` and `Capacitor`, is marked `@UIApplicationMain`, and declares the usual `UIResponder, UIApplicationDelegate` pair. Its seven functions:

- `application(_:didFinishLaunchingWithOptions:)` — returns `true`
- `applicationWillResignActive(_:)`
- `applicationDidEnterBackground(_:)`
- `applicationWillEnterForeground(_:)`
- `applicationDidBecomeActive(_:)`
- `applicationWillTerminate(_:)`
- `application(_:configurationForConnecting:options:)`

The middle five are empty stubs; together with the boilerplate comments above them they account for most of the file. The last one is the only statement of consequence:

```swift
let config = UISceneConfiguration(name: "Default Configuration",
                                  sessionRole: connectingSceneSession.role)
config.delegateClass = SceneDelegate.self
return config
```

Counted by lines: 44 total, 27 non-empty non-comment lines, 8 comment lines.

## 3. SceneDelegate: 24 lines, the Capacitor bridge as root

`SceneDelegate.swift` has three functions and 18 non-empty lines. On `willConnectTo` it builds a `UIWindow(windowScene:)`, assigns `CAPBridgeViewController()` as `rootViewController`, calls `makeKeyAndVisible()`, and then forwards the event to `SceneDelegateProxy.shared.scene(...)`. The other two functions, `openURLContexts` and `continue userActivity`, forward the same way. That proxy line is what lets Capacitor's plugins see scene callbacks without the app writing its own plugin code in Swift.

## 4. Info.plist: 21 keys, two usage strings, one ad unit

Top-level keys in parse order:

`CAPACITOR_DEBUG`, `CFBundleDevelopmentRegion` (`en`), `CFBundleDisplayName` (`심플 거울`), `CFBundleExecutable`, `CFBundleIdentifier`, `CFBundleInfoDictionaryVersion` (`6.0`), `CFBundleName`, `CFBundlePackageType` (`APPL`), `CFBundleShortVersionString`, `CFBundleVersion`, `GADApplicationIdentifier`, `LSRequiresIPhoneOS`, `NSCameraUsageDescription`, `NSPhotoLibraryAddUsageDescription`, `UIApplicationSceneManifest`, `UILaunchStoryboardName` (`LaunchScreen`), `UIMainStoryboardFile` (`Main`), `UIRequiredDeviceCapabilities` (`armv7`), `UISupportedInterfaceOrientations`, `UISupportedInterfaceOrientations~ipad`, `UIViewControllerBasedStatusBarAppearance`.

- **Usage descriptions:** two only, both Korean. Camera: `전면 카메라로 실시간 거울 화면을 표시합니다.` Photo library add: `촬영한 사진을 사진 보관함에 저장합니다.`
- **AdMob app id:** `ca-app-pub-7200030200292009~4517942732`.
- **Orientation:** iPhone allows Portrait, LandscapeLeft, LandscapeRight (3); iPad allows those plus PortraitUpsideDown (4).
- **Scene manifest:** `UIApplicationSceneManifest` names delegate `$(PRODUCT_MODULE_NAME).SceneDelegate` and storyboard `Main`.
- **Not present:** any usage key for microphone, location, tracking, contacts, Bluetooth or notifications.

## 5. The Xcode project settings that matter

`project.pbxproj` is 380 lines and has four `XCBuildConfiguration` blocks (project and target, each Debug and Release). The values that repeat across them:

| Setting | Value |
|---|---|
| `IPHONEOS_DEPLOYMENT_TARGET` | `15.0` |
| `SWIFT_VERSION` | `5.0` |
| `MARKETING_VERSION` | `1.0` |
| `CURRENT_PROJECT_VERSION` | `1` |
| `PRODUCT_BUNDLE_IDENTIFIER` | `io.cho.simplemirror` |
| `TARGETED_DEVICE_FAMILY` | `"1,2"` |
| `ASSETCATALOG_COMPILER_APPICON_NAME` | `AppIcon` |
| `INFOPLIST_FILE` | `App/Info.plist` |
| `SDKROOT` | `iphoneos` |

Signing differs between configurations: Debug uses `CODE_SIGN_STYLE = Automatic` with `CODE_SIGN_IDENTITY = "iPhone Developer"`; Release uses `CODE_SIGN_STYLE = Manual`, `DEVELOPMENT_TEAM = PHZX4GW4C2`, `CODE_SIGN_IDENTITY = "Apple Distribution"`, `PROVISIONING_PROFILE_SPECIFIER = "Mirror Store"`.

## 6. How the shell is wired to Capacitor

- **`package.json`** (129 bytes, one line): `{"private": true, "dependencies": {"@capacitor-community/admob": "8.4.2", "@capacitor/app": "8.1.2", "@capacitor/core": "8.6.2"}}`.
- **`capacitor.config.json`** (289 bytes): `appId` `io.cho.simplemirror`, `appName` `심플 거울`, `webDir` `dist`, `backgroundColor` `#000000`; an `android` block repeats `#000000` and sets `webContentsDebuggingEnabled: false`; `server.androidScheme: https`; `packageClassList: ["AdMobPlugin", "AppPlugin"]`.
- **`ios/App/CapApp-SPM/Package.swift`** (29 lines): `swift-tools-version: 5.9`, platform `.iOS(.v15)`, three packages — `capacitor-swift-pm` at exact `8.6.2` from GitHub, `CapacitorCommunityAdmob` and `CapacitorApp` from `../../../node_modules/...` local paths — and four target products: `Capacitor`, `Cordova`, `CapacitorCommunityAdmob`, `CapacitorApp`.
- **`CapApp-SPM.swift`** is one line: `public let isCapacitorApp = true`.
- **`config.xml`** (185 bytes) is the old Cordova-style stub: widget `version="1.0.0"` and a single `<access origin="*" />`; no plugin or preference entries.
- **`Main.storyboard`** (19 lines) has one scene whose view controller has `customClass="CAPBridgeViewController"` and `customModule="Capacitor"`. **`LaunchScreen.storyboard`** (32 lines) is an image view — the three splash PNGs in `Splash.imageset` are identical 2732×2732 files with the same SHA-256. The app icon catalog has a single universal 1024×1024 iOS entry, `Store-1024.png`.

## 7. What this read establishes, and what it does not

It establishes that the iOS shell of Simple Mirror is the stock Capacitor 8 scene/bridge layout with no custom Swift plugin of its own: two plugins come from npm (`@capacitor-community/admob`, `@capacitor/app`), the plist declares only camera and photo-add permissions, and the release signing is pinned to one team and one named profile. It does not establish what the JavaScript layer does with the camera or the banner — that is in the web bundle measured earlier — and nothing here was executed on a device.

### How this was measured

`dev1_measure.py` walked the release folder, counted bytes and lines, hashed every file, parsed `Info.plist` with Python's `plistlib` (21 top-level keys), read `capacitor.config.json` and `package.json` as JSON, and pulled the Xcode settings out of `project.pbxproj` with regular expressions. Line counts are LF counts plus a final unterminated line; the three one-line JSON files therefore show 1 line in the table. The numbers are from a static file read only.
