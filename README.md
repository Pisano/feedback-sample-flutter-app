# Pisano Feedback Flutter SDK — Sample App (git dependency)

Standalone Flutter sample app that uses `feedback_flutter_sdk` via a **remote git dependency** (NOT a local path).

**SDK version in this sample:** `feedback_flutter_sdk` **1.0.0** (native Pisano 2.0: Android `co.pisano:feedback` **2.0.1**, iOS Pisano **2.0.1**, iOS 15+)

iOS gets Pisano 2.0.1 either way: with Swift Package Manager (the Flutter default) the plugin resolves the newest 2.0.x; with CocoaPods, `ios/Podfile` takes 2.0.1 from the pisano-ios git tag, because the CocoaPods Trunk is read-only since December 2, 2026 and stops at 2.0.0. The Podfile adds that pod only in CocoaPods mode: with Swift Package Manager on it would embed the framework twice.

Android: plugin 1.0.0 asks for `co.pisano:feedback` 2.0.0, so `android/app/build.gradle.kts` adds `implementation("co.pisano:feedback:2.0.1")`; Gradle takes the higher version.

> This repository is a **sample app repo**. The **SDK source code is not in this repo**.

This README is intentionally modeled after:
- Flutter SDK README: [Pisano `feedback-flutter-sdk` README](https://github.com/Pisano/feedback-flutter-sdk/blob/main/README.md)
- iOS sample README style: [Pisano `feedback-sample-ios-app` README](https://github.com/Pisano/feedback-sample-ios-app/blob/main/README.md)

## 📋 Table of Contents

- [Features](#-features)
- [Requirements](#-requirements)
- [Installation (remote)](#-installation-remote)
- [Run (Android / iOS)](#-run-android--ios)
- [Local credentials (do not commit)](#-credentials--urls-local-only)
- [Quick Start (API examples)](#-quick-start-api-examples)
- [API Reference](#-api-reference)
  - [`FeedbackFlutterSdk`](#feedbackfluttersdk)
  - [`ViewMode`](#viewmode)
  - [`FeedbackCallback`](#feedbackcallback)
- [Frequently Asked Questions](#-frequently-asked-questions)
- [Troubleshooting](#-troubleshooting)
- [Smoke tests](#-smoke-tests)
- [Screenshots](#-screenshots)

## ✨ Features

- ✅ **Feedback widget (web-based UI)**: rendered via the native SDKs
- ✅ **One Flutter API**: same Dart calls for Android + iOS (`init`, `show`, `track`, `clear`)
- ✅ **View modes**: full screen and bottom sheet
- ✅ **Customer + payload**: pass customer attributes and transactional payload
- ✅ **Multi-language**: provide `language`
- ✅ **Custom title**: provide `title` + `titleFontSize`

## 📱 Requirements

- Flutter installed (`flutter --version`)
- For iOS runs: Xcode + CocoaPods

## 📦 Installation (remote)

This app consumes the SDK via git dependency in `pubspec.yaml`:

```yaml
dependencies:
  feedback_flutter_sdk:
    git:
      url: https://github.com/Pisano/feedback-flutter-sdk.git
      ref: 1.0.0
```

Then:

```bash
flutter pub get
```

## 🔑 Credentials / URLs (local-only)

This repo does **not** commit real credentials. Provide them via `--dart-define-from-file` (recommended).

### Option A) `--dart-define-from-file` (recommended)

1) Copy `pisano_defines.json.example` → `pisano_defines.json` and fill your values.
2) Run:

```bash
flutter run -d <device_id> --dart-define-from-file=pisano_defines.json
```

`pisano_defines.json` is ignored by git via `.gitignore`.

### Note about running from Xcode (iOS)

When you press **Run** in Xcode, `--dart-define-from-file` is not applied automatically.
For local testing with keys, prefer running from the Flutter CLI:

```bash
flutter run -d <device_id> --dart-define-from-file=pisano_defines.json
```

(`pisano_defines.json` stays local and is ignored by git.)

#### Config keys

- `PISANO_APP_ID`
- `PISANO_ACCESS_KEY`
- `PISANO_CODE` (survey/channel code from Pisano panel; required for init)
- `PISANO_API_URL`
- `PISANO_FEEDBACK_URL`
- `PISANO_EVENT_URL` (optional; keep empty to disable)
- `PISANO_LANGUAGE` (e.g. `tr`, `en`)
- `PISANO_DEBUG_LOGGING` (`true` / `false`)

### Option B) `--dart-define`

```bash
flutter run -d <device_id> \
  --dart-define=PISANO_APP_ID=YOUR_APP_ID \
  --dart-define=PISANO_ACCESS_KEY=YOUR_ACCESS_KEY \
  --dart-define=PISANO_CODE=YOUR_CODE \
  --dart-define=PISANO_API_URL=YOUR_API_URL \
  --dart-define=PISANO_FEEDBACK_URL=YOUR_FEEDBACK_URL \
  --dart-define=PISANO_EVENT_URL= \
  --dart-define=PISANO_LANGUAGE=tr \
  --dart-define=PISANO_DEBUG_LOGGING=false
```

## 🚀 Run (Android / iOS)

### Android

```bash
flutter run -d <android_device_id> --dart-define-from-file=pisano_defines.json
```

### iOS (Simulator)

```bash
flutter run -d <ios_simulator_id> --dart-define-from-file=pisano_defines.json
```

### iOS (Device)

If your iPhone does not show up as available, ensure:
- Device is **unlocked**
- Connected via **USB**
- **Developer Mode** enabled on device
- “Trust this computer” accepted

## 🚀 Quick Start (API examples)

These examples show the **exact SDK functions** (`init`, `show`, `track`, `clear`) and the most common parameters.

### 1) Import

```dart
import 'package:feedback_flutter_sdk/feedback_flutter_sdk.dart';
```

### 2) Initialize (Boot)

Call once at app startup (or before the first `show()` / `track()`):

```dart
final feedbackSdk = FeedbackFlutterSdk();

final booted = await feedbackSdk.init(
  '<applicationId>',
  '<accessKey>',
  '<apiUrl>',
  '<feedbackUrl>',
  null, // eventUrl (optional)
  debugLogging: false,
  code: '<surveyOrChannelCode>', // required; from Pisano panel
);
// booted == false: wrong credentials or URL, or no connection.
```

In this sample, these values come from `--dart-define*` via `lib/pisano_config.dart`.

### 3) Show widget

- **`code` in `show()` is optional.**  
  - If you **pass** `code`, the SDK shows the survey for that code.  
  - If you **omit** it, the SDK uses the **boot code** from `init()` (default survey).
- Example without `code` (uses boot survey):

```dart
final callback = await feedbackSdk.show(
  viewMode: ViewMode.bottomSheetMode,
  title: 'We Value Your Feedback',
  titleFontSize: 20,
  language: 'tr',
  customer: const PisanoCustomer(
    externalId: 'CRM-12345',
    phoneNumber: '+905001112233',
  ),
  payload: {'source': 'app', 'screen': 'home'},
);
print('show callback: $callback');
```

- To show a **different** survey than the boot one, pass `code: 'OTHER_SURVEY_CODE'` in `show()`.

### 4) Track event

```dart
final sent = await feedbackSdk.track(
  'view_promo',
  language: 'tr',
  customer: const PisanoCustomer(externalId: 'CRM-12345'),
  payload: {'campaign': 'winter'},
);

print('track sent: $sent'); // true when the server accepted the event
```

### 5) Clear

```dart
await feedbackSdk.clear(); // on logout / user switch
```

`clear()` closes an open survey and the native SDKs forget the boot settings: call `init()` again for the next user (until then `show()` completes `none`).

## 📚 API Reference

### `FeedbackFlutterSdk`

- **`Future<bool> init(applicationId, accessKey, apiUrl, feedbackUrl, eventUrl, {debugLogging, required code})`**
  - Must be called before `show` / `track`; completes with `true` when the SDK booted
  - `eventUrl` is optional (use `null` / empty in config to disable)
  - `code` is required (survey/channel code from Pisano panel)
- **`Future<FeedbackCallback> show({viewMode, title, titleFontSize, code, language, customer, payload, dismissOnDrag})`**
  - **`code` (optional):** If you pass it, the SDK shows the survey for that code. If you omit it, the SDK uses the **boot code** from `init()` (default survey).
- **`Future<bool> track(event, {language, customer, payload})`** — `true` when the server accepted the event
- **`Future<bool> healthCheck({code, language, customer, payload})`** — whether `show()` would open a survey now
- **`Stream<PisanoEvent> events`** — `opened`, `feedbackSubmitted`, `redirectedToStore`, `closed` (with `closeReason`)
- **`Future<void> setRequestTimeout(Duration)`** — network timeout of every request (default 30 s)
- **`Future<void> setAutomaticStoreReview(bool)`**
- **`Future<void> clear()`**

### `ViewMode`

- **`ViewMode.defaultMode`**: full screen
- **`ViewMode.bottomSheetMode`**: bottom sheet

### `FeedbackCallback`

The result of `show()`, reported once:

- `sendFeedback`, `closed`, `none`
- `displayOnce`, `preventMultipleFeedback`, `channelQuotaExceeded`, `channelPassive`, `displayRateLimited`

How the widget closed (close button, drag, outside tap…) is the `closed` event's `closeReason`, not a result. A second `show()` while a survey is open completes `none`.

## 🧠 How the SDK is used in this app

### Initialization (Boot)

The app calls `FeedbackFlutterSdk.init(...)` once at startup from `initState()` in `lib/main.dart`.

- If `PisanoConfig` is still using placeholders, the sample intentionally **skips init** and shows an “not set” banner.
- If init succeeds, you should see a log similar to: `Pisano init completed`.

Config is read from `--dart-define` via `lib/pisano_config.dart`.

### Showing the widget

The “Get Feedback” button calls `feedbackSdk.show(...)` with:
- `viewMode`
- optional `title` + `titleFontSize`
- optional **`code`**: if you pass it, the system shows the survey for that code; if you omit it, the system uses the **boot code** from `init()` (default survey).
- optional `language`
- `customer` map
- `payload` map
- `dismissOnDrag` (bottom sheet only): the **Dismiss on drag** switch

### Tracking

The “Track” button calls `feedbackSdk.track('view_promo', ...)`.

### Clearing

The “Clear” button calls `feedbackSdk.clear()`, then `init()` again: `clear()` makes the native SDKs forget the boot settings, so without a new `init()` the next `show()` completes `none`. The status line shows the result of that `init()`.

## ✅ “Remote connected” checklist

After running with real credentials:

- You see `Pisano init completed` in logs
- “SDK not initialized” banner disappears
- Tapping **Get Feedback** opens the widget (or returns a meaningful callback)
- Tapping **Track** returns a non-error callback

If init fails, the error is displayed in-app; re-run the app after changing `--dart-define*` values (hot restart is not enough).

## ⚙️ Platform notes

### Android network permission (important for Release builds)

Your app must declare `android.permission.INTERNET` in the **main** manifest so it’s present in release builds:

- `android/app/src/main/AndroidManifest.xml`

### iOS ATS / HTTPS

Prefer **HTTPS** URLs for `PISANO_API_URL` / `PISANO_FEEDBACK_URL` / `PISANO_EVENT_URL`.
If you must use HTTP, you’ll need an ATS exception in `ios/Runner/Info.plist`.

### iOS permissions (only if your flows use attachments)

If your flows use camera / photo library attachments, add these to `ios/Runner/Info.plist`:

- `NSCameraUsageDescription`
- `NSPhotoLibraryUsageDescription`
- `NSPhotoLibraryAddUsageDescription`

## ❓ Troubleshooting

### “PisanoConfig is not set …”

- Run with `--dart-define-from-file=pisano_defines.json`
- Confirm the file is next to `pubspec.yaml`
- Stop and re-run `flutter run` (hot restart is not enough for new `--dart-define` values)

### “SDK not initialized yet”

- Ensure init succeeded (see checklist above)
- Ensure credentials/URLs are correct and not empty

### iOS CocoaPods

If iOS build fails due to pods (or after upgrading to SDK 1.0.0, which needs iOS 15 and Pisano 2.0):

```bash
cd ios
pod repo update && LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8 pod install
cd ..
```

If your terminal locale is not UTF-8, CocoaPods can fail with encoding errors. The command above forces UTF-8 for the install.

## ❓ Frequently Asked Questions

### When should I call `init`?

Call `await feedbackSdk.init(...)` once at app startup (or before the first `show()` / `track()`).

### Why doesn’t it work when I press Run in Xcode?

Xcode “Run” does not automatically apply `--dart-define-from-file`. For local testing with credentials, prefer running via Flutter CLI (see “Credentials / URLs”).

### Is there a `healthCheck()` API?

Yes, since 1.0.0: `await feedbackSdk.healthCheck()` tells whether `show()` would open a survey right now, without showing anything.

## ✅ Smoke tests

From repo root:

```bash
flutter analyze
flutter test

flutter build apk --release
flutter build ios --no-codesign
```

## 📷 Screenshots

iOS              |  Android
:-------------------------:|:-------------------------:
![iOS screenshot](ss/screenshot_ios.png)  |  ![Android screenshot](ss/screenshot_android.png)

