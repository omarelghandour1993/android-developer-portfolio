# Travelluster Architecture

## Architecture overview

Travelluster is developed as an Android-native travel application with Supabase as its backend. The project decisions shared during development specify an Android application and Supabase backend rather than a separate web frontend or external web administration dashboard.

## Android application

- Package/application ID: `com.travelluster.app`
- Main product interface and administration experience are delivered within the Android application.
- The administration route is an in-app route outside the bottom navigation.

The private source repository should be consulted for the exact Android language, UI toolkit, application modules, dependency versions and navigation implementation before adding lower-level architecture claims.

## Supabase backend

The project work includes:
- Supabase project configuration and API connectivity.
- Database schema changes maintained as versioned migrations.
- Deployment and verification of Supabase migrations.
- Flight-related backend function implementation/deployment.
- Authentication and application/backend integration.

Exact table names, policies, function contracts, external flight providers and production settings are not reproduced here because the source repository is private and those details have not been independently inspected for this portfolio update.

## Release and signing

The project has a dedicated Android production signing identity associated with the application package ID. Keystore files, backup copies and passwords must remain in private storage and must never be included in this public portfolio.

Record exact versionName, versionCode, APK/AAB download links and verified certificate metadata here only after checking the corresponding release artifacts.

## Privacy and publication boundary

The public portfolio contains a high-level description only. Do not publish Supabase secrets, service-role keys, database credentials, signing materials, private API credentials, user data or internal deployment configuration.
