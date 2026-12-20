# Android Development Portfolio

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Native-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-Material_3-4285F4)
![Supabase](https://img.shields.io/badge/Supabase-Backend-3ECF8E?logo=supabase&logoColor=white)
![React](https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?logo=typescript&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-7-119EFF?logo=capacitor&logoColor=white)

Welcome to my Android and mobile application development portfolio.

I build mobile products with a focus on useful features, thoughtful user experience, maintainable architecture, backend integration, privacy-conscious data handling, testing and reliable Android release preparation. This portfolio presents three projects, with project-specific documentation, implementation highlights, screenshots and release information.

## Projects

### 1. Swapply — Product Exchange Application

Swapply is an Android-focused product exchange platform for people who want to exchange items directly instead of buying and selling them. Users can publish listings, discover products, propose swaps and discuss offers. An optional cash difference can be agreed between users, but Swapply does not process payments.

**Main capabilities**
- Product listings, image galleries, categories, search and discovery.
- Direct swap offers with optional cash-difference proposals.
- Private conversations, favourites, personal dashboard and listing management.
- Moderation and administration workflows.
- Light and dark themes with a retro arcade-inspired visual identity.

**Technology:** React 19, TypeScript, Vite, Capacitor 7, Supabase Auth, PostgreSQL, Row Level Security, Realtime, Edge Functions, Cloudflare R2 and Firebase Cloud Messaging.

**Project resources**
- [Project overview and features](./Swapply/README.md)
- [Architecture](./Swapply/architecture.md)
- [Feature inventory](./Swapply/features.md)
- [Development process](./Swapply/development-process.md)
- [Dark-mode screenshot gallery](./Swapply/screenshots/)
- [Production APK information](./Swapply/download/README.md)
- [Source repository](https://github.com/omarelghandour1993/Swapply)

The Swapply source repository is private. This public portfolio contains selected documentation and approved presentation material.

### 2. Axvyn — Offline Android File Tools

**Axvyn is a native Android file-utility app that converts and processes documents, PDFs, images and audio directly on the device.** It is designed for private, offline file handling: conversion work runs locally, without an account, backend, upload service, analytics or advertising.

The app includes ten practical tools:

1. **Word to PDF** — convert DOCX documents.
2. **PowerPoint to PDF** — convert PPTX presentations.
3. **Excel to PDF** — convert XLSX spreadsheets.
4. **Image to PDF** — combine multiple images into a PDF.
5. **Compress PDF** — reduce PDF size through on-device page processing.
6. **Merge PDF** — combine multiple PDF files.
7. **Image Compressor** — compress and resize supported images.
8. **PDF to Images** — export PDF pages as JPG or PNG.
9. **WEBP / AVIF to PNG** — convert supported modern image formats.
10. **Audio to MP3** — decode supported audio with Android MediaCodec and encode MP3 with LAME.

**Engineering highlights**
- Native Kotlin application with Jetpack Compose and Material 3.
- Android Storage Access Framework for user-controlled file selection and export.
- Separate processing logic, app-private temporary files and reusable output handling.
- PDFBox-Android for PDF operations; Android MediaCodec and LAME for audio conversion.
- Native code built through Android NDK/CMake for the MP3 encoder.
- The source project deliberately omits the Android INTERNET permission; the documented design has no network upload or cloud-processing path.

**Technology:** Kotlin, Jetpack Compose, Material 3, Android SDK, Gradle, Android NDK/CMake, PDFBox-Android, MediaCodec and LAME.

**Project resources**
- [Full project overview and all ten tools](./Axvyn/README.md)
- [Architecture and processing flow](./Axvyn/architecture.md)
- [Ten dark-mode screenshots](./Axvyn/screenshots/)
- [Production APK information and checksum](./Axvyn/download/README.md)
- [Public source repository](https://github.com/omarelghandour1993/axvyn-convert-tools)

### 3. Travelluster — Travel and Immigration Intelligence

**Travelluster is a native Android travel and immigration research application.** It brings short-stay destination discovery, visa information, trip-cost planning, flight-price discovery, hotel search and source-backed immigration research into one guest-first mobile experience.

The app combines a local country reference catalog and on-device guest preferences with optional Supabase-powered data services. Ordinary travel features do not require account registration; a protected administrator area is available inside the Android app for authorized research and publishing roles.

**Main capabilities**
- A **250-country reference catalog**, six main navigation destinations, locally saved preferences and saved destinations.
- **Short Stay discovery** with travel-purpose, budget, duration, departure-airport and traveller inputs.
- **Visa checks** with source and freshness information, and explicit unknown states where required facts or current data are missing.
- **Travel budget estimation** with itemized costs, currency-aware calculations and BigDecimal money handling.
- **Flight-price discovery** and **hotel search** through Supabase Edge Functions and configured providers.
- **Immigration research** with versioned program records, dated official sources and country-specific detail.
- Canada pathways and CRS/proof-of-funds tools, ten Germany pathway engines, and a global module covering 20 priority countries.
- A native, role-aware **admin workflow** for researchers, reviewers, publishers and Super Administrators.

**Engineering highlights**
- Kotlin, Jetpack Compose, Material 3, Hilt, Room and DataStore.
- Supabase PostgreSQL, schema migrations, Row Level Security, Auth and Edge Functions.
- Bundled JSON reference data with local persistence and ordered backend/fallback providers.
- Tri-state eligibility assessments (MET, NOT_MET, UNKNOWN) rather than treating missing information as a rejection.
- Server-side authorization for privileged operations; service-role credentials are not placed in the Android client.
- Documented verification includes 440 JVM tests, 8 instrumented tests and 465 database schema/RLS assertions.

**Technology:** Kotlin, Jetpack Compose, Android SDK, Room, DataStore, Hilt, Retrofit, OkHttp, Ktor, Supabase Kotlin SDK, PostgreSQL, Edge Functions, GitHub Actions and pgTAP.

**Production release:** signed Android v1.0.0 APK and AAB are published with SHA-256 checksums. The release notes also identify provider-dependent functionality that still requires complete hosted deployment; flight/hotel booking, payment processing and ticket issuance are not represented as completed in-app transactions.

**Project resources**
- [Full project overview and ten screenshots](./Travelluster/README.md)
- [Architecture](./Travelluster/architecture.md)
- [Screenshot gallery](./Travelluster/screenshots/)
- [APK, AAB and checksum information](./Travelluster/download/README.md)
- [Production v1.0.0 release](https://github.com/omarelghandour1993/travelluster-app/releases/tag/v1.0.0)
- [Public source repository](https://github.com/omarelghandour1993/travelluster-app)

## Technologies and areas of work

Across these projects, the portfolio demonstrates:

- Native Android development with Kotlin, Jetpack Compose and Material 3.
- Android file handling, document conversion, local persistence and native platform APIs.
- React and TypeScript mobile interfaces with Capacitor.
- Backend integration with Supabase, PostgreSQL, authentication, RLS, Realtime and Edge Functions.
- API integration, caching, provider fallbacks and source-provenanced data.
- Testing, debugging, CI workflows, production signing and release preparation.

## Development services

I am available for project discussions involving Android application development, Kotlin and Jetpack Compose, React/TypeScript mobile applications, Capacitor integration, Supabase backend development, API integration, notifications, debugging and Android release preparation.

## Contact

Add verified professional contact details before sharing this portfolio with clients.

| Contact | Link / details |
|---|---|
| GitHub | [Add GitHub profile URL] |
| Freelance profile | [Add profile URL] |
| Email | [Add professional email] |
| LinkedIn | [Add LinkedIn URL] |

## Portfolio privacy and accuracy

This is a public presentation repository. Private source code, credentials, environment files, service-role keys, signing keystores and passwords must remain outside public commits. Project descriptions are based on the corresponding source repositories and release documentation; they are not a substitute for an independent security audit or a claim that every external provider is currently deployed.
