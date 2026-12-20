# Travelluster — Android Release Downloads

The Travelluster source repository publishes the signed **v1.0.0** production release.

## Release files

| Artifact | Size | Purpose |
|---|---:|---|
| [Travelluster-v1.0.0-release.apk](https://github.com/omarelghandour1993/travelluster-app/releases/download/v1.0.0/Travelluster-v1.0.0-release.apk) | 2,999,519 bytes | Install directly on a compatible Android device |
| [Travelluster-v1.0.0-release.aab](https://github.com/omarelghandour1993/travelluster-app/releases/download/v1.0.0/Travelluster-v1.0.0-release.aab) | 7,831,306 bytes | Upload to Google Play Console |
| [SHA256SUMS.txt](https://github.com/omarelghandour1993/travelluster-app/releases/download/v1.0.0/SHA256SUMS.txt) | 196 bytes | Verify downloaded artifact integrity |
| [VERSION_AND_BUILD_INFO.md](https://github.com/omarelghandour1993/travelluster-app/releases/download/v1.0.0/VERSION_AND_BUILD_INFO.md) | 2,009 bytes | Build and package metadata |

## Package information

| Setting | Value |
|---|---|
| Application ID | com.travelluster.app |
| Version name | 1.0.0 |
| Version code | 1 |
| Minimum Android SDK | 26 |
| Target Android SDK | 36 |
| Release tag | v1.0.0 |
| Published | December 18, 2026 |

## SHA-256 checksums

| File | SHA-256 |
|---|---|
| APK | a187f7596bc7c182718f472707daaab7543d68b1484816046348564d2fcb97fb |
| AAB | 8d74c6bf254c0acd1d3f8bc1c1d19ed9beab7f9aea568afef4b48dec21b68225 |

The release page also provides the original checksum file and build metadata. Compare the checksum of each downloaded artifact against the published value before installation or distribution.

## Signing and secrets

The release notes record successful signature verification for both the APK and AAB. The production signing keystore, passwords, Supabase service-role key and provider credentials are not distributed in this portfolio. Keep the permanent signing keystore and its backups in private, secure storage.

## Release limitations

The v1.0.0 release notes state that flight deals, hotel availability and administrator role assignment depend on hosted Supabase Edge Functions and server-side provider credentials, and that deployment was partial at the time of release. The app does not complete bookings, process payments or issue tickets.

## Links

- [GitHub release page](https://github.com/omarelghandour1993/travelluster-app/releases/tag/v1.0.0)
- [Public source repository](https://github.com/omarelghandour1993/travelluster-app)
- [Project overview](../README.md)
- [Architecture](../architecture.md)
