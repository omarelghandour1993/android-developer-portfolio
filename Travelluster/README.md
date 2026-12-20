# Travelluster — Android Travel & Immigration Intelligence

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Native-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-Material_3-4285F4)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_%7C_Edge_Functions-3ECF8E?logo=supabase&logoColor=white)

## Overview

**Travelluster is a native Android travel and immigration research platform built with Kotlin and Jetpack Compose.** It combines short-stay destination discovery, entry and visa information, travel-budget planning, flight-price discovery, hotel search and country-specific immigration research in one guest-first application.

Everyday travel features are designed to work without account registration. The app keeps guest preferences and saved destinations locally, uses bundled reference data where available, and can consume verified Supabase data when the corresponding backend is configured. A separate protected administrator area lives inside the same Android application.

## Implemented product areas

### Travel planning and discovery

- **Country reference catalog:** a bundled catalog covering 250 countries, plus currency and nationality reference data.
- **Short Stay:** collect trip purpose, destination preferences, budget, duration, departure airport and traveller count.
- **Destination discovery:** filter and rank destinations using stay suitability, affordability and available visa information.
- **Visa information:** evaluate entry requirements using nationality, destination and relevant traveller facts. Results preserve source, freshness and explicit unknown states.
- **Travel budget:** build itemized trip estimates with user-entered costs, dated reference rates and currency-aware calculations. Monetary arithmetic uses BigDecimal rather than floating-point totals.
- **Saved destinations:** save and revisit destinations locally without requiring an account.

### Flights and hotels

- **Flight deals:** route, date and traveller search backed by a Supabase Edge Function. The documented integration uses Aviasales cached-price discovery and configured affiliate redirects.
- **Hotel search:** destination, stay dates, guest count and price controls routed through a Supabase Edge Function and a credential-gated provider.
- **Honest provider states:** when a provider is not configured or cannot return data, the app reports that state rather than inventing fares, hotel properties or availability.
- **External booking hand-off:** an affiliate redirect is an explicit user action. The app does not process payment, issue a ticket or complete a hotel booking.

### Immigration research

Travelluster contains several layers of source-provenanced immigration research:

- **Global program engine:** versioned program records with dated requirements, financial thresholds, language conditions, document lists, family rules and source references.
- **Canada:** 17 documented IRCC pathways, CRS calculator, dated proof-of-funds information and relocation-cost planning.
- **Germany:** ten pathway engines, including the Opportunity Card, EU Blue Card, skilled-worker, study, Ausbildung, family, researcher, self-employment and business pathways.
- **Global expansion:** 20 country modules covering Australia, New Zealand, the United Kingdom, the United States, France, the Netherlands, Portugal, Spain, Italy, Ireland, Sweden, Finland, Norway, Denmark, UAE, Saudi Arabia, Qatar, Japan, South Korea and Singapore. The bundled Stage 13 dataset documents 27 open programs, 129 sourced rules and 23 permanent-residence pathways.

**Research integrity is part of the design.** Rules carry source references and URLs. Eligibility assessment uses MET, NOT_MET and UNKNOWN; missing facts remain unknown instead of becoming a false rejection. Currency values are compared only in the source currency, and unverified coverage is not described as a definitive absence of immigration options.

### In-app administration

Stage 14 adds a protected administration area as a native Compose route within the existing app. It is not a separate web dashboard.

- Four current roles: **Super Administrator, Researcher, Reviewer and Publisher**, with legacy admin, editor and viewer compatibility.
- Researchers prepare drafts and submit them for review; they cannot publish.
- Reviewers move submissions through in-review, approved and rejected states.
- Publishers publish only approved records.
- Super Administrators manage roles and have full control.
- Admin sign-in uses Supabase Auth and an authorization lookup in public.admin_users.
- Database Row Level Security and server-side functions enforce privileged operations; the service-role key is kept server-side.

See [ADMIN_PROVISIONING.md in the source project](https://github.com/omarelghandour1993/travelluster-app/blob/main/docs/ADMIN_PROVISIONING.md) for the server-side provisioning model. Do not publish admin passwords, service-role keys or signing materials.

## Screenshots

The following ten genuine Android screenshots are from the project repository. They show the implemented guest-first interface and representative travel and immigration flows.

<table>
  <tr>
    <td align="center" valign="top" width="50%">
      <b>1. Home</b><br>
      <img src="./screenshots/01-home.png" alt="Travelluster home screen" width="100%"><br>
      Guest workspace, shortcuts and six main navigation destinations.
    </td>
    <td align="center" valign="top" width="50%">
      <b>2. Flight search</b><br>
      <img src="./screenshots/02-flight-search.png" alt="Travelluster flight search screen" width="100%"><br>
      Route, travel dates and traveller controls for cached-price discovery.
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <b>3. Canada programs</b><br>
      <img src="./screenshots/03-canada-programs.png" alt="Travelluster Canada immigration programs" width="100%"><br>
      Dated IRCC pathway research and program status.
    </td>
    <td align="center" valign="top" width="50%">
      <b>4. Hotel search</b><br>
      <img src="./screenshots/04-hotel-search.png" alt="Travelluster hotel search screen" width="100%"><br>
      Destination, stay, guest and price controls.
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <b>5. Germany programs</b><br>
      <img src="./screenshots/05-germany-programs.png" alt="Travelluster Germany immigration programs" width="100%"><br>
      Source-labelled German immigration pathways.
    </td>
    <td align="center" valign="top" width="50%">
      <b>6. Destinations</b><br>
      <img src="./screenshots/06-destinations.png" alt="Travelluster destination discovery" width="100%"><br>
      Explore screen backed by the country reference catalog.
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <b>7. Visa information</b><br>
      <img src="./screenshots/07-visa-information.png" alt="Travelluster visa information screen" width="100%"><br>
      Entry-requirement results with source and freshness information.
    </td>
    <td align="center" valign="top" width="50%">
      <b>8. Global immigration</b><br>
      <img src="./screenshots/08-global-immigration.png" alt="Travelluster global immigration modules" width="100%"><br>
      Country modules and research-coverage information.
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <b>9. Saved destinations</b><br>
      <img src="./screenshots/09-favorites.png" alt="Travelluster saved destinations screen" width="100%"><br>
      Locally stored favourites without account sync.
    </td>
    <td align="center" valign="top" width="50%">
      <b>10. User profile</b><br>
      <img src="./screenshots/10-user-profile.png" alt="Travelluster guest profile preferences" width="100%"><br>
      Local travel preferences, language, currency and nationality.
    </td>
  </tr>
</table>

## Technology stack

| Technology | Role |
|---|---|
| Kotlin | Native Android application code |
| Jetpack Compose | Declarative UI and screen composition |
| Material 3 | Shared components, typography, colours and theme |
| Navigation Compose | Bottom-navigation and nested feature routes |
| Hilt | Dependency injection |
| Room | Local catalog and guest-data persistence |
| DataStore | Onboarding and preference storage |
| Kotlin Coroutines / Serialization | Asynchronous work and structured data mapping |
| Retrofit / OkHttp / Ktor | HTTP clients and networking |
| Supabase Kotlin SDK | PostgREST data and administrator authentication |
| Supabase PostgreSQL | Versioned datasets, roles and publishing workflow |
| Supabase Edge Functions | Server-side flight, hotel and role-management gateways |
| GitHub Actions | Repeatable Supabase backend verification |
| pgTAP | Database schema and Row Level Security tests |

**Android configuration**

| Setting | Value |
|---|---|
| Application ID | com.travelluster.app |
| Version name | 1.0.0 |
| Version code | 1 |
| Minimum SDK | 26 (Android 8.0) |
| Compile SDK | 37 (API extension 2) |
| Target SDK | 36 |
| Java source compatibility | 17 |

## Architecture

The application follows a feature-oriented, layered Android structure. Compose screens observe ViewModel state; repositories coordinate local data, bundled snapshots and remote providers; domain engines handle calculations and eligibility decisions.

- **Presentation:** feature-specific Compose screens and ViewModels for home, short stay, destinations, visa checks, flights, hotels, immigration, favourites, profile and admin.
- **Domain:** destination ranking, visa eligibility, travel-cost calculations, immigration engines and pathway-specific rules.
- **Data:** repositories and mappers with local Room storage, bundled JSON assets and optional Supabase-backed sources.
- **Core platform:** theme/design system, navigation, network configuration, Supabase environment validation and shared application services.
- **Backend:** PostgreSQL migrations, Row Level Security, seed generation, Supabase Auth and Edge Functions for provider-facing or privileged operations.

The provider strategy is designed to be explicit: verified remote records are preferred where configured, while bundled snapshots provide a controlled fallback. A configured provider failure is not silently converted into an empty or negative result.

See [architecture.md](./architecture.md) for the component map and data flows.

## Data integrity, privacy and security

- Standard travel use is guest-first; registration is not required.
- Guest preferences and saved destinations are stored locally.
- Policy and immigration records retain official source references and verification/effective dates.
- Missing traveller facts remain UNKNOWN; the app does not silently infer eligibility.
- Monetary calculations use exact decimal arithmetic and avoid implicit currency conversion.
- Supabase Row Level Security protects database access and workflow mutations.
- The Android client does not contain a Supabase service-role key. Privileged role management runs server-side.
- External booking links require an explicit user action; no in-app payment or ticket issuance is claimed.

## Testing and verification

The project README documents the following verification coverage:

- **440 JVM unit tests** across domain engines, mapping, repositories, provider ordering and related behaviours.
- **8 instrumented Android tests** for database and persistence flows.
- **465 Supabase schema and RLS assertions** across the backend pgTAP suites.
- A GitHub Actions workflow for clean-room Supabase verification.

These are repository-documented test counts, not a claim that every external production provider is currently operational.

## Production Android release

The source repository publishes the signed **Travelluster v1.0.0** production release.

- [Download APK](https://github.com/omarelghandour1993/travelluster-app/releases/download/v1.0.0/Travelluster-v1.0.0-release.apk)
- [Download AAB](https://github.com/omarelghandour1993/travelluster-app/releases/download/v1.0.0/Travelluster-v1.0.0-release.aab)
- [Release page](https://github.com/omarelghandour1993/travelluster-app/releases/tag/v1.0.0)
- [SHA-256 checksums](https://github.com/omarelghandour1993/travelluster-app/releases/download/v1.0.0/SHA256SUMS.txt)
- [Build and version information](https://github.com/omarelghandour1993/travelluster-app/releases/download/v1.0.0/VERSION_AND_BUILD_INFO.md)

See [download/README.md](./download/README.md) for package details, artifact sizes and checksums.

## Current release limitations

The v1.0.0 release notes state that flight deals, hotel availability and admin role assignment depend on hosted Supabase Edge Functions and server-side provider credentials, and that deployment was partial at the time of that release. When a provider is not configured or unavailable, the app is designed to disclose that state rather than fabricate results.

Travelluster is a travel-research and planning application. The v1.0.0 release does not complete hotel bookings, process payments or issue airline tickets.

## Source and project documentation

- [Public Travelluster source repository](https://github.com/omarelghandour1993/travelluster-app)
- [Source README](https://github.com/omarelghandour1993/travelluster-app/blob/main/README.md)
- [Architecture reference](https://github.com/omarelghandour1993/travelluster-app/blob/main/docs/ARCHITECTURE.md)
- [Flight provider integration notes](https://github.com/omarelghandour1993/travelluster-app/blob/main/docs/FLIGHT_PROVIDERS.md)
- [Hotel provider integration notes](https://github.com/omarelghandour1993/travelluster-app/blob/main/docs/HOTEL_PROVIDERS.md)
- [Global immigration engine](https://github.com/omarelghandour1993/travelluster-app/blob/main/docs/GLOBAL_IMMIGRATION.md)
- [Supabase backend](https://github.com/omarelghandour1993/travelluster-app/blob/main/docs/SUPABASE_BACKEND.md)
- [Production release notes](https://github.com/omarelghandour1993/travelluster-app/releases/tag/v1.0.0)
