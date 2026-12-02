# Focus Forest

**Grow your focus. Reclaim your time.**

Focus Forest is a strictly offline, local-first native Android digital wellness application built with Kotlin, Jetpack Compose, Material 3, Room, DataStore Preferences, and WorkManager.

## Core Capabilities

- **Monotonic Focus Timer & Pomodoro Chain Mode**: Single focus blocks (`Pomodoro`, `Deep Work`, `Custom Focus`) and intentional rests (`Short Break`, `Long Break`), plus structured multi-round Pomodoro Chains with configurable focus/break durations, long-break cadence, and auto-vs-manual step transitions. Timer state persists across backgrounding, process death, and device reboots via `ClockProvider` monotonic elapsed realtime checks. Phase 0.3 adds a synchronous start guard, conditional timer clearing, remaining-time recovery for persisted chain steps, and cancellation-safe completion workers.
- **Offline Ambient Soundscapes**: Pure procedural PCM DSP audio synthesis (`AndroidAmbientAudioController` backed by `AudioTrack`) for Soft Rain, Forest Wind, Ocean Waves, Hearth Ember, and Deep Focus Hum—zero audio assets downloaded or streamed.
- **Optional Android Usage Insights**: Explicit, plain-language consent flow (`PACKAGE_USAGE_STATS`) and least-privilege `<queries>` launcher discovery (no `QUERY_ALL_PACKAGES`), exact millisecond aggregation including sub-minute apps (`<1m`), distinct `COMPLETE` / `PARTIAL_TODAY` / `ZERO_USAGE` / `UNAVAILABLE` states, daily usage budget tracking, and honest completed-day and 7-day-vs-7-day comparisons (partial today is never compared against finished days).
- **Reusable Routines & Session Context**: Named focus templates reuse the existing timer/chain engines and start in one action from Today, Focus, or the Routines screen. Optional categories, intentions, notes, and reflections are stored locally; completed sessions keep routine/category snapshots so editing or deleting a template never rewrites history. Notes and reflections never affect XP, seeds, trees, achievements, or challenges.
- **Filterable History & Category Insights**: A dedicated bounded history screen with date-range, category, routine, status, and text filters plus a metadata-only reflection editor. Insights adds category/routine breakdowns and average completed-block duration scoped to the selected 7D/30D/90D window with honest sample counts.
- **Independent Weekly Goal**: The daily goal is preserved, and the weekly target is now a separate local preference initialized once from the previous effective intention (`daily × 7`). Set it to 0 to disable the weekly target; later daily-goal edits do not rewrite it.
- **Challenges, Achievements, Botanical Shop & Virtual Forest**: Transactional `RewardAuthority` with `RewardLedgerEntity` deduplication across sessions, deterministic daily/weekly challenges, user-defined custom challenges (with validation, editing, deletion/archiving, and anti-farming daily caps), local challenge history for completed and expired goals, milestone achievements, Leaf Points, and interactive Canvas botanical forest scenes.
- **Forest-First Experience (Phase 0.5)**: The Forest is a deterministic, stage-aware grove that grows from completed focus sessions. Pomodoro plants a pine, Deep Work an oak, and Custom Focus a birch; breaks never plant trees. The screen includes an honest growth summary, grove collection counts, owned environments and decorations, a planting timeline, milestones, and a non-visual text summary for screen readers. Growth thresholds, reward math, and shop costs are documented in [Forest Economy](docs/FOREST_ECONOMY.md).
- **Calm Onboarding, Grouped Settings & Design Tokens (Phase 0.5)**: A three-page, skippable onboarding captures an optional name, daily goal, primary intention, and default focus session without requiring an account, Usage Access, or notifications. Settings is grouped into Appearance, Focus, Goals, Audio, Notifications, Privacy & data, and About, with confirmed destructive actions. Shared spacing, shape, size, and motion tokens plus semantic colors keep light/dark themes and the four botanical skins coherent.
- **Local Privacy & Data Portability**: Zero `INTERNET` permission, `allowBackup="false"`, excluded cloud backup & device transfer rules, privacy-safe share formatting, CSV exports via `FileProvider`, and complete one-tap local reset (`DataManagementRepository.deleteAllLocalData`). Routines, categories, history, notes, reflections, and the weekly goal are stored only in local Room/DataStore storage and are cleared by the same wipe.

## Project Configuration

- **Application ID**: `com.azanahmed.focusforest`
- **Build Namespace**: `com.azanahmed.focusforest` (source packages live under `com/azanahmed/focusforest/`)
- **Min / Compile / Target SDK**: API 26 / API 36.1 / API 36
- **Java / Kotlin Toolchain**: Java 17 bytecode target, JDK 21 for Gradle/tests/CI, Kotlin 2.2.10, AGP 9.1.1, Gradle 9.3.1, Room 2.7.0 (KSP schema export)

## Build & Verification

The repository ships a genuine Gradle wrapper (Gradle 9.3.1 with the official distribution checksum). Use JDK 21:

```bash
JAVA_HOME=/opt/jdk-21 ./gradlew clean test lint assembleDebug --no-build-cache
```

The final Phase 0.6 verification used the same sequence with
`JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64` (JDK 21.0.12.1). The committed wrapper is
required; do not substitute a system Gradle.

Phase 0.5 local verification (JDK 21, committed Gradle 9.3.1 wrapper, `clean` + `--no-build-cache`): **62/62 JVM + Robolectric tests passed**, lint completed with **0 errors / 64 warnings** (dependency-update and pre-existing resource hygiene only), and a debug APK was assembled at **20,675,293 bytes** with SHA-256 `f4c48097ed03d61177b927f6c781b2e0f5b93d96f21cc172e0adee82d6fc7617`. See the [Phase 0.5 report](docs/PHASE_0_5_REPORT.md) for exact results, readiness classifications, and verification limits. The pushed Phase 0.5 branch is verified at `d804df5`; GitHub Actions run [45047253364](https://github.com/AzanAhmed62/Focus-Forest/actions/runs/45047253364) completed successfully.

Phase 0.6 added a physical API 30 validation pass on a **secondary Android user (user 10)** of the OnePlus 6T, leaving user 0 untouched. Executed checks include fresh install, onboarding, update install over existing data, a real Room v2 → v3 upgrade, start/pause/resume, screen lock/background, process death, force-stop distinction, completion/reward-once, API 30 background completion notification, Usage Access deny/grant/revoke, CSV export and share preview, full wipe, font scaling/display size, landscape, split-screen, theme modes, and a performance baseline. Real defects were fixed for large-font header/`Open` clipping, bottom-nav label wrapping, in-process background completion notifications, and CSV share `ClipData`/preview grants. The final clean no-cache run on JDK 21.0.12.1 passed **62/62 tests**, lint **0 errors / 63 warnings**, and assembled a **20,675,293-byte** debug APK with SHA-256 `6a6b4c4580f86276b8e2d1bf90341c46654424b9d41e7bbfa188b336a805f254`; the installed copy on user 10 matched that hash. Gitleaks 8.30.1 found **0 leaks** in the working tree and **0 leaks across 29 commits**; signing material is ignored and no keystore or credential is tracked. The CI trigger includes `phase-0.6/**`, and the pushed branch passed GitHub Actions run [46678730487](https://github.com/AzanAhmed62/Focus-Forest/actions/runs/46678730487) at the final commit `6015472`. The Phase 0.6 raster-art licensing blocker was resolved in Phase 0.7 by replacing `img_onboarding_forest.jpg` and the launcher JPEG/PNG set with original project-authored vector artwork. Remaining gaps at the close of Phase 0.6 were TalkBack/Switch Access, physical audio, Doze/reboot, timer/chain edge cases, several notification scenarios, API 26/API 36, tablet widths, some UI checks, CPU/battery profiling, and the signed release AAB (owner upload key); Phase 0.7 closed the API 30 Doze, reboot-recovery, ambient-audio-focus, and basic TalkBack items, while the signed AAB remains owner-blocked. See the [Phase 0.6 report](docs/PHASE_0_6_REPORT.md), [device matrix](docs/PHASE_0_6_DEVICE_MATRIX.md), and [third-party notices](docs/THIRD_PARTY_NOTICES.md) for the exact status.

Phase 0.7 prepares the first Google Play **internal testing** release on `phase-0.7/release-candidate-preparation`. The unresolved raster artwork was replaced with original vector launcher and onboarding artwork, the legacy launcher PNGs were removed after reference checks, and original Play listing icon/feature-graphic assets were added under `docs/store-assets/`. The release package remains `com.azanahmed.focusforest` with `versionCode 1`, `versionName 1.0.0`, `minSdk 26`, and `targetSdk 36`; release minification stays disabled. The signed AAB is **not yet produced** because no owner upload keystore exists; the build fails closed at `:app:signReleaseBundle` instead of producing an unsigned or fake artifact. The exact key-generation and environment commands are in the [release checklist](docs/RELEASE_CHECKLIST.md). Play policy preparation is in the [privacy policy](docs/PRIVACY_POLICY.md) and [Data Safety worksheet](docs/PLAY_DATA_SAFETY.md); owner-specific placeholders remain. See the [Phase 0.7 release-candidate report](docs/PHASE_0_7_RELEASE_CANDIDATE_REPORT.md) for test results and the internal-testing versus public-production distinction.

## Privacy & Optional Usage Access

- Android `PACKAGE_USAGE_STATS` permission is completely optional; timers, Pomodoro Chains, routines, ambient audio, challenges, history, and forest growth all work without granting it.
- Focus Forest declares zero `INTERNET` permission, `allowBackup="false"`, and least-privilege launcher discovery (`<intent>` filter without `QUERY_ALL_PACKAGES`).
- All records stay in local Room and DataStore storage and can be exported to CSV or permanently erased in Settings.

## Known Limitations & Roadmap

- Physical API 30 QA is now executed on secondary user 10 (fresh install, migration, timer/recovery, notification, Usage Access, CSV, wipe, font/display, landscape/split-screen, themes, performance baseline, Doze completion, reboot recovery, ambient audio focus, and a basic TalkBack journey). Physical API 36 and API 26 QA remain unavailable in this environment.
- TalkBack's basic journey is verified (Today → Focus → timer Pause/Resume → Forest, with labels and a paused-state announcement). Switch Access navigation remains unverified.
- Ambient audio focus behavior is verified on physical API 30 (Soft Rain start/stop, focus ownership, pause during YouTube playback, no auto-resume after permanent focus loss). Audio route changes and long-duration audibility, rapid-tap/chain edge cases, clock/timezone changes, notification reminders/quiet hours/channel disable, CSV no-target chooser, tablet/320dp layouts, 150% font scale, and all paid skins remain deferred device checks.
- The Phase 0.6 launcher/onboarding raster art was replaced in Phase 0.7 with original project-authored vector artwork; `ASSET-01` is resolved. A signed release AAB still requires an owner-controlled upload keystore and the documented environment variables.
- Cloud sync, social challenge rooms, and Google Play Billing entitlements are intentionally deferred to a future server-backed phase. Any such work must first satisfy [Future Backend Boundaries](docs/FUTURE_BACKEND_BOUNDARIES.md); the current app remains local-only.

See the detailed project documentation:
- [Architecture](docs/ARCHITECTURE.md)
- [Privacy & Data Flow](docs/PRIVACY_AND_DATA_FLOW.md)
- [Feature Status](docs/FEATURE_STATUS.md)
- [Testing](docs/TESTING.md)
- [Phase 0.1 Engineering Report](docs/PHASE_0_1_REPORT.md)
- [Phase 0.2 Build Recovery & Device QA Report](docs/PHASE_0_2_REPORT.md)
- [Phase 0.3 Baseline](docs/PHASE_0_3_BASELINE.md)
- [Phase 0.3 Hardening & Feature Report](docs/PHASE_0_3_REPORT.md)
- [Phase 0.4 Baseline](docs/PHASE_0_4_BASELINE.md)
- [Phase 0.4 Focus Workflows & Personalization Report](docs/PHASE_0_4_REPORT.md)
- [Phase 0.5 Baseline](docs/PHASE_0_5_BASELINE.md)
- [Forest Economy](docs/FOREST_ECONOMY.md)
- [Phase 0.5 Forest Experience & Product Polish Report](docs/PHASE_0_5_REPORT.md)
- [Phase 0.6 Baseline](docs/PHASE_0_6_BASELINE.md)
- [Phase 0.6 Device & Validation Matrix](docs/PHASE_0_6_DEVICE_MATRIX.md)
- [Phase 0.6 Device, Accessibility & Release-Readiness Report](docs/PHASE_0_6_REPORT.md)
- [Phase 0.7 Release-Candidate Report](docs/PHASE_0_7_RELEASE_CANDIDATE_REPORT.md)
- [Privacy Policy](docs/PRIVACY_POLICY.md)
- [Play Data Safety Worksheet](docs/PLAY_DATA_SAFETY.md)
- [Release Checklist](docs/RELEASE_CHECKLIST.md)
- [Third-Party Notices](docs/THIRD_PARTY_NOTICES.md)
- [Future Backend Boundaries](docs/FUTURE_BACKEND_BOUNDARIES.md)

