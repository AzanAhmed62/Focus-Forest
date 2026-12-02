# Focus Forest — Phase 0.6 Device, Accessibility & Release-Readiness Report

## 1. Executive Summary

Phase 0.6 validated Focus Forest on the available physical Android device, closed real
defects found during that pass, and re-ran the build, automated tests, lint, security
checks, and release-readiness documentation. The physical work was performed on a
**secondary Android user (user 10, `FocusForestTest`)** on the OnePlus 6T. The primary
user 0 installation and its data were left intact and were checked after the secondary
user was uninstalled, reinstalled, migrated, and wiped.

What was established:

- The Phase 0.5 branch is verified remotely at
  `d804df5825ede9e40ac7f38de45577c4744acc88`; GitHub Actions run `45047253364`
  completed successfully.
- Phase 0.6 is based on that commit and contains focused security, CI-trigger,
  build-tooling, device-QA defect, and documentation changes. No timer, database, reward,
  privacy, or product behavior was redesigned beyond the real defects listed below.
- A final clean, no-build-cache run on JDK 21.0.12.1, Gradle 9.3.1, and the committed
  wrapper passed: **62/62 tests**, **0 failures, 0 errors, 0 skipped**, **lint 0 errors /
  63 warnings**, and a debug APK of **20,675,293 bytes** with SHA-256
  `6a6b4c4580f86276b8e2d1bf90341c46654424b9d41e7bbfa188b336a805f254`.
  The APK installed on user 10 was pulled back and matched that SHA-256 exactly.
- Gitleaks 8.30.1 found **0 leaks** in the working tree and **0 leaks across 29 commits**
  of history at scan time. Signing material is ignored; no signing key or credential is
  tracked.
- The merged debug manifest still has **no `INTERNET`, no `ACCESS_NETWORK_STATE`, and no
  `QUERY_ALL_PACKAGES`**; backup is disabled; the `FileProvider` is non-exported and
  cache-only.
- Fresh install, onboarding, starter data, update install, real Room v2 → v3 migration,
  start/pause/resume, screen lock/background, process death, force-stop distinction,
  completion/reward-once, background completion notification, Usage Access
  deny/grant/revoke, CSV export and share preview, full wipe, font scaling, display size,
  landscape, split-screen, theme modes, and a performance baseline were executed on the
  physical API 30 device.
- Real defects were found and fixed: large-font header clipping, greeting truncation,
  in-progress `Open` collapse, bottom-nav label wrapping, missing in-process background
  completion notification, and a CSV share-sheet `ClipData`/preview failure. A flaky
  forest UI test teardown race was also fixed.

What remains unverified or blocked:

- TalkBack and Switch Access passes were not executed; Switch Access availability was not
  confirmed. TalkBack behavior is **not claimed as verified**.
- Audio audibility/focus/route behavior, Doze, reboot, rapid-tap/chain transitions,
  clock/timezone changes, notification reminders/quiet-hours/channel-disable, and the
  CSV no-target chooser were not executed on the device.
- No API 26 or API 36 runtime test was executed. No usable image/AVD existed.
- Tablet/medium/expanded adaptive layouts were not executable; only phone landscape and
  split-screen were verified. 320dp compact width and the four paid botanical skins were
  not fully exercised.
- The onboarding skip path, 150% font scale, warm-start timing, CPU/battery profiling, and
  post-migration note/reflection editing were not separately executed.
- The onboarding and launcher raster images still have no documented provenance or
  license. This is release blocker `ASSET-01`.
- The Phase 0.6 branch has not been pushed, so no Phase 0.6 remote CI run exists.

Phase 0.6 is therefore **substantially executed but not a release sign-off**. The
project can enter release engineering on build, security, automated-test, and core
physical-device grounds, but it must not be called release-ready or shipped until the
remaining accessibility, audio, Doze/reboot, API 26/36, tablet, and asset-licensing gaps
are resolved.

## 2. Branch and Commits

| Item | Value |
| :--- | :--- |
| Working branch | `phase-0.6/device-accessibility-release-validation` |
| Base commit | `d804df5825ede9e40ac7f38de45577c4744acc88` |
| Base branch | `phase-0.5/forest-experience-and-product-polish` |
| Phase 0.4 base | `f9847b570533a6d68b4a0c379af2137f1c24dd16` |
| `main` | untouched |
| Force-push / reset / history rewrite | none |
| Merge into `main` | none |
| Push of Phase 0.6 | not performed; exact command provided in the handoff |

Commits on the branch before the documentation commit:

- `5776397` — `fix: protect local signing credentials from git`
- `53aa864` — `ci: run Android checks on phase 0.6 branches`
- `445c5f4` — `chore: remove unused secrets build tooling` (delete `.env.example`)
- `3a5c1b7` — `chore: remove unused secrets build tooling` (remove plugin declarations)
- `e44d5a7` — `fix: resolve Phase 0.6 device QA defects`
- final documentation commit — baseline addendum, matrix, report, notices, and doc updates

No empty or misleading commit was created.

## 3. Remote CI Status

| Item | Value |
| :--- | :--- |
| Workflow | `Android CI` / `.github/workflows/android-ci.yml` |
| Phase 0.5 run ID | `45047253364` |
| Phase 0.5 URL | https://github.com/AzanAhmed62/Focus-Forest/actions/runs/45047253364 |
| Phase 0.5 head SHA | `d804df5825ede9e40ac7f38de45577c4744acc88` |
| Phase 0.6 run ID | `46678730487` |
| Phase 0.6 URL | https://github.com/AzanAhmed62/Focus-Forest/actions/runs/46678730487 |
| Phase 0.6 head SHA | `60154722097beb33f09e008e674ec945865af772` |
| Event | `push` |
| Job | `Build, test, lint and assemble` |
| Phase 0.6 result | `completed` / `success` |
| Phase 0.6 started | 2026-12-01T15:24:40Z |
| Phase 0.6 duration | 6m49s |

The Phase 0.6 branch is pushed, and the push-triggered workflow completed successfully
at the exact final commit recorded above. The earlier draft of this report correctly
said the branch had not yet been pushed; it was updated after the push and after the run
was inspected with `gh run view`. A successful local build is still not treated as a
substitute for remote CI; the run above is the remote evidence.

The Phase 0.7 workflow trigger includes `phase-0.7/**`; the Phase 0.7 result is recorded
in [PHASE_0_7_RELEASE_CANDIDATE_REPORT.md](PHASE_0_7_RELEASE_CANDIDATE_REPORT.md).

## 4. Toolchain

| Item | Value |
| :--- | :--- |
| JDK (final verification) | Eclipse Temurin OpenJDK **21.0.12.1+1** |
| JDK (baseline) | Eclipse Temurin OpenJDK 21.0.8+9-LTS |
| Gradle | **9.3.1** via committed wrapper |
| Wrapper checksum | `b266d5ff6b90eada6dc3b20cb090e3731302e553a27c5d3e4df1f0d76beaff06` |
| Android Gradle Plugin | **9.1.1** |
| Kotlin plugin | **2.2.10** (Gradle-embedded Kotlin 2.2.21) |
| Java/Kotlin bytecode | **17** |
| compileSdk / targetSdk / minSdk | **36.1 / 36 / 26** |
| Room | **2.7.0**, database version **3** |
| Migrations | `MIGRATION_1_2`, `MIGRATION_2_3` |
| Robolectric | **4.16.1**, `@Config(sdk = [36])` |
| Application ID / namespace | `com.azanahmed.focusforest` |
| Version | versionCode 1, versionName 1.0.0 |

## 5. Device and Test Environment

### Physical device

| Item | Value |
| :--- | :--- |
| Model | OnePlus 6T (`ONEPLUS A6010`) |
| Android | 11 / API 30 |
| Security patch | 2021-11-01 |
| Serial | `7cdf8c61` |
| Display | 1080 × 2340; physical density 450 |
| Test target | Secondary user 10 (`FocusForestTest`) |
| Primary user | User 0 left intact; app and data verified present |
| QA window | 2026-11-29 to 2026-12-01 |
| Final installed app | `com.azanahmed.focusforest` 1.0.0 debug, versionCode 1 |

The primary user's app data was backed up before any work
(`/tmp/opencode/ff-device-backup/data.tar`, 900,608 bytes). Destructive testing used user
10 only. `run-as` can inspect only user 0's app data in this environment, so user 10
evidence was collected through UI dumps, notification dumps, logcat, CSV probe reads, and
ADB package/job/alarm inspection.

### Emulators and SDK

| Item | Value |
| :--- | :--- |
| Emulator | `/home/aizen/Android/Sdk/emulator/emulator`, revision 37.2.13 |
| AVDs | **none** |
| System images | API 28/30 directories exist but contain no usable ABI image; API 26/36 images not installed |
| KVM | present and usable |
| CPU / RAM | 4 CPUs; 7.6 GiB |
| Build tools | 33.0.1, 34.0.0, 35.0.0, 36.0.0, 36.1.0, 37.0.0-rc1 |
| Platforms | 30 through 36.1 |
| NDK | 28.2 |

The API 36 image download stalled and was unreliable; no AVD was created. API 26 was not
attempted after that transfer proved impractical. No tablet AVD was available. API 26,
API 36, and tablet-width testing are therefore **BLOCKED**, not passed or inferred from
Robolectric.

## 6. Build and Automated Verification

Final command, run on 2026-12-01:

```bash
JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 \
  ./gradlew clean test lint assembleDebug --no-build-cache --max-workers=2
```

Result: **BUILD SUCCESSFUL** in 11m 17s.

| Check | Result |
| :--- | :--- |
| Tests | **62/62 passed**, 0 failed, 0 errors, 0 skipped |
| Lint | **0 errors, 63 warnings** |
| Debug APK | **20,675,293 bytes** |
| APK SHA-256 | `6a6b4c4580f86276b8e2d1bf90341c46654424b9d41e7bbfa188b336a805f254` |
| APK signer | `CN=Android Debug, O=Android, C=US` |
| Signer SHA-256 | `14c10d3d77f211f96b84a308f41ccd209b72f46f3f285816e9eb8873f4e11efc` |
| Installed APK hash | Matched the host APK exactly after `adb pull` |

The baseline Phase 0.6 APK (`f4c48097…`) was built before the device-QA fixes. The final
APK differs because it includes the fixes in `e44d5a7`; it is no longer byte-identical to
the Phase 0.5 artifact.

One full-suite run initially failed with `UncaughtExceptionsBeforeTest` in
`ForestScreenTest`. The leak was a test teardown race: the test closed the in-memory Room
database while an asynchronous equip transaction was still running. The test now waits
for the visible `Grove setting updated.` snackbar before teardown. The corrected suite
passed repeatedly, including the final clean run.

There was also an environment-level full-suite stall while two idle Gradle daemons held
~2.5 GB and the host was swapping. Stopping the daemons and rerunning with a bounded
worker count completed in 1m 52s (tests only) and 11m 17s (clean test/lint/assemble).
No test was skipped.

## 7. Fresh Install and Onboarding

**Status: PASS (user 10).**

- The final APK installed cleanly on user 10 and launched into onboarding.
- A first pass completed onboarding with `QA Tester`, a 75 min/day goal, `Focused Work`
  intention, and `Deep Work` as the default session. Starter routines and categories were
  seeded, and Today/Forest opened honestly empty.
- A second pass after the full wipe completed onboarding with `Final QA` and the default
  50 min goal. The empty state showed `0 / 50 min`, `0 XP`, `0 days`, 0 trees, 0 seeds,
  0 Leaf Points, 0 challenge progress, empty Insights, and an empty history.
- The onboarding skip path was **not executed** (`INST-02S`, NOT RUN).

## 8. Update Install

**Status: PASS (user 10).**

`adb install -r --user 10` over the existing profile, XP, routines, and history preserved
the profile, XP, routines, and history. The app opened normally after the update.

## 9. Room v2 → v3 Real Upgrade

**Status: PASS (user 10).**

Preparation and execution:

- Phase 0.3 was installed from the rebuilt v2 APK:
  `/tmp/opencode/focus-forest-phase03/app/build/outputs/apk/debug/app-debug.apk`,
  21,050,697 bytes, SHA-256
  `1cd46b1a0a7715ec1e32768ffb0be8a0ed101dc877662ac11371c1f7f8a3ab39`.
- Representative v2 data was created: `Migration QA`, 5/50 min, 50 XP, 1-day streak,
  1 Silver Birch, Warm Cream Light theme.
- The final Phase 0.6 APK was installed in place over v2 without clearing data.
- The v3 app started, migrated, and preserved the profile, goal, XP, streak, forest, and
  theme. XP stayed at 50 immediately after the upgrade, so migration did not re-credit
  rewards.
- A post-migration 5-minute Custom Focus session completed once: 10/50 min, 105 XP.
  The +55 XP is exactly the +10 session reward plus the +45 `Steady Cadence` challenge.
  Forest reached 2 trees and 4 seeds, matching 1 migrated tree + 1 new tree and 1 migrated
  seed + 1 session seed + 2 challenge seeds.
- Challenge progress reset on the next local day (2026-12-01), which is expected; the
  reward arithmetic and forest ledger confirmed the completed-day award.
- The v3 session, challenge, forest, CSV, and wipe paths all worked.
- The isolated note/reflection editor was **not separately exercised after migration**
  (`MIG-05`, NOT RUN).

No duplicate credit, crash, or data loss was observed.

## 10. Timer and Session Recovery

**Status: PASS for the executed scenarios; remaining scenarios NOT RUN.**

| Scenario | Result |
| :--- | :--- |
| TIM-01 start/pause/resume | PASS — monotonic countdown; navigation did not reset it |
| TIM-02 screen lock/background/return | PASS — timer continued and reconciled on return |
| TIM-03 process death (`am kill`) | PASS — timer recovered; no duplicate completion/reward |
| TIM-04 force-stop distinction | PASS — stopped-state behavior matched documentation; no fabricated completion |
| TIM-05 completion and reward once | PASS — one completion, one reward, correct notification |

Not executed on the device:

- TIM-06 rapid pause/resume taps
- TIM-07/08 short and long Pomodoro chains
- TIM-09 auto vs manual transitions
- TIM-10 chain abort/final completion
- TIM-11 stale/duplicate worker race
- TIM-12 clock forward/backward/timezone changes

These remain `NOT RUN`. Automated timer/worker/chain tests pass, but they are not a
substitute for the device rows.

## 11. Doze and Reboot

**Status: NOT RUN.**

No `dumpsys deviceidle force-idle` test was run. No reboot test was run for an active
timer, an expired deadline, or an active chain. The app does not request a
battery-optimization exemption and does not use exact alarms; the timer's authoritative
state is persisted, but notification delay and recovery under Doze/reboot remain
unmeasured.

## 12. Audio

**Status: NOT RUN on device; static/automated coverage only.**

The static review remains as documented: procedural `AudioTrack` synthesis, no audio
assets or microphone permission, audio-focus handling, becoming-noisy pause, one synthesis
loop, and release in `finally`. No physical speaker, headphone, Bluetooth, call
interruption, silent-mode, screen-off, or process-death audio test was executed. Audio
audibility and route behavior are **not verified**.

## 13. Notifications

**Status: PASS for API 30 background completion; other scenarios NOT RUN/BLOCKED.**

The executed completion test on user 10 produced:

- notification id `1001`;
- channel `focus_session_complete`, importance 3;
- title `Custom Focus complete`;
- text `You finished 5 minutes (+10 XP, +1 seeds).`;
- worker result `SUCCESS`;
- no duplicate reward.

The in-process background completion path was a real defect: the ticker could finish a
session while the process was alive in the background, and the scheduled worker then saw
no active timer. `FocusViewModel` now posts the completion notification itself when the
app is not foreground and the reward was not a duplicate. The notification above verifies
the fix.

Not executed or blocked:

- reminders, quiet-hours gating, and channel-disable behavior on API 30 (`NOT-02R`, NOT
  RUN);
- API 26 channel/notification behavior (`NOT-01`, BLOCKED);
- API 33+ permission deny/grant/revoke (`NOT-03`, BLOCKED);
- API 36 notification behavior (`NOT-04`, BLOCKED).

## 14. Usage Access

**Status: PASS for deny/grant/revoke on API 30.**

- With access denied, the app showed the honest `Usage Access is not enabled` state and
  core focus remained usable.
- Granting access through `appops` plus the disclosure flow changed the state to
  `Monitored (0)`; no fabricated usage was shown.
- Revoking access and refreshing returned to the unavailable state (`USE-01`, `USE-02`).

The manifest still has no `QUERY_ALL_PACKAGES` (`USE-03`, PASS static).

## 15. CSV and Share Sheet

**Status: PASS for export and share preview; Unicode-on-device and no-target NOT RUN.**

On user 10:

- Sessions CSV: **1,100 bytes / 8 lines**.
- Daily Stats CSV: **204 bytes / 5 lines**.
- Headers, timestamps, rewards, and aborted-session zero rewards were correct.
- A local probe could read the `FileProvider` URI with the temporary grant.
- The Android 11+ share-sheet preview initially threw `SecurityException`. The real
  defect was fixed by setting `ClipData` in `CsvExporter.buildShareCsvIntent` in addition
  to `EXTRA_STREAM` and `FLAG_GRANT_READ_URI_PERMISSION`; the preview then opened.
- `PersistenceAndExportTest` now asserts the ClipData item and grant flag.

Not executed:

- Unicode/quotes/newlines in a device-created CSV (`CSV-01U`, NOT RUN; automated coverage
  exists);
- no-compatible-target chooser (`CSV-03`, NOT RUN because the device has share targets).

## 16. Full Data Deletion

**Status: PASS (user 10).**

Settings → `Delete All Local Data` → `Delete Everything` was executed after the migration
and post-migration session.

Observed:

- Onboarding returned immediately.
- The display name, goal, and intention were reset to defaults; the previous `Migration QA`
  values were not retained.
- No posted notification records for the package remained.
- No pending user-10 alarms or jobs remained in `dumpsys alarm` / `dumpsys jobscheduler`
  (the aggregate dumps still contain user 0's intact install and OS bookkeeping).
- Cached CSV exports are deleted by `deleteAllLocalData`; the export path is
  `cache/exports/`.
- Notification channels remain registered as OS configuration after an in-app wipe. They
  are not user data and are reused by later sessions; this is documented, not presented as
  a failure.
- Completing onboarding after the wipe produced a fully empty state: 0/50 min, 0 XP,
  0 days, 0 trees, 0 seeds, 0 Leaf Points, 0 challenge progress, empty Insights, and empty
  history.
- User 0's package and data remained intact.

The wipe code path is code-reviewed and device-executed; no SQLite inspection was possible
for user 10 because `run-as` targets user 0 only. The empty UI state, reset preferences,
and absence of jobs/notifications are the evidence used.

## 17. Accessibility

**Status: NOT RUN for TalkBack/Switch Access; static semantics remain.**

The TalkBack package is installed, but the gesture/speech pass through onboarding, Today,
focus, routines, timer, chain, Forest, Shop, Insights, History, Settings, Privacy, dialogs,
CSV, and delete confirmation was not executed. Logical focus order, duplicate
announcements, dialog focus, Switch Access, and Accessibility Scanner/ATF were not
verified. TalkBack behavior is **not claimed as verified**.

Static/automated coverage still confirms the explicit spoken-duration semantics, the
forest non-visual summary, headings, labels, and test tags. The font/display/landscape
work below was executed but is not a substitute for assistive-technology testing.

## 18. Font Scaling and Display Size

**Status: PASS for 1.3× and 2.0×; 1.5× NOT RUN.**

- At 1.3× and 2.0×, the Settings gear remained fully visible, the greeting wrapped to two
  lines without hiding the icons, and the in-progress `Open` action remained usable after
  the fixes.
- Display sizes 480 and 540 dpi were exercised and then the physical density was restored
  to 450.
- At large font/display sizes the bottom-nav label ellipsizes (for example `Challe…`).
  This is accepted limitation `LIM-01`: the icon and content description remain, and page
  content is not truncated.
- 150% font scale was not sampled separately (`FONT-01A`, NOT RUN).

## 19. Adaptive Layout and Themes

**Status: PASS for phone landscape, split-screen, and three theme modes; tablet widths
BLOCKED; 320dp and all paid skins NOT RUN.**

- Phone landscape rendered the navigation rail and insets correctly.
- Split-screen rendered the app in half-height panes; bottom navigation remained
  reachable and content scrolled; fullscreen was restored on exit.
- Follow System, Warm Cream Light, and Deep Canopy Dark all rendered coherent, readable
  screens.
- 600–840dp and ≥840dp tablet widths were **BLOCKED** by the absence of a tablet AVD.
- 320dp compact width and the four paid botanical shop skins were **NOT RUN**.
- No adaptive-layout defect was observed in the executed phone configurations beyond the
  large-font nav-label ellipsis documented above.

## 20. Performance

**Status: PASS for the captured baseline; CPU/battery and warm start NOT RUN.**

| Metric | Observation |
| :--- | :--- |
| Cold start | 2474 ms (earlier physical observation; final artifact not re-timed) |
| Memory | PSS ~120,968 KB; RSS ~228,592 KB |
| Frames | 1,440 frames; 215 janky (14.93%) |
| Frame percentiles | 50th 10 ms; 90th 20 ms; 95th 42 ms; 99th 109 ms |
| ANR | None observed during the captured runs |

Warm-start timing, controlled CPU sampling, battery profiling, and leak checks were not
executed. These numbers are a baseline observation, not a performance certification.

## 21. Security and Secrets

**Status: PASS (static/automated).**

- `.gitignore` protects `*.jks`, `*.keystore`, `key.properties`, `my-upload-key.jks`,
  `debug.keystore`, `.env`, and `.env.*`, while keeping `.env.example` unignored.
- No signing key, keystore, `key.properties`, `.env`, private key, token, or credential
  file is tracked.
- `my-upload-key.jks` is absent. Release signing reads `KEYSTORE_PATH`,
  `STORE_PASSWORD`, and `KEY_PASSWORD` from the environment; a release build without
  credentials fails safely. Debug signing is independent.
- Gitleaks 8.30.1: **0 findings** in the working tree; **0 findings** across 29 commits
  of history at scan time. No secret value was printed.
- The deleted `.env.example` contained only a placeholder Gemini key comment; it was
  removed with the unused Maps Secrets plugin. No usable credential was found in history.
- The debug APK contains no signing/secret files.

## 22. APK and Manifest

**Final debug APK**

| Item | Value |
| :--- | :--- |
| Path | `app/build/outputs/apk/debug/app-debug.apk` |
| Size | **20,675,293 bytes** |
| SHA-256 | `6a6b4c4580f86276b8e2d1bf90341c46654424b9d41e7bbfa188b336a805f254` |
| Package | `com.azanahmed.focusforest` |
| Version | 1.0.0 (versionCode 1) |
| minSdk / targetSdk / compileSdk | 26 / 36 / 36.1 |
| Signer | `CN=Android Debug, O=Android, C=US` |
| Signer SHA-256 | `14c10d3d77f211f96b84a308f41ccd209b72f46f3f285816e9eb8873f4e11efc` |
| Installed match | Pulled `base.apk` SHA-256 matched the host APK |

**Merged manifest**

- Permissions: `PACKAGE_USAGE_STATS`, `POST_NOTIFICATIONS`, `WAKE_LOCK`,
  `RECEIVE_BOOT_COMPLETED`, `FOREGROUND_SERVICE`, AndroidX
  `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`.
- **No `INTERNET`; no `ACCESS_NETWORK_STATE`; no `QUERY_ALL_PACKAGES`.**
- `<queries>` limited to `MAIN` + `LAUNCHER`.
- `android:allowBackup="false"`; backup and device-transfer rules exclude database,
  shared preferences, files, and external storage.
- `MainActivity` exported for the launcher intent (required).
- `FileProvider` non-exported, `grantUriPermissions="true"`, cache-only `exports/`.
- `InitializationProvider` non-exported.
- WorkManager services/receivers are library components; `SystemJobService` is protected
  by `BIND_JOB_SERVICE`; `DiagnosticsReceiver` and `ProfileInstallReceiver` are protected
  by `android.permission.DUMP`.
- `PreviewActivity` and `androidx.activity.ComponentActivity` are debug-only
  (`debugImplementation` Compose tooling/test manifest).

The debug APK is **not** a production release artifact. No release APK was built and no
production keystore was requested.

## 23. Third-Party Asset Licenses

| Asset | Status |
| :--- | :--- |
| Fraunces, Plus Jakarta Sans, JetBrains Mono | SIL OFL 1.1; upstream notices saved in `docs/licenses/` |
| AndroidX/Compose/Room/WorkManager/Kotlin/coroutines/serialization | Apache 2.0; text saved in `docs/licenses/APACHE-2.0.txt` |
| Material Icons | Apache 2.0 (via AndroidX Material Icons) |
| Audio | None; procedural synthesis |
| `img_onboarding_forest.jpg` | **Provenance/license not documented; replaced and removed in Phase 0.7** |
| `ic_launcher_art.jpg` and derived launcher PNGs | **Provenance/license not documented; replaced and removed in Phase 0.7** |

At the time of Phase 0.6, the two raster images were actively used by onboarding and the
launcher and were not silently deleted. Phase 0.7 resolved `ASSET-01` by replacing them
with original project-authored vector artwork and removing the legacy rasters after
verifying that nothing referenced them. See
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and
[PHASE_0_7_RELEASE_CANDIDATE_REPORT.md](PHASE_0_7_RELEASE_CANDIDATE_REPORT.md).

## 24. Defects Found and Fixed

All code/test fixes are in commit `e44d5a7` (`fix: resolve Phase 0.6 device QA defects`).

| ID | Finding | Fix / Action | Verification |
| :--- | :--- | :--- | :--- |
| UI-01 | Greeting truncated at large font scales/long names | Weighted header; date/greeting ellipsis and max lines; icons remain visible | 1.3×/2.0×; `Migration QA` and `Final QA` |
| UI-02 | Settings gear clipped by greeting | Fixed by the same weighted header layout | 1.3×/2.0×; gear fully visible/tappable |
| UI-03 | In-progress `Open` action collapsed | Weighted session row; `Open` non-wrapping | 1.3×/2.0×; action usable |
| UI-04 | Bottom-nav `Challenges` wrapped | Single-line small label with ellipsis | 1.3×/2.0×, 480/540 dpi; `Chall…` accepted as `LIM-01` |
| NOTIF-01 | In-process background completion did not notify | `FocusViewModel` posts the completion alert when not foreground and not a duplicate | Notification 1001, correct channel/text, worker SUCCESS, no duplicate |
| CSV-02 | Share-sheet preview `SecurityException` | `ClipData` added alongside `EXTRA_STREAM` and read grant | Preview opened; probe read URI; test asserts ClipData/grant |
| TEST-01 | Forest UI test closed Room during an async equip transaction | Wait for `Grove setting updated.` snackbar before teardown | 62/62 clean run and repeated class runs |
| LIM-01 | Nav label ellipsizes at very large font/display sizes | Accepted limitation; icon/content description retained | Documented; no page-content truncation |
| ASSET-01 | Two raster images lack provenance/license records | Replaced with original vector artwork in Phase 0.7; legacy rasters removed | `docs/THIRD_PARTY_NOTICES.md`; resolved |

No speculative changes were made to the timer, database, reward ledger, or product
behavior. The fixes are limited to the observed UI, notification, share, and test defects.

## 25. Tests

Final clean verification, JDK 21, committed Gradle wrapper, `clean`, and
`--no-build-cache`:

| Suite | Tests | Result |
| :--- | ---: | :--- |
| `DomainEnginesTest` | 13 | passed |
| `TimerWorkerAndChainTest` | 12 | passed |
| `PersistenceAndExportTest` | 7 | passed |
| `FocusContextWorkflowTest` | 5 | passed |
| `RoomMigrationAndLedgerTest` | 5 | passed |
| `FocusTimerEngineTest` | 3 | passed |
| `UsageAnalyticsEngineTest` | 3 | passed |
| `OnboardingViewModelTest` | 3 | passed |
| `ForestScreenTest` | 2 | passed |
| `SettingsViewModelTest` | 2 | passed |
| `AndroidUsageStatsGatewayTest` | 2 | passed |
| `FocusViewModelCompletionTest` | 1 | passed |
| `NotificationHelperTest` | 1 | passed |
| `FocusForestUiTest` | 1 | passed |
| `ExampleUnitTest` + `ExampleRobolectricTest` | 2 | passed |
| **Total** | **62** | **62 passed, 0 failed, 0 errors, 0 skipped** |

`connectedDebugAndroidTest` was **not run**: no emulator was available and the existing
instrumentation test only checks the package name. No new instrumentation test was added
because the physical evidence was collected through ADB/UI/logcat/probe checks.

## 26. Lint

`:app:lintDebug` completed with **0 errors, 63 warnings**. The warnings are
dependency-update notices, launcher-icon hygiene, and pre-existing unused resources. No
correctness, security, manifest, or changed-Kotlin-source warning was reported.

## 27. Device Matrix Summary

The exact per-test matrix is in [PHASE_0_6_DEVICE_MATRIX.md](PHASE_0_6_DEVICE_MATRIX.md).

| Status | Count |
| :--- | ---: |
| PASS | 56 |
| FAIL (release asset licensing) | 1 |
| BLOCKED (hardware/emulator unavailable) | 7 |
| NOT RUN | 31 |
| NOT APPLICABLE | 0 |
| **Total** | **95** |

The 31 NOT RUN rows are deliberate gaps, not passes: TalkBack/Switch Access, audio,
Doze/reboot, rapid-tap/chain edge cases, clock/timezone, reminders/quiet hours/channel
disable, CSV Unicode/no-target, 150% font, 320dp, paid skins, warm start, CPU/battery,
onboarding skip, and post-migration metadata editing. The 7 BLOCKED rows are API 26,
API 36, and tablet-width checks for which no usable emulator/image existed.

## 28. Remaining Blockers

1. **TalkBack and Switch Access** — run the gesture/speech and switch-navigation passes.
2. **Audio** — verify audibility, audio focus, interruptions, headphone/Bluetooth
   becoming-noisy, screen-off, and process-death release.
3. **Doze and reboot** — run controlled Doze and the not-expired/expired/active-chain
   reboot scenarios.
4. **Timer edge cases** — rapid taps, short/long chains, auto/manual transitions, abort,
   stale worker race, and clock/timezone changes.
5. **Notification scenarios** — reminders, quiet hours, channel disable, API 33+
   permission changes, and API 26/API 36 behavior.
6. **API 26 emulator** — install a usable image/AVD and run the minimum-SDK matrix.
7. **API 36 emulator** — install a usable image/AVD and run the Android 16 matrix.
8. **Tablet/adaptive widths** — 600–840dp and ≥840dp; also 320dp compact width.
9. **Remaining UI checks** — onboarding skip, 150% font, all four paid skins, CSV
   no-target chooser, post-migration note/reflection editing.
10. **Performance** — warm start, CPU sampling, controlled battery run, leak checks.
11. **Raster asset licensing** — confirm rights for `img_onboarding_forest.jpg` and
    `ic_launcher_art.jpg`, or replace them before release (`ASSET-01`).
12. **Phase 0.6 remote CI** — push the branch and verify the GitHub Actions run.

## 29. Git History

- Phase 0.5 branch and remote HEAD verified at `d804df5`.
- Phase 0.6 branch created from `d804df5`.
- Security/CI/tooling commits: `5776397`, `53aa864`, `445c5f4`, `3a5c1b7`.
- Device-QA fixes: `e44d5a7`.
- Documentation commit follows.
- No `main` changes, no force-push, no reset, no history rewrite, no merge.
- No signing key or credential entered a commit.

## 30. Final Readiness Assessment

| Area | Status | Basis |
| :--- | :--- | :--- |
| BUILD | **PASS** | Final clean no-cache build, tests, lint, assemble |
| CI | **PASS (Phase 0.5)** / **NOT RUN (Phase 0.6)** | Remote run `45047253364` success; Phase 0.6 not pushed |
| INSTALLATION | **PASS (API 30, user 10)** | Fresh, update, uninstall/reinstall, and final install verified |
| MIGRATION | **PASS (API 30, user 10)** | Real v2 → v3 upgrade; data preserved; no duplicate credit |
| TIMER | **PASS (executed scenarios)** | Start/pause/resume, lock/background, process death, force-stop, completion |
| WORKMANAGER | **PASS (completion) / NOT RUN (Doze/reboot)** | Background completion notification verified; Doze/reboot remain |
| DOZE | **NOT RUN** | No controlled Doze run |
| AUDIO | **NOT RUN (device)** | Static/automated lifecycle coverage only |
| NOTIFICATIONS | **PASS (API 30 completion) / NOT RUN (other scenarios)** | Completion alert verified; reminders/quiet hours/channel disable remain |
| USAGE ACCESS | **PASS (API 30)** | Deny, grant, refresh, revoke verified |
| CSV | **PASS (export/share preview) / NOT RUN (no-target, device Unicode)** | 1,100/204-byte exports, preview, probe read |
| DATA DELETION | **PASS (API 30, user 10)** | Wipe, empty state, no posted notifications/jobs; user 0 intact |
| ACCESSIBILITY | **NOT RUN (TalkBack/Switch Access)** | Static semantics only; font/display/landscape executed |
| ADAPTIVE LAYOUT | **PASS (phone) / BLOCKED (tablet)** | Landscape and split-screen; tablet widths blocked |
| PERFORMANCE | **PASS (baseline) / NOT RUN (CPU/battery/warm)** | PSS/RSS, gfxinfo, cold start |
| PRIVACY | **PASS** | No network permission; backup disabled; FileProvider restricted; wipe verified |
| SECURITY | **PASS** | Signing hygiene; 0 secret leaks; manifest review |
| ASSET LICENSING | **FAIL** | Two raster images lack provenance/license records |
| PHYSICAL DEVICE QA | **PASS (executed scope) / gaps listed** | API 30 user 10 matrix; remaining rows NOT RUN |
| API 26 QA | **BLOCKED** | No usable image/AVD |
| API 36 QA | **BLOCKED** | No usable image/AVD |

**Overall:** Phase 0.6 is **not complete** and the product is **not release-ready**.
Build, security, privacy, core physical-device flows, migration, wipe, and automated tests
are in good shape. The release gate remains closed because TalkBack/Switch Access, audio,
Doze/reboot, timer/chain edge cases, several notification scenarios, API 26/API 36,
tablet widths, remaining UI checks, performance profiling, and the raster artwork
licensing are unresolved. Phase 0.6 remote CI has not run.

## 31. Exact Evidence

| Evidence | Path |
| :--- | :--- |
| Final clean verification log | `/tmp/opencode/phase06-evidence/final-verification.log` |
| Unit test XML | `app/build/test-results/testDebugUnitTest/*.xml` |
| Lint XML | `app/build/reports/lint-results-debug.xml` |
| Debug APK | `app/build/outputs/apk/debug/app-debug.apk` |
| Installed APK copy | `/tmp/opencode/phase06-evidence/installed-final.apk` |
| Post-migration forest screenshot | `/tmp/opencode/phase06-evidence/forest-postmigration.png` |
| Post-wipe onboarding dump | `/tmp/opencode/phase06-evidence/ui-postwipe-onboarding.xml` |
| Post-wipe empty Today screenshot | `/tmp/opencode/phase06-evidence/final-today-empty.png` |
| Post-wipe empty Forest/Challenges/Insights/History | `/tmp/opencode/phase06-evidence/final-*-empty.xml` |
| Wipe alarm/job dumps | `/tmp/opencode/phase06-evidence/postwipe-alarm-full.txt`, `postwipe-jobscheduler-full.txt` |
| Phase 0.3 APK | `/tmp/opencode/focus-forest-phase03/app/build/outputs/apk/debug/app-debug.apk` |
| Gitleaks outputs | `/tmp/opencode/gitleaks-worktree.json`, `/tmp/opencode/gitleaks-history.json` |
| License texts | `docs/licenses/` |

Earlier device captures in the QA window were stored under the same temporary evidence
directory; the surviving files above are the ones used for the final report. No private
personal data or authentication secret is stored in these evidence files. The physical
backup contains user data and must be handled accordingly.
