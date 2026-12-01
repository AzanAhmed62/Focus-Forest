# Phase 0.6 Baseline — Device, Accessibility & Release-Readiness Validation

- **Branch:** `phase-0.6/device-accessibility-release-validation`
- **Base commit:** `d804df5825ede9e40ac7f38de45577c4744acc88` (`d804df5`)
- **Base branch:** `phase-0.5/forest-experience-and-product-polish`
- **Room schema:** version 3 (`2.json`, `3.json` exported)
- **Gradle:** 9.3.1 committed wrapper with distribution checksum
- **AGP / Kotlin / Room:** 9.1.1 / 2.2.10 / 2.7.0
- **Baseline local verification:** 62/62 tests, 0 failures, 0 skipped; lint 0 errors / 63 warnings
- **Baseline debug APK:** 20,675,293 bytes, SHA-256 `f4c48097ed03d61177b927f6c781b2e0f5b93d96f21cc172e0adee82d6fc7617`
- **Post-baseline final APK:** 20,675,293 bytes, SHA-256 `6a6b4c4580f86276b8e2d1bf90341c46654424b9d41e7bbfa188b336a805f254` (includes the `e44d5a7` device-QA fixes)

This document records the actual state before Phase 0.6 validation work. It is an audit, not a plan or a claim of device coverage. The physical-device execution that followed the baseline is recorded in §10 and in [PHASE_0_6_REPORT.md](PHASE_0_6_REPORT.md).

## 1. Repository and Branch State

| Item | Verified value |
| :--- | :--- |
| Working tree at baseline | clean |
| Current branch | `phase-0.6/device-accessibility-release-validation` |
| Phase 0.5 remote branch | `phase-0.5/forest-experience-and-product-polish` |
| Phase 0.5 remote HEAD | `d804df5825ede9e40ac7f38de45577c4744acc88` |
| Phase 0.5 remote relation | seven commits ahead of Phase 0.4, zero behind |
| Phase 0.4 base | `f9847b570533a6d68b4a0c379af2137f1c24dd16` |
| `main` | untouched |
| Force-push / reset / history rewrite | none |

Phase 0.6 changes are confined to this branch. No merge into `main` was performed.

## 2. Remote Phase 0.5 CI

The Phase 0.5 push-triggered workflow completed successfully on the verified commit.

| Item | Value |
| :--- | :--- |
| Workflow | `Android CI` / `android-ci.yml` |
| Run ID | `45047253364` |
| URL | https://github.com/AzanAhmed62/Focus-Forest/actions/runs/45047253364 |
| Event | `push` |
| Head SHA | `d804df5825ede9e40ac7f38de45577c4744acc88` |
| Job | `Build, test, lint and assemble` |
| Result | `completed` / `success` |
| Started | 2026-11-22T17:03:25Z |
| Completed | 2026-11-22T17:10:04Z |

`gh` is not installed in this environment. The run and job were read from the public GitHub Actions API, not fabricated. This is the first verified remote CI result for the Phase 0.5 branch; the historical Phase 0.5 report was written before the push and is updated with a post-push addendum rather than rewritten.

## 3. Toolchain

| Item | Value |
| :--- | :--- |
| JDK | Eclipse Temurin OpenJDK **21.0.8+9-LTS** |
| Gradle | **9.3.1** via committed wrapper |
| Wrapper checksum | `distributionSha256Sum=b266d5ff6b90eada6dc3b20cb090e3731302e553a27c5d3e4df1f0d76beaff06` |
| Android Gradle Plugin | **9.1.1** |
| Kotlin plugin | **2.2.10** (Gradle-embedded Kotlin 2.2.21) |
| Java / Kotlin bytecode | **17** |
| compileSdk | **36.1** |
| targetSdk | **36** |
| minSdk | **26** |
| Room | **2.7.0**, database version **3** |
| Migrations | `MIGRATION_1_2`, `MIGRATION_2_3` |
| Robolectric | **4.16.1**, `@Config(sdk = [36])` |
| Application ID / namespace | `com.azanahmed.focusforest` |
| Version | versionCode 1, versionName 1.0.0 |

## 4. Build and Test Baseline

The final clean verification used JDK 21, the committed wrapper, `clean`, and `--no-build-cache`.

| Check | Result |
| :--- | :--- |
| `./gradlew --version` | Gradle 9.3.1; Launcher JVM 21.0.8; Linux amd64 |
| `./gradlew clean` | **BUILD SUCCESSFUL** |
| `:app:testDebugUnitTest` | **62/62 passed**, 0 failed, 0 errors, 0 skipped |
| `:app:lintDebug` | **0 errors, 63 warnings** |
| `:app:assembleDebug` | **BUILD SUCCESSFUL** |
| Debug APK | 20,675,293 bytes |
| APK SHA-256 | `f4c48097ed03d61177b927f6c781b2e0f5b93d96f21cc172e0adee82d6fc7617` |
| APK signer | `CN=Android Debug, O=Android, C=US` |
| Signer certificate SHA-256 | `14c10d3d77f211f96b84a308f41ccd209b72f46f3f285816e9eb8873f4e11efc` |

The 63 lint warnings are dependency-update notices, launcher-icon hygiene, and pre-existing unused resources. There are no lint errors and no correctness, security, manifest, or changed-Kotlin-source warnings.

After the device-QA fixes in `e44d5a7`, the final clean no-cache run on 2026-12-01
(JDK 21.0.12.1) again passed **62/62 tests** and **lint 0 errors / 63 warnings**. The final
debug APK is **20,675,293 bytes** with SHA-256
`6a6b4c4580f86276b8e2d1bf90341c46654424b9d41e7bbfa188b336a805f254`. The installed copy
on user 10 was pulled back and matched that hash exactly. The baseline APK hash above is
retained because it identifies the pre-fix artifact.

### Test suites

| Suite | Tests |
| :--- | ---: |
| `DomainEnginesTest` | 13 |
| `TimerWorkerAndChainTest` | 12 |
| `PersistenceAndExportTest` | 7 |
| `FocusContextWorkflowTest` | 5 |
| `RoomMigrationAndLedgerTest` | 5 |
| `FocusTimerEngineTest` | 3 |
| `UsageAnalyticsEngineTest` | 3 |
| `OnboardingViewModelTest` | 3 |
| `ForestScreenTest` | 2 |
| `SettingsViewModelTest` | 2 |
| `AndroidUsageStatsGatewayTest` | 2 |
| `FocusViewModelCompletionTest` | 1 |
| `NotificationHelperTest` | 1 |
| `FocusForestUiTest` | 1 |
| `ExampleUnitTest` + `ExampleRobolectricTest` | 2 |
| **Total** | **62** |

The repository also contains one instrumentation test, `ExampleInstrumentedTest`, which only checks the application package. It was not executed because no emulator or connected device was available for `connectedDebugAndroidTest`.

## 5. Device and Emulator Inventory

### Physical device observed during the phase

| Item | Value |
| :--- | :--- |
| Model | OnePlus 6T (`ONEPLUS A6010`) |
| Manufacturer | OnePlus |
| Android | 11 / API 30 |
| Security patch | 2021-11-01 |
| Display | 1080 × 2340, physical density 450, override 420 |
| Connection | USB/ADB, later disconnected |
| Installed app | `com.azanahmed.focusforest` 1.0.0 debug, versionCode 1 |
| App data | approximately 0.9 MB; existing profile and starter routines |
| First install | 2026-11-21 15:16:32 |
| Last update | 2026-11-22 21:54:22 |

The physical device contained real user data. Its app data was backed up before testing to `/tmp/opencode/ff-device-backup/data.tar` (900,608 bytes). No destructive test was run against that installation.

A non-destructive smoke check was captured while the device was connected:

- `am force-stop` then cold `am start -W` completed with **TotalTime 2474 ms**.
- The Today screen loaded with the existing profile (`Azan`), pinned routines, weekly intention, challenge, and navigation chrome.
- No data was cleared, migrated, or overwritten.

### Emulator and SDK inventory

| Item | Value |
| :--- | :--- |
| Emulator binary | `/home/aizen/Android/Sdk/emulator/emulator` |
| Emulator revision | **37.2.13** (`source.properties`) |
| AVDs | **none** (`emulator -list-avds` empty) |
| System images | API 28 and API 30 directories exist but contain **no image files**; API 26 and API 36 images are **not installed** |
| `package.xml` | emulator package metadata is zero bytes; system-image directories are empty |
| KVM | `/dev/kvm` present and usable; `emulator -accel-check` reports KVM usable |
| CPU / RAM | 4 CPUs; 7.6 GiB total RAM |
| Free disk at baseline | approximately **8.2 GiB** on `/` |
| Build tools | 33.0.1, 34.0.0, 35.0.0, 36.0.0, 36.1.0, 37.0.0-rc1 |
| Platforms | 30 through 36.1 |
| NDK | 28.2 |
| ADB | 1.0.41 (platform-tools 37.0.1) |

### Image-download constraint

An API 36 `default;x86_64` system image (`844,217,077` bytes, SHA-1 `829c076e8ff448a336097ae25a355b495ba36e2c`) was selected from the official Google repository. The SDK installer stalled at 202 MB, and direct Google downloads ran at roughly 20–115 KB/s with frequent connection resets. A resumable parallel-range download was attempted; it did not complete reliably in the available window. API 36 emulator testing is therefore **BLOCKED**, not passed or inferred from Robolectric.

API 26 image testing was not attempted after the API 36 transfer proved impractical, to avoid filling the remaining disk and blocking the build workspace. It is classified **BLOCKED**.

At baseline, no tablet AVD or secondary Android user was available, and the physical device disconnected from USB before the device-test matrix could run; reconnection did not succeed. Later in the phase, the device reconnected and secondary user 10 (`FocusForestTest`) was created for destructive testing. See §10.

## 6. Security Baseline

### Signing protection

`.gitignore` now excludes:

```gitignore
# Android signing material
*.jks
*.keystore
key.properties
my-upload-key.jks
debug.keystore

# Local secrets
/.env
.env
.env.*
!.env.example
```

Verified:

- no `*.jks`, `*.keystore`, `key.properties`, `.env`, private key, token, or credential file is tracked;
- `debug.keystore` is present locally but untracked and ignored;
- `my-upload-key.jks` is absent;
- the release signing configuration reads `KEYSTORE_PATH`, `STORE_PASSWORD`, and `KEY_PASSWORD` from the environment and defaults to an absent `my-upload-key.jks`, so a release build fails safely without credentials;
- debug signing is independent and uses the local `debug.keystore`;
- CI generates an ephemeral debug keystore and does not use production signing secrets.

### Secret scan

Gitleaks **8.30.1** was run twice:

| Scope | Commits / bytes | Findings |
| :--- | :--- | ---: |
| Working tree | current checkout | **0** |
| Full Git history (`--all`) | 29 commits, ~1.5 MB | **0** |

No secret values were printed. The historical filename review found only `.env.example`, which contained a placeholder Gemini key comment and no usable credential; it was deleted in Phase 0.6 because the unused secrets plugin was removed. No credential was found in history.

### Manifest baseline

Merged debug manifest:

- `minSdkVersion 26`, `targetSdkVersion 36`, `versionCode 1`, `versionName 1.0.0`;
- permissions: `PACKAGE_USAGE_STATS`, `POST_NOTIFICATIONS`, `WAKE_LOCK`, `RECEIVE_BOOT_COMPLETED`, `FOREGROUND_SERVICE`, and the AndroidX `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`;
- **no `INTERNET`**, **no `ACCESS_NETWORK_STATE`**, **no `QUERY_ALL_PACKAGES`**;
- `<queries>` limited to `MAIN` + `LAUNCHER` intent;
- `android:allowBackup="false"`, with `backup_rules.xml` and `data_extraction_rules.xml` excluding database, shared preferences, files, and external storage;
- `MainActivity` exported for the launcher intent (required);
- `FileProvider` non-exported, `grantUriPermissions="true"`, cache-only `exports/` path;
- `androidx.startup.InitializationProvider` non-exported;
- WorkManager services/receivers are library components; `SystemJobService` is protected by `BIND_JOB_SERVICE`; `DiagnosticsReceiver` and `ProfileInstallReceiver` are protected by `android.permission.DUMP`;
- `PreviewActivity` and `androidx.activity.ComponentActivity` are debug-only because they come from `debugImplementation` Compose tooling/test-manifest dependencies.

The debug APK is not a production release artifact and is not claimed to be one.

## 7. Dependency and Build-Tooling Baseline

Active runtime dependencies are limited to AndroidX Compose/Material 3, Activity Compose, Core KTX, DataStore Preferences, Lifecycle, Navigation Compose, Room runtime/KTX, WorkManager, Kotlin coroutines, and kotlinx.serialization JSON. The following are commented out and do not ship: Firebase, Coil, Retrofit/OkHttp/Moshi, Play Services Location, CameraX, Credentials, Google ID, Accompanist Permissions, and Firebase App Check.

The unused Maps Secrets Gradle plugin and its `.env.example` placeholder were removed in Phase 0.6. The Google Services plugin remains declared with `apply false` but is not applied; there is no `google-services.json` and no Firebase dependency in the APK. No dependency was upgraded.

## 8. Asset and License Baseline

| Asset | Use | License status |
| :--- | :--- | :--- |
| `res/font/fraunces.ttf` | Display/headline font | SIL OFL 1.1; copyright 2018 The Fraunces Project Authors |
| `res/font/plus_jakarta_sans.ttf` | Body font | SIL OFL 1.1; copyright 2020 The Plus Jakarta Sans Project Authors |
| `res/font/jetbrains_mono.ttf` | Numeric/monospace font | SIL OFL 1.1; copyright 2020 The JetBrains Mono Project Authors |
| `res/drawable/img_onboarding_forest.jpg` | Onboarding illustration | **Provenance/license not documented**; no metadata or repository record |
| `res/drawable/ic_launcher_art.jpg` | Adaptive launcher foreground art | **Provenance/license not documented**; no metadata or repository record |
| Launcher PNGs | Legacy launcher icons | Derived from the launcher art; same unresolved provenance |
| Audio assets | None | All soundscapes are procedural `AudioTrack` synthesis |
| Vector drawables/icons | UI | Project-authored vectors and Material Icons (Apache 2.0) |

The fonts' upstream OFL texts and the Apache 2.0 text are recorded under `docs/licenses/`. The raster artwork is used by the product and cannot be silently deleted; its rights must be confirmed by the project owner or the artwork replaced before a public release. This is a release-engineering blocker, not a build failure.

## 9. Verification Limits at Baseline

- No API 26, API 30, API 36, tablet, or foldable emulator was usable.
- The physical API 30 device disconnected before the installation, migration, timer, Doze, reboot, audio, notification, Usage Access, CSV/share, wipe, TalkBack, font-scale, adaptive-layout, and performance matrix could run.
- Robolectric SDK 36 tests exercise logic and Compose semantics, not real rendering, touch, audio routing, Doze, or OEM behavior.
- The Phase 0.3 APK is built and ready for a real v2 → v3 upgrade test, but no isolated target was available.
- API 36 behavior is reviewed statically from the merged manifest and source; it is not device-verified.
- The debug APK is not a release APK; no production keystore was requested or used.

All unexecuted device checks are classified `BLOCKED` or `NOT RUN` in [PHASE_0_6_DEVICE_MATRIX.md](PHASE_0_6_DEVICE_MATRIX.md).

> **Status note:** this section records the state at baseline. The physical-device items
> listed here were executed later on secondary user 10; see §10 for the addendum and
> [PHASE_0_6_REPORT.md](PHASE_0_6_REPORT.md) for the results.

## 10. Post-Baseline Execution Addendum (2026-11-29 to 2026-12-01)

This addendum records what changed after the baseline audit. It does not rewrite the
historical baseline statements above.

### Environment

- The OnePlus 6T reconnected over ADB (serial `7cdf8c61`) and remained available for the
  physical matrix.
- Secondary user 10 (`FocusForestTest`) was created for destructive testing. User 0's
  app and data were backed up (900,608 bytes) and verified intact after the secondary-user
  work.
- The device was on Android 11 / API 30. No API 26 or API 36 image/AVD became usable, and
  no tablet AVD existed.

### Executed physical coverage

- Fresh install on user 10; onboarding with `QA Tester` (75 min/day, `Focused Work`,
  default `Deep Work`); starter routines/categories and an honest empty forest.
- Update install over existing user 10 data; profile, XP, routines, and history preserved.
- Real Room v2 → v3 upgrade from the Phase 0.3 APK (`1cd46b1a…`): profile, goal, XP,
  streak, forest, and theme preserved; XP stayed 50 immediately after upgrade; a
  post-migration session took XP to 105 (+10 session, +45 challenge), forest to 2 trees,
  seeds to 4; no duplicate credit.
- Timer start/pause/resume, screen lock/background, process death, force-stop distinction,
  and completion/reward-once.
- API 30 background completion notification: id 1001, channel `focus_session_complete`,
  importance 3, correct title/text, worker `SUCCESS`, no duplicate reward.
- Usage Access denied/unavailable, grant/refresh (`Monitored (0)`), and revoke.
- CSV export: Sessions 1,100 bytes / 8 lines; Daily Stats 204 bytes / 5 lines; correct
  headers/timestamps/rewards/aborted zeros; FileProvider probe read; share-sheet preview
  after the `ClipData` fix.
- Full wipe on user 10: onboarding returned; name/goal/intention reset; no posted
  notifications; no pending user-10 alarms/jobs; empty Today/Forest/Challenges/Insights/
  History after re-onboarding; user 0 intact.
- Font scale 1.3×/2.0×, display size 480/540 dpi (restored to 450), phone landscape,
  split-screen, and Follow System/Light/Dark theme modes.
- Performance baseline: PSS ~120,968 KB, RSS ~228,592 KB; 1,440 frames, 215 janky
  (14.93%), 50th 10 ms, 90th 20 ms, 95th 42 ms, 99th 109 ms; cold start 2474 ms observed
  earlier.

### Defects fixed during execution

- `UI-01`..`UI-04`: large-font greeting/gear/`Open` clipping and bottom-nav label wrapping;
  accepted nav-label ellipsis limitation `LIM-01`.
- `NOTIF-01`: in-process background completion now posts the completion alert.
- `CSV-02`: share intent now carries `ClipData` so API 30+ previews/grants work.
- `TEST-01`: forest UI test no longer closes Room during an asynchronous equip.

All fixes are in commit `e44d5a7`. The final clean run passed 62/62 tests; lint remained
0 errors / 63 warnings.

### Still unexecuted or blocked

TalkBack/Switch Access, audio, Doze, reboot, rapid-tap/chain edge cases, clock/timezone,
reminders/quiet hours/channel disable, API 33+ notifications, API 26, API 36, tablet widths,
320dp, 150% font, all paid skins, CSV no-target/device Unicode, post-migration
note/reflection editing, warm start, CPU/battery profiling, onboarding skip, and Phase 0.6
remote CI. Raster asset licensing (`ASSET-01`) remains a release blocker.

See [PHASE_0_6_DEVICE_MATRIX.md](PHASE_0_6_DEVICE_MATRIX.md) for per-row status and
[PHASE_0_6_REPORT.md](PHASE_0_6_REPORT.md) for the readiness assessment.
