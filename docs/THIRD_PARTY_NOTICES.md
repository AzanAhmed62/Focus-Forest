# Third-Party Notices

Focus Forest ships third-party software, fonts, and icons. This file records the known
licenses and the unresolved asset-licensing items found during Phase 0.6.

This is an engineering inventory, not legal advice. Release engineering should confirm
the final distribution format includes the required notices and license texts.

## 1. Runtime Software

The debug APK's active runtime dependency set is AndroidX/Jetpack, Kotlin, and KotlinX.
The following components are licensed under the **Apache License, Version 2.0**. The full
license text is in [`docs/licenses/APACHE-2.0.txt`](licenses/APACHE-2.0.txt).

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

These are not packaged in the application APK. They are listed for repository and CI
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
and the license. The repository now contains both. Release engineering must ensure the
notices and OFL text are included in the distributed release artifact or its accompanying
documentation, not only in the source repository.

No font file was renamed or modified as a Reserved Font Name derivative. The bundled
files are used as provided by their upstream projects.

## 4. Icons and Vector Drawables

- Material Icons exposed through AndroidX Compose Material Icons are licensed under
  Apache 2.0.
- Project-authored vector drawables (launcher foreground/background, notification icon,
  and UI illustrations) are part of the Focus Forest project.
- No third-party icon pack beyond AndroidX Material Icons was identified.

## 5. Raster Artwork — Unresolved

| Asset | Use | Status |
| :--- | :--- | :--- |
| `app/src/main/res/drawable/img_onboarding_forest.jpg` | Onboarding illustration | **No provenance or license record found** |
| `app/src/main/res/drawable/ic_launcher_art.jpg` | Adaptive launcher foreground art | **No provenance or license record found** |
| `app/src/main/res/mipmap-*/ic_launcher*.png` | Legacy launcher icons | Derived from the launcher art; same unresolved provenance |

The files contain no embedded copyright, artist, generator, or license metadata, and the
repository history does not document their source. They are actively used by the product,
so they were not silently deleted during Phase 0.6.

**Release action required:** the project owner must either:

1. provide a documented license or ownership record for these images, or
2. replace them with original or clearly licensed artwork before a public release.

Until then, redistribution rights for these raster assets are unverified. This is
recorded as release blocker `ASSET-01`.

## 6. Audio

Focus Forest ships **no audio files**. All ambient soundscapes are generated at runtime by
procedural PCM synthesis using Android's `AudioTrack`. There is no third-party audio
sample, loop, or recording to attribute.

## 7. Attribution in the App

The current debug build does not contain a dedicated open-source licenses screen. The
notices and license texts are repository documentation. Before a public release,
release engineering should decide whether to ship them as an in-app licenses screen, a
documentation bundle, or another distribution-appropriate notice mechanism. This is a
release-engineering task, not a Phase 0.6 product feature.

## 8. Verification Limits

- Dependency versions were read from the Gradle dependency graph and version catalog.
- License families were identified from the upstream projects and their standard
  licenses; this inventory does not replace a legal review.
- No network, analytics, ads, billing, or cloud SDK is present in the runtime graph.
- The raster artwork remains the only known unresolved licensing item.
