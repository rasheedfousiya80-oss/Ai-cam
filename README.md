# FrameGuide

A privacy-first camera composition helper inspired by the supplied landing-page screenshot. It is an original implementation and is not affiliated with or a copy of the Framed app.

## HTML version
Open `app/src/main/assets/index.html` in a modern browser over HTTPS (camera access is blocked by many browsers for ordinary `file://` pages). The page supports camera preview, front/rear switching, composition overlays, opacity, and photo capture.

## Android APK
This is an Android Studio project. Open this folder in Android Studio and build **app > assembleDebug**, or push the folder to a GitHub repository and run **Actions > Build FrameGuide APK**. The workflow uploads `app-debug.apk` as an artifact.

The Android app wraps the same HTML interface in a WebView, requests camera permission, and saves captured photos to `Pictures/FrameGuide`.

## Build requirements
Android SDK Platform 35, Build Tools 35.0.0, JDK 17, Gradle 8.9.
