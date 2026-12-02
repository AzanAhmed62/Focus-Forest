# Third-Party Notices

Focus Forest ships third-party software, fonts, and project-authored artwork. This file
records the known licenses and the Phase 0.7 artwork provenance resolution.

This is an engineering inventory, not legal advice. Release engineering should confirm
the final distribution format includes the required notices and license texts.

## 1. Runtime Software

The release APK/AAB's active runtime dependency set is AndroidX/Jetpack, Kotlin, and
KotlinX. The following components are licensed under the **Apache License, Version 2.0**.
The full license text is in [`docs/licenses/APACHE-2.0.txt`](licenses/APACHE-2.0.txt).

| Component | Version | License |
| :--- | :--- | :--- |
| AndroidX Core KTX (`androidx.core:core-ktx`) | 1.18.0 | Apache 2.0 |
| AndroidX Activity Compose (`androidx.activity:activity-compose`) | 1.10.1 | Apache 2.0 |
| AndroidX Compose BOM | 2024.09.00 | Apache 2.0 |
| Compose UI / UI Graphics / UI Tooling Preview | 1.7.2 | Apache 2.0 |
| Compose Material 3 | 1.3.0 | Apache 2.0 |
| Compose Material Icons Core / Extended | 1.7.0 | Apache 2.0 |
| AndroidX Lifecycle Runtime KTX / Runtime Compose / ViewModel Compose | 2.8.7 | Apache 2.0 |
| AndroidX Navigation Compose | 2.8.9 | Apache 2.0 |
| AndroidX Room Runtime / Room KTX | 2.7.0 | Apache 2.0 |
| AndroidX DataStore Preferences | 1.1.7 | Apache 2.0 |
| AndroidX WorkManager Runtime KTX | 2.10.0 | Apache 2.0 |
| AndroidX Startup (transitive) | via WorkManager/Lifecycle | Apache 2.0 |
| AndroidX Emoji2 (transitive) | via Compose/AppCompat | Apache 2.0 |
| AndroidX ProfileInstaller (transitive) | via Compose | Apache 2.0 |
| Kotlin standard library | 2.2.10 | Apache 2.0 |
| KotlinX Coroutines Android / Core | 1.10.2 | Apache 2.0 |
| KotlinX Serialization JSON | 1.8.1 | Apache 2.0 |

No Firebase, Retrofit, OkHttp, Moshi, Coil, CameraX, Play Services Location, Credentials,
Google ID, Accompanist Permissions, ads, analytics, or billing SDK is active in the
runtime dependency graph. The corresponding catalog entries are commented out and do not
ship.

## 2. Test-Only Software

These are not packaged in the application APK/AAB. They are listed for repository and CI
transparency.

| Component | Version | License |
| :--- | :--- | :--- |
| JUnit 4 | 4.13.2 | Eclipse Public License 1.0 |
| Robolectric | 4.16.1 | Apache 2.0 |
| AndroidX Test Core | 1.6.1 | Apache 2.0 |
| AndroidX Test JUnit | 1.3.0 | Apache 2.0 |
| AndroidX Test Runner | 1.6.2 | Apache 2.0 |
| AndroidX Espresso Core | 3.7.0 | Apache 2.0 |
| Compose UI Test JUnit4 | 1.7.2 | Apache 2.0 |
| KotlinX Coroutines Test | 1.10.2 | Apache 2.0 |

## 3. Fonts

Focus Forest bundles three fonts under the **SIL Open Font License, Version 1.1**. The
full OFL text and the upstream copyright notice for each font are included in
`docs/licenses/`.

| Font file | Family | Copyright | License text |
| :--- | :--- | :--- | :--- |
| `app/src/main/res/font/fraunces.ttf` | Fraunces | Copyright 2018 The Fraunces Project Authors (https://github.com/undercasetype/Fraunces) | [`OFL-Fraunces.txt`](licenses/OFL-Fraunces.txt) |
| `app/src/main/res/font/plus_jakarta_sans.ttf` | Plus Jakarta Sans | Copyright 2020 The Plus Jakarta Sans Project Authors (https://github.com/tokotype/PlusJakartaSans) | [`OFL-PlusJakartaSans.txt`](licenses/OFL-PlusJakartaSans.txt) |
| `app/src/main/res/font/jetbrains_mono.ttf` | JetBrains Mono | Copyright 2020 The JetBrains Mono Project Authors (https://github.com/JetBrains/JetBrainsMono) | [`OFL-JetBrainsMono.txt`](licenses/OFL-JetBrainsMono.txt) |

OFL 1.1 requires that each copy of the Font Software contain the above copyright notice
and the license. The repository contains both. Release engineering must ensure the
notices and OFL text are included in the distributed release artifact or its accompanying
documentation, not only in the source repository.

No font file was renamed or modified as a Reserved Font Name derivative. The bundled
files are used as provided by their upstream projects.

## 4. Icons and Vector Drawables

- Material Icons exposed through AndroidX Compose Material Icons are licensed under
  Apache 2.0.
- The notification icon (`app/src/main/res/drawable/ic_stat_focus_forest.xml`) is
  project-authored vector artwork.
- The adaptive launcher XML resources and the Phase 0.7 launcher artwork are
  project-authored; see section 5.
- No third-party icon pack beyond AndroidX Material Icons was identified.

## 5. Original Project Artwork — Phase 0.7

The previously unresolved raster artwork was replaced during Phase 0.7. The replacement
files were created specifically for Focus Forest using original geometric/vector
composition. No stock image, downloaded asset, third-party illustration, or generated
image dataset was used.

| Asset | Use | Authorship and provenance | Rights status |
| :--- | :--- | :--- | :--- |
| `app/src/main/res/drawable/ic_launcher_background.xml` | Adaptive launcher background (gradient) | Original Focus Forest vector, authored for Phase 0.7 | Project artwork; no third-party rights identified |
| `app/src/main/res/drawable/ic_launcher_foreground.xml` | Adaptive launcher foreground (sun and pine grove) | Original Focus Forest vector, authored for Phase 0.7 | Project artwork; no third-party rights identified |
| `app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml` and `ic_launcher_round.xml` | Adaptive launcher composition | Project-authored XML referencing the two vectors above | Project artwork |
| `app/src/main/res/drawable/img_onboarding_grove.xml` | Onboarding grove illustration | Original Focus Forest vector, authored for Phase 0.7 | Project artwork; no third-party rights identified |
| `docs/store-assets/play-store-icon-512.png` | Play Store listing icon (512 × 512) | Locally rasterized from the original launcher vectors | Project artwork |
| `docs/store-assets/play-store-feature-graphic-1024x500.png` | Play Store feature graphic (1024 × 500) | Locally composed from the original vector artwork and bundled OFL fonts | Project artwork; fonts remain under OFL 1.1 |

The Phase 0.7 artwork is original to this repository. The project owner should confirm
the legal copyright holder name used in the Play listing and any copyright registration
or assignment records; that is a business/legal record, not a third-party license.

### Removed assets

The following files were removed from the distribution after verifying that no remaining
resource or source reference used them:

- `app/src/main/res/drawable/img_onboarding_forest.jpg`
- `app/src/main/res/drawable/ic_launcher_art.jpg`
- `app/src/main/res/mipmap-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/ic_launcher*.png`

They are no longer part of the app. Their previous unresolved provenance is retained in
the Phase 0.6 reports as history, but they are not distributed by Focus Forest 1.0.0.

## 6. Audio

Focus Forest ships **no audio files**. All ambient soundscapes are generated at runtime by
procedural PCM synthesis using Android's `AudioTrack`. There is no third-party audio
sample, loop, or recording to attribute.

## 7. Attribution in the App

The app does not currently include a dedicated open-source licenses screen. The notices
and license texts are repository documentation.

`[OWNER ACTION REQUIRED: before public production, decide whether to ship the Apache 2.0
and OFL notices as an in-app licenses screen, a documentation bundle, or another
distribution-appropriate mechanism. This is a release-engineering decision, not a
Phase 0.7 product feature.]`

For Google Play internal testing, the owner should confirm that the tester distribution
format satisfies the applicable notice requirements before inviting external testers.

## 8. Verification Limits

- Dependency versions were read from the Gradle dependency graph and version catalog.
- License families were identified from the upstream projects and their standard
  licenses; this inventory does not replace a legal review.
- No network, analytics, ads, billing, or cloud SDK is present in the runtime graph.
- The Phase 0.7 artwork is project-authored; no third-party raster license remains
  unresolved for the files listed in section 5.
