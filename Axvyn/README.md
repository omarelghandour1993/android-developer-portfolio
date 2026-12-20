# Axvyn — Offline Android File Tools

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Native-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-Material_3-4285F4)

## Overview

**Axvyn is a native Android utility application for working with documents, PDFs, images and audio files directly on the phone.** Its conversion and compression tools are designed to work offline: processing happens on-device, with no account, backend, file upload, analytics or advertising service.

The app is built with Kotlin and Jetpack Compose using Material 3. Files are selected and saved through Android's Storage Access Framework, while temporary processing files remain in the app-private cache.

## Implemented tools

Axvyn's current project README documents these 10 tools:

1. **Word to PDF** — convert DOCX documents using an offline renderer.
2. **PowerPoint to PDF** — best-effort conversion of PPTX presentations.
3. **Excel to PDF** — best-effort conversion of XLSX spreadsheets.
4. **Image to PDF** — combine multiple JPG, PNG or WebP images into a PDF.
5. **Compress PDF** — reduce PDF size through on-device re-rendering.
6. **Merge PDF** — combine multiple PDF files on-device.
7. **Image Compressor** — compress JPEG, PNG and WebP images with quality and resize options.
8. **PDF to Images** — export selected PDF pages as JPG or PNG at 150 or 300 DPI.
9. **WEBP / AVIF to PNG** — convert supported WebP and AVIF images to PNG.
10. **Audio to MP3** — decode supported audio using Android MediaCodec and encode MP3 using LAME.

## Screenshots

The following genuine Android app screenshots were captured in dark mode and are included in this portfolio.

| Home | Navigation |
|---|---|
| ![Axvyn home screen](./screenshots/01-home.png) | ![Axvyn navigation](./screenshots/02-navigation.png) |

| Profile | Feature screen 1 |
|---|---|
| ![Axvyn profile](./screenshots/03-profile.png) | ![Axvyn feature screen 1](./screenshots/04-feature-one.png) |

| Feature screen 2 | Details |
|---|---|
| ![Axvyn feature screen 2](./screenshots/05-feature-two.png) | ![Axvyn details](./screenshots/06-details.png) |

| Search | Settings |
|---|---|
| ![Axvyn search](./screenshots/07-search.png) | ![Axvyn settings](./screenshots/08-settings.png) |

| Secondary feature | Featured screen |
|---|---|
| ![Axvyn secondary feature](./screenshots/09-secondary-feature.png) | ![Axvyn featured screen](./screenshots/10-best-screen.png) |

## Technology stack

| Technology | Role |
|---|---|
| Kotlin | Native application code |
| Jetpack Compose | Declarative Android UI |
| Material 3 | Components and visual system |
| Android SDK | Native file selection, rendering and platform APIs |
| Android Storage Access Framework | User-controlled file open/save flows |
| Gradle | Android build and dependency management |
| Android NDK and CMake | Native MP3 encoder build |
| PdfBox-Android | PDF operations including merge |
| MediaExtractor / MediaCodec | Android platform audio decoding |
| LAME 3.100 | MP3 encoding through a native shared library |

## Architecture

Axvyn uses a feature-oriented native Android architecture. UI screens observe ViewModel state; processing logic is separated from composables so that screen code does not own file conversion.

- **Application layer:** Kotlin Android application hosted by a Compose activity.
- **UI layer:** shared Compose scaffolds, tool cards, home catalog, settings and feature screens.
- **Feature layer:** separate packages for Word/PDF, image conversion/compression, PDF-to-image and audio-to-MP3 flows.
- **Core layer:** file metadata/output helpers, processing contracts, app-private cache management and worker foundations.
- **Storage:** Android document picker APIs are used to read source files and create output documents. Scratch files stay in app-private storage.
- **Theme:** light and dark Material 3 themes follow the system by default, with an in-app override.

See [architecture.md](./architecture.md) for more detail.

## Offline-first and privacy design

- Conversion and compression are performed locally on the device.
- The project README states that the Android INTERNET permission is deliberately absent.
- No account, backend, upload endpoint, analytics or advertising SDK is part of the documented design.
- Source files are opened through `ACTION_OPEN_DOCUMENT`; output files are saved through `ACTION_CREATE_DOCUMENT`.
- Temporary processing files are stored in the app-private cache.

## Processing limitations

The project documents several intentional limitations:
- DOCX, PPTX and XLSX conversions use custom best-effort renderers and are not intended to be pixel-identical to Microsoft Office.
- Legacy DOC, PPT and XLS formats are not supported by the listed conversion tools.
- PDF compression re-renders pages as images, which may reduce selectable text and vector sharpness.
- The documented per-file input limit is 10 MB for the listed tools, with image-to-PDF allowing up to 10 MB per image.

## Production Android release

| Release detail | Value |
|---|---|
| Application ID | `com.axvyn.app` |
| Version name | `1.0.0` |
| Version code | `1` |
| Build date | December 19, 2026 |
| Minimum Android SDK | 26 |
| Target Android SDK | 37 |
| Release type | Signed production release build |

**APK:** [Download axvyn-release.apk](https://github.com/omarelghandour1993/axvyn-convert-tools/blob/main/releases/android/axvyn-release.apk)

- APK size: 22,820,724 bytes
- APK SHA-256: `5CC0D6FC7A1BC892A02E8AF5C3F1DA3E9BAAA46F3740451F96680A1A9C43BFE4`
- The repository release notes record successful APK signature verification.
- A signed AAB was also generated and verified, but is retained locally and is not committed to the source repository.

See the [Android release notes](https://github.com/omarelghandour1993/axvyn-convert-tools/blob/main/releases/android/RELEASE-NOTES.md) and [checksum file](https://github.com/omarelghandour1993/axvyn-convert-tools/blob/main/releases/android/SHA256SUMS.txt).

## Build

The documented build environment uses Android Studio/SDK, Java 21 and the project's Gradle wrapper. Debug build command:

```powershell
$env:JAVA_HOME = 'C:\Program Files\Microsoft\jdk-21.0.13.21-hotspot'
$env:ANDROID_HOME = "$env:LOCALAPPDATA\Android\Sdk"
.\gradlew.bat assembleDebug
```

Release builds require the Axvyn production signing environment variables. Signing keystores and passwords are not included in this portfolio.

## Source and project documentation

- [Axvyn source repository](https://github.com/omarelghandour1993/axvyn-convert-tools)
- [Source README](https://github.com/omarelghandour1993/axvyn-convert-tools/blob/main/README.md)
- [Production release notes](https://github.com/omarelghandour1993/axvyn-convert-tools/blob/main/releases/android/RELEASE-NOTES.md)
- [LAME licensing and compliance notes](https://github.com/omarelghandour1993/axvyn-convert-tools/blob/main/docs/LEGAL-LAME.md)

The source repository is public. This portfolio summarizes its documented implementation and links to the original release artifact.

