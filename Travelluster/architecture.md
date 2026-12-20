# Travelluster — Architecture

## System overview

Travelluster is a native Kotlin and Jetpack Compose Android application with a feature-oriented architecture. Presentation screens communicate through ViewModels and use cases; repositories mediate between domain logic, Room, bundled JSON datasets and optional Supabase providers.

### High-level flow

- Android app gate → local onboarding state in DataStore → main navigation with six bottom-navigation routes.
- Compose screens → feature ViewModels → use cases and domain engines → repositories.
- Repositories → Room local database, bundled JSON assets or optional Supabase-backed sources.
- Supabase backend → PostgreSQL schema and RLS, Auth for administrators, provider-facing Edge Functions and pgTAP tests.

## Android layers

### Presentation

Feature-specific Jetpack Compose screens render UI state exposed by ViewModels. Navigation separates the six primary bottom-navigation destinations from detail and workflow routes such as country details, program details, eligibility results, relocation calculators and the administrator area.

Main feature areas include:
- Home and guest profile.
- Short Stay and destination discovery.
- Visa information and eligibility.
- Itemized travel budget.
- Flight search and hotel search.
- Global, Canada and Germany immigration research.
- Saved destinations.
- Protected in-app administration.

### Domain

Domain logic is kept outside composables. Important engines include:

- Destination discovery filters, suitability, affordability and ranking.
- Visa eligibility evaluation with explicit data freshness and missing-information states.
- Itemized travel-cost and currency-aware calculations.
- Global versioned immigration-program evaluation.
- Canada CRS, proof-of-funds and relocation cost calculations.
- Ten Germany immigration pathway engines and Germany relocation calculations.
- A generic global immigration rules evaluator with small country-strategy adapters.

Money calculations use BigDecimal-backed values. Eligibility outcomes distinguish MET, NOT_MET and UNKNOWN, so absent facts or unavailable sources are not treated as negative decisions.

### Data and persistence

- Room stores local catalog and guest-facing data, including saved destinations and preferences.
- DataStore stores onboarding and local preference state.
- Bundled JSON files provide country, currency, nationality, visa and immigration reference snapshots.
- Repositories and mapper classes translate data-transfer objects and asset formats into domain models.
- Supabase-backed data sources can provide published, verified records when the backend is configured.

The provider order is explicit. Bundled reference data is not mistaken for current remote data, and a configured provider failure is surfaced rather than silently converted into an empty result.

## Supabase backend

The backend is managed through migrations, seed-generation scripts and database tests. PostgreSQL Row Level Security governs access to research records and administrative workflows.

### Edge Functions

- **flight-search** provides a server-side gateway for configured cached-price discovery and affiliate redirects.
- **hotel-search** provides a server-side gateway for credential-gated hotel search.
- **admin-manage-role** validates the caller's Super Administrator role before privileged role updates and audit logging.

Provider tokens and the Supabase service-role key are server-side configuration. The Android app uses client-safe configuration and does not receive service-role credentials.

### Administration workflow

The administration interface is a non-bottom-navigation route in the Android app. It uses Supabase Auth and checks the caller against public.admin_users.

| Role | Main responsibility | Publishing authority |
|---|---|---|
| Super Administrator | Full administrative control and role assignment | Yes |
| Researcher | Draft and submit research | No |
| Reviewer | Review, approve or reject submissions | No |
| Publisher | Publish approved records | Yes, approved records only |
| Legacy admin/editor/viewer | Backward compatibility with existing roles | As defined by legacy policy |

RLS and server-side database functions enforce the workflow. The Android UI is not the security boundary.

## Data integrity and research provenance

- Immigration and visa rules retain source references and URLs.
- Effective dates and last-verified dates are represented explicitly.
- Missing facts remain unknown; no implicit conversion is made from missing to ineligible.
- Currency amounts are compared only in the currency stated by the source unless a separately dated and supported conversion is available.
- Documents and preparation checklists do not independently determine eligibility.
- Country coverage is explicit so partial research is not presented as an absence of options.

## Testing and continuous verification

The source project documents 440 JVM tests, 8 instrumented Android tests and 465 Supabase schema/RLS assertions. The JVM tests cover engines, mapping, repository ordering and fail-closed handling. Instrumented tests cover Android persistence. Supabase pgTAP suites validate schema and database access policies; a GitHub Actions workflow runs clean-room backend verification.

## Current release boundary

The signed v1.0.0 release is published as an APK and AAB. Its release notes describe flight/hotel availability and admin role assignment as dependent on hosted Edge Functions and server-side credentials, with deployment partial at release time. The release does not process payment, complete hotel bookings or issue tickets.

## Related documentation

- [Project overview](./README.md)
- [Source architecture reference](https://github.com/omarelghandour1993/travelluster-app/blob/main/docs/ARCHITECTURE.md)
- [Supabase backend notes](https://github.com/omarelghandour1993/travelluster-app/blob/main/docs/SUPABASE_BACKEND.md)
- [Flight provider notes](https://github.com/omarelghandour1993/travelluster-app/blob/main/docs/FLIGHT_PROVIDERS.md)
- [Hotel provider notes](https://github.com/omarelghandour1993/travelluster-app/blob/main/docs/HOTEL_PROVIDERS.md)
