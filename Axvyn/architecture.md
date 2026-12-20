# Axvyn Architecture

## Architecture overview

Axvyn is a native Android application built with Kotlin and Jetpack Compose Material 3. Its tools process local files on the device; the documented design has no backend, account system, upload service, analytics or advertising.

## Application and UI layers

- `AxvynApplication` provides the application entry point.
- `MainActivity` hosts the Compose UI.
- Navigation routes connect the home tool catalog, settings and individual tool screens.
- Shared composables provide scaffolds, tool cards and reusable screen sections.
- Each feature follows a Screen → ViewModel → State separation. Screen composables render state and forward user actions; processing logic is kept out of UI code.

## Feature modules

The documented source tree separates features into packages for:
- Word to PDF
- Image compressor
- Image converter (including image-to-PDF and WebP/AVIF-to-PNG flows)
- PDF to images
- Audio to MP3

The home screen exposes the broader catalog, including PowerPoint to PDF, Excel to PDF, PDF compression and PDF merge.

## File access and temporary storage

Axvyn uses Android's Storage Access Framework:
- `ACTION_OPEN_DOCUMENT` lets the user select source files.
- `ACTION_CREATE_DOCUMENT` lets the user choose where converted files are saved.
- Temporary processing data is kept in the app-private cache and is managed by core storage helpers.

This avoids requiring broad filesystem access and keeps file selection under user control.

## Processing and native components

- PDF merge uses PdfBox-Android.
- PDF rendering/compression and office-document conversion use on-device processing paths described in the source README.
- Audio decoding uses Android `MediaExtractor` and `MediaCodec`.
- MP3 encoding uses vendored LAME 3.100 through a separate native shared library built using Android NDK and CMake.
- The project documentation states that FFmpeg is not bundled and LAME's mpglib decoder is not compiled.

## Theme and preferences

Light and dark Material 3 themes follow system appearance by default, with a device-local preference allowing the user to override the theme in Settings.

## Privacy and network boundary

The documented Android design deliberately omits the INTERNET permission. No conversion requires a remote API or upload. Files are handled locally, and source-file selection/output is mediated by Android document APIs.

## Build and release

The project uses Gradle, Android Gradle Plugin, Kotlin Compose compiler plugin, Java 17 bytecode, Android SDK 37 and NDK 27.2.12479018 with CMake 3.22.1.

The repository's December 19, 2026 release notes document:
- Application ID `com.axvyn.app`
- Version 1.0.0 (versionCode 1)
- Signed production APK and AAB builds
- APK signature verification and matching certificate fingerprint
- AAB signature and bundle manifest verification

Release signing credentials are supplied through environment variables. Keystore files and passwords must remain outside the public portfolio.

## Known processing limitations

The implementation documentation describes office file conversion as best-effort rather than pixel-perfect. PDF compression re-renders pages as images and can reduce text selection/vector sharpness. Legacy DOC, PPT and XLS formats are not supported by the listed tools.
