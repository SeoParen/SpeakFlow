# SpeakFlow 0.1.0
Native Android starter (Java, Android SDK 35, min 26). Local script CRUD, scrolling, speed, font size, mirror, Russian/English based on device locale. No network permissions.

## Build
Upload all files including .github to a GitHub repository. Open Actions → Build Android APK → Run workflow. Download SpeakFlow-debug artifact after a successful run. Alternatively use JDK 17, Android SDK 35 and Gradle 8.9: `gradle assembleDebug`.

Not compiled or device-tested in the current environment. Camera, overlay, voice tracking, branding assets, release signing and full-screen immersive mode are not implemented. Java/platform widgets chosen to minimize dependencies for the initial build.

## v0.2.0
Adds floating overlay (permission required), immersive reader, persistent speed/font/mirror settings, and external camera video capture. Integrated CameraX recording is not implemented. Overlay may be blocked by some camera apps. Build and device tests are pending; special-use foreground service requires Play policy review.

## v0.3.0
CameraX embedded preview and HD recording, optional microphone audio, countdown, camera switching, independent scrolling text overlay, TXT import (UTF-8, max 1 MB), local video history and vector launcher icon. Camera permissions required. Video aspect ratio selection, full theme/navigation redesign and persistent studio-specific settings are not implemented. Build and device tests pending; use GitHub Actions workflow.

## v0.4.0
Studio settings dialog, persistent speed/font/opacity/color/mirror/position/timer/quality, requested HD/FHD/UHD with CameraX fallback, media play/pause and space key handling, video sharing, refreshed home cards. Actual Bluetooth routing and camera quality require device testing. No aspect-ratio export, light theme or voice tracking yet. APK not built.
