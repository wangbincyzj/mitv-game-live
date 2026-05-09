# MiTvGameLive

Minimal Android TV WebView shell for validating whether a third-party live-stream site is usable on TV.

## What is included

- Android TV launcher manifest entries
- A single full-screen `WebView` activity
- Back navigation wired to `WebView` history
- Basic loading/error UI
- Configurable default URL through `app/src/main/res/values/strings.xml`

## Before running

1. Open the project in Android Studio.
2. Install an Android TV system image or connect a TV device.
3. Change `default_webview_url` in `app/src/main/res/values/strings.xml` to the target site.
4. Build and run the `app` module.

## Notes

- This is a validation scaffold, not a production-ready browser shell.
- The environment used for this initialization did not include Java or Gradle, so the project structure was scaffolded manually and not compiled locally.

