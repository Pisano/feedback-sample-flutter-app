# Release Notes — feedback-sample-flutter-app

## v1.0.2

Sample app on **feedback_flutter_sdk 1.0.2**. No app code changes.

- Android: native `co.pisano:feedback` **2.0.4** (was 2.0.2).
  - From 2.0.4: `init()` sends its request when the app comes to the foreground; `healthCheck()` no longer uses up a turn of the display rate; `clear()` before `init()` no longer turns off the display rate and display once until a restart.
  - From 2.0.3, in bottom sheet surveys: the first taps work while the keyboard is open, the sheet returns to half height after the keyboard closes, and it can be dragged while the keyboard is open. Material Components is 1.12.0; `compileSdk` must be 34 or higher.
- iOS: native Pisano **2.0.2**. `healthCheck()` is `false` when display once blocks the survey, as on Android.

## v1.0.1

Sample app on **feedback_flutter_sdk 1.0.1**. No app code changes.

- Android: native `co.pisano:feedback` **2.0.2**, brought by the plugin; the app no longer adds its own dependency. Links that leave the survey open in a Custom Tab; in a bottom sheet the text field stays above the keyboard.
- iOS: native Pisano **2.0.1**: links that leave the survey open in an in-app browser. With CocoaPods, `ios/Podfile` takes it from the pisano-ios git tag (the CocoaPods Trunk is read-only and stops at 2.0.0); with Swift Package Manager the plugin resolves it.

## v1.0.0 — 2026-11-23

Sample app on **feedback_flutter_sdk 1.0.0** (native Pisano 2.0).

- `init()` completes with a `bool`; the app shows an error when it is `false`.
- `track()` completes with a `bool`; the status line shows whether the event was sent.
- The customer is a `PisanoCustomer`.
- Survey events (`events` stream) are shown on the form screen, for the last `show()`.
- **Clear** calls `init()` again, since `clear()` makes the SDK forget the boot settings.
- New **Dismiss on drag** switch for the bottom sheet.
- New **Request timeout** picker (`setRequestTimeout`, default 30 s).
- iOS 15 minimum; `Pisano` 2.0.0 comes from CocoaPods trunk (no git pin in the Podfile).


## v0.0.18

### Overview

Sample app aligned with **feedback_flutter_sdk 0.0.18**. Native pin bump only — no Dart API changes.

### Native SDK pins

| Platform | Native SDK |
|----------|------------|
| Android | `co.pisano:feedback` **1.3.33** |
| iOS | `Pisano` pod **1.0.21** |

### What's included (via native SDKs)

- **WebView zoom control** — configurable per channel from Pisano panel (`disable_zoom`)
- **Keyboard and scrolling** — improved bottom sheet behaviour on Android and iOS
- **Bottom sheet display** — scrim/overlay fixes on Android; drag-to-dismiss from previous release preserved

### Migration

1. Update git ref in `pubspec.yaml`: `ref: 0.0.18`
2. Run `flutter pub get`
3. iOS: `cd ios && pod install --repo-update`

No breaking changes. Existing `init()` / `show()` calls work unchanged.

---

## v0.0.17

- **`code` required in `init()`** — pass survey/channel code from Pisano panel
- **`flowId` removed from `show()`** — use optional `code` parameter instead
- Native pins: Android **1.3.28**, iOS **1.0.17**
