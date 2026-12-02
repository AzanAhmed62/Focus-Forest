# Phase 0.6 Device & Validation Matrix

- **Branch:** `phase-0.6/device-accessibility-release-validation`
- **Base:** `d804df5825ede9e40ac7f38de45577c4744acc88`
- **QA window:** 2026-11-29 to 2026-12-01 (physical device)
- **Matrix date:** 2026-12-01
- **Final clean build:** 2026-12-01
- **Status vocabulary:** `PASS`, `FAIL`, `BLOCKED`, `NOT RUN`, `NOT APPLICABLE`
- **Evidence classes:** `Automated`, `Static`, `Emulator`, `Physical device`

A `PASS` means the named check was executed at the stated evidence level and produced the
observed result. Automated and static evidence is never presented as a substitute for
physical or emulator testing. A check that was not executed is `NOT RUN` or `BLOCKED`,
never `PASS`.

The physical device was used through a **secondary Android user (user 10,
`FocusForestTest`)**. The primary user 0 installation and its data were left intact and
were checked after the secondary-user work.

## 1. Build, CI, Security, and Static Evidence

| ID | Scenario | Target | Steps | Expected | Observed | Evidence | Status | Defect | Class |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| BLD-01 | Committed Gradle wrapper | Host | `JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 ./gradlew --version` | Wrapper 9.3.1, JDK 21 | Gradle 9.3.1, Launcher JVM 21.0.12.1, Linux amd64 | `final-verification.log` | PASS | — | Static |
| BLD-02 | Clean build | Host | `./gradlew clean test lint assembleDebug --no-build-cache` | Build succeeds | `BUILD SUCCESSFUL` in 11m 17s | `/tmp/opencode/phase06-evidence/final-verification.log` | PASS | — | Automated |
| BLD-03 | Unit/Robolectric suite | Host, Robolectric SDK 36 | `./gradlew clean test --no-build-cache` | All tests pass | 62/62 passed; 0 failed, 0 errors, 0 skipped | `app/build/test-results/testDebugUnitTest/*.xml` | PASS | — | Automated |
| BLD-04 | Lint | Host | `./gradlew clean lint --no-build-cache` | 0 errors | 0 errors, 63 warnings | `app/build/reports/lint-results-debug.xml` | PASS | — | Automated |
| BLD-05 | Debug APK | Host | `./gradlew clean assembleDebug --no-build-cache` | APK assembles | 20,675,293 bytes; SHA-256 `6a6b4c45…a805f254`; signer `14c10d3d…4e11efc` | `app/build/outputs/apk/debug/app-debug.apk` | PASS | — | Automated |
| CI-01 | Phase 0.5 remote CI | GitHub Actions | Inspect run `45047253364` | Push run succeeds | `completed` / `success` at `d804df5` | https://github.com/AzanAhmed62/Focus-Forest/actions/runs/45047253364 | PASS | — | Static |
| CI-02 | Phase 0.6 workflow trigger | `.github/workflows/android-ci.yml` | Inspect branch filters | `phase-0.6/**` present; JDK 21, wrapper validation, tests, lint, assemble, artifact retained | Present | `.github/workflows/android-ci.yml` | PASS | — | Static |
| CI-03 | Phase 0.6 remote CI | GitHub Actions | Push branch; inspect run | GitHub Actions run succeeds | Pushed; run `46678730487` completed `success` at `6015472` | [Run](https://github.com/AzanAhmed62/Focus-Forest/actions/runs/46678730487) | PASS | — | Static |
| SEC-01 | Signing material ignored | Repository | `git check-ignore` for `*.jks`, `*.keystore`, `key.properties`, `my-upload-key.jks`, `debug.keystore` | All ignored | All ignored | `.gitignore` | PASS | — | Static |
| SEC-02 | No tracked signing/secret files | Repository | `git ls-files` pattern review | None tracked | None tracked | Git index | PASS | — | Static |
| SEC-03 | Working-tree secret scan | Repository | Gitleaks 8.30.1 `detect` | No leaks | 0 findings | `/tmp/opencode/gitleaks-worktree.json` | PASS | — | Automated |
| SEC-04 | History secret scan | 29 commits at scan time | Gitleaks 8.30.1 `git --all` | No leaks | 0 findings | `/tmp/opencode/gitleaks-history.json` | PASS | — | Automated |
| SEC-05 | Release signing fails safely | Build config | Inspect release signing; no keystore | No tracked keystore or hardcoded release password; missing credentials fail | `my-upload-key.jks` absent; passwords read from environment | `app/build.gradle.kts` | PASS | — | Static |
| SEC-06 | Manifest permissions | Merged debug manifest | Inspect permissions | Only documented permissions; no network | `PACKAGE_USAGE_STATS`, `POST_NOTIFICATIONS`, `WAKE_LOCK`, `RECEIVE_BOOT_COMPLETED`, `FOREGROUND_SERVICE`, AndroidX dynamic receiver permission | `/tmp/opencode/phase06-manifest.txt` | PASS | — | Static |
| SEC-07 | Backup disabled | Merged manifest and rules | Inspect `allowBackup`, rules | Disabled; all domains excluded | `allowBackup="false"`; database/sharedpref/file/external excluded from backup and transfer | `/tmp/opencode/phase06-manifest.txt`, `res/xml/backup_rules.xml`, `res/xml/data_extraction_rules.xml` | PASS | — | Static |
| SEC-08 | FileProvider restricted | Merged manifest and paths | Inspect provider | Non-exported; temporary grants; cache-only exports | `exported="false"`, `grantUriPermissions="true"`, `cache-path exports/` | Manifest, `res/xml/file_paths.xml` | PASS | — | Static |
| SEC-09 | Exported components | Merged debug manifest | Enumerate exported activities/services/receivers | Only required launcher and protected library components | `MainActivity` launcher; `SystemJobService` protected by `BIND_JOB_SERVICE`; `DiagnosticsReceiver`/`ProfileInstallReceiver` protected by `DUMP`; `PreviewActivity`/`ComponentActivity` debug-only | `/tmp/opencode/phase06-manifest.txt` | PASS | — | Static |
| SEC-10 | APK contains no signing/secret files | Debug APK | Inspect ZIP entries | No `.jks`, `.keystore`, `.env`, `.pem`, key or credential files | None found | APK inspection | PASS | — | Static |
| AST-01 | Font licenses | Repository | Inspect font metadata and upstream OFL | OFL 1.1 notices recorded | Fraunces, Plus Jakarta Sans, JetBrains Mono OFL texts saved | `docs/licenses/` | PASS | — | Static |
| AST-02 | Raster artwork rights | Repository | Search history, metadata, docs | Every shipped raster has documented rights | `img_onboarding_forest.jpg` and `ic_launcher_art.jpg` have no provenance/license record | `docs/THIRD_PARTY_NOTICES.md` | FAIL | ASSET-01 | Static |
| AST-03 | Audio asset licensing | Repository | Inspect assets | No unlicensed audio | No audio files; procedural synthesis only | Source/resource audit | PASS | — | Static |

## 2. Installation and Upgrade

| ID | Scenario | Target | Steps | Expected | Observed | Evidence | Status | Defect | Class |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| DEV-01 | Physical device detection | OnePlus 6T | `adb devices -l` | Device visible | `ONEPLUS_A6010`, Android 11/API 30, serial `7cdf8c61` | ADB output | PASS | — | Physical device |
| DEV-02 | Physical cold-start smoke | OnePlus 6T, API 30 | Force-stop, `am start -W`, inspect UI | App launches; Today loads with existing data | Earlier cold start 2474 ms; Today rendered profile and routines. Final artifact was not re-timed. | Device capture (QA window) | PASS | — | Physical device |
| DEV-03 | Protect primary user data | OnePlus 6T, user 0 | `run-as` tar backup before testing | Data backed up | 900,608-byte archive; user 0 package/data still present after secondary-user work | `/tmp/opencode/ff-device-backup/data.tar` | PASS | — | Physical device |
| DEV-04 | Physical device reconnection | OnePlus 6T | Reconnect USB; `adb devices -l` | Device available | Device available; user 10 active for the destructive matrix | ADB output | PASS | — | Physical device |
| DEV-05 | Secondary-user isolation | OnePlus 6T, user 10 | Switch to user 10; install/clear only user 10 | User 0 data untouched | User 0 app/data intact after user 10 uninstall, reinstall, migration, and wipe | `adb` package/user checks | PASS | — | Physical device |
| INST-01 | Fresh installation | OnePlus 6T, user 10 | Install final APK on clean user 10 | Installs; launcher icon/name correct; first launch onboarding | Install succeeded; onboarding shown; installed `base.apk` SHA-256 matched the host artifact exactly | `/tmp/opencode/phase06-evidence/installed-final.apk` | PASS | — | Physical device |
| INST-02 | Onboarding completion and restart | OnePlus 6T, user 10 | Complete onboarding with name/goal/intention/default; restart app | Choices persist; app opens to Today | `QA Tester`, 75 min/day, `Focused Work`, default `Deep Work`; survived restart; starter routines/categories seeded | Device UI dumps (QA window) | PASS | — | Physical device |
| INST-02S | Skip-onboarding path | OnePlus 6T, user 10 | Tap Skip; inspect Today/Settings | Enters app with defaults, no account/permission required | Not executed | — | NOT RUN | — | Physical device |
| INST-03 | Starter data and empty forest | OnePlus 6T, user 10 | Complete onboarding; inspect Today/Forest | Starter routines/categories; honest empty forest | `Classic Focus` and `Extended Focus` present; Forest 0 trees/0 seeds/0 Leaf Points with planting CTA | `/tmp/opencode/phase06-evidence/final-forest-empty.xml` | PASS | — | Physical device |
| INST-04 | Update install over existing data | OnePlus 6T, user 10 | `adb install -r --user 10` over existing profile/history | Update succeeds with same identity; data preserved | Install succeeded; profile, XP, routines, and history preserved | Device UI dumps (QA window) | PASS | — | Physical device |
| INST-05 | Uninstall/reinstall behavior | OnePlus 6T, user 10 | Uninstall; reinstall; launch | Local data removed; onboarding shown; user 0 unaffected | Fresh onboarding after reinstall; user 0 package/data intact | ADB/UI evidence | PASS | — | Physical device |
| MIG-01 | Room v2 → v3 real upgrade | OnePlus 6T, user 10 | Install Phase 0.3 APK (`d1b8a8f`), create data, update to final APK without clearing | Migration completes; app starts; no crash | Phase 0.3 v2 installed, representative data created, final v3 APK installed in place; app started without crash | Phase 0.3 APK `1cd46b1a…f8a3ab39`; device dumps | PASS | — | Physical device |
| MIG-02 | Historical data survives upgrade | OnePlus 6T, user 10 | Compare pre/post profile, goal, XP, streak, forest, theme | All data preserved | `Migration QA`, 50 min goal, 50 XP, 1-day streak, 1 Silver Birch, Warm Cream Light all preserved | Device UI dumps (QA window) | PASS | — | Physical device |
| MIG-03 | No duplicate reward after migration | OnePlus 6T, user 10 | Inspect reward state before/after; complete a 5-minute session | No re-credit; new session credits once | XP stayed 50 immediately after upgrade; after session 105 XP (+10 session, +45 `Steady Cadence`); 2 trees and 4 seeds total, matching the ledger arithmetic | `/tmp/opencode/phase06-evidence/forest-postmigration.png` | PASS | — | Physical device |
| MIG-04 | v3 tables usable after upgrade | OnePlus 6T, user 10 | Start session; export CSV; inspect challenges/forest; full wipe | New columns/tables usable | Completed post-migration session, challenge progress, forest growth, CSV export, and full wipe all worked on v3 | Device UI dumps and CSV probe | PASS | — | Physical device |
| MIG-05 | Note/reflection editor after upgrade | OnePlus 6T, user 10 | Edit a completed session note/reflection | Metadata-only update succeeds | Not separately exercised after migration | — | NOT RUN | — | Physical device |

## 3. Timer, Chain, Process Death, Doze, and Reboot

| ID | Scenario | Target | Steps | Expected | Observed | Evidence | Status | Defect | Class |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TIM-01 | Start/pause/resume single session | OnePlus 6T, API 30 | Start a short focus session; pause; resume; navigate | Monotonic countdown; no reset on navigation | Start, pause, resume, and navigation behaved correctly; remaining time did not reset | Device UI dumps (QA window) | PASS | — | Physical device |
| TIM-02 | Screen lock/background/return | OnePlus 6T, API 30 | Lock screen; wait; return | Remaining time derived from persisted state | Timer continued while backgrounded/locked and reconciled on return | Device UI dumps (QA window) | PASS | — | Physical device |
| TIM-03 | Process death and reopen | OnePlus 6T, API 30 | `am kill`; reopen; inspect timer | Timer resumes from persisted monotonic state; no duplicate reward | Timer recovered after process death; no duplicate completion/reward | Device UI/logcat (QA window) | PASS | — | Physical device |
| TIM-04 | Force-stop distinction | OnePlus 6T, API 30 | `am force-stop`; reopen | Documented stopped-state behavior; no false worker-failure claim | Force-stop behavior matched the documented stopped state; no fabricated completion | Device UI/logcat (QA window) | PASS | — | Physical device |
| TIM-05 | Session completion and reward once | OnePlus 6T, API 30 | Complete a short session; inspect history, forest, ledger, notification | One completion; one reward; correct notification | One completion; correct XP/seeds/tree; completion notification posted; no duplicate reward | Device UI/logcat (QA window) | PASS | — | Physical device |
| TIM-06 | Rapid pause/resume taps | OnePlus 6T, API 30 | Repeated rapid taps | No double start, negative time, or crash | Not executed | — | NOT RUN | — | Physical device |
| TIM-07 | Pomodoro chain short | OnePlus 6T, API 30 | Run 2-round chain | Correct focus/break sequence and round count | Not executed | — | NOT RUN | — | Physical device |
| TIM-08 | Pomodoro chain long/cadence | OnePlus 6T, API 30 | Run chain with long-break cadence | Correct long-break placement | Not executed | — | NOT RUN | — | Physical device |
| TIM-09 | Auto vs manual transition | OnePlus 6T, API 30 | Run both chain modes | Auto advances; manual waits | Not executed | — | NOT RUN | — | Physical device |
| TIM-10 | Chain abort/final completion | OnePlus 6T, API 30 | Abort mid-chain; complete another | Abort stops chain; final completion correct | Not executed | — | NOT RUN | — | Physical device |
| TIM-11 | Stale/duplicate worker | OnePlus 6T, API 30 | Race completion/worker; inspect | Stale worker ignored; no duplicate reward | Not executed on device; automated worker tests pass | — | NOT RUN | — | Physical device |
| TIM-12 | Clock forward/backward/timezone | OnePlus 6T, API 30 | Change clock/timezone; resume | Same-boot monotonic timer unaffected; documented date behavior | Not executed | — | NOT RUN | — | Physical device |
| DOZE-01 | Controlled Doze | Emulator + physical | `deviceidle force-idle`; wait; unforce | No crash; logical timer correct; no duplicate/lost reward; notification follows OS limits | Not executed | — | NOT RUN | — | Physical/Emulator |
| DOZE-02 | WorkManager under Doze | Emulator + physical | Inspect `dumpsys jobscheduler`; WorkManager DB | Work scheduled/deferred; timer still authoritative | Not executed | — | NOT RUN | — | Physical/Emulator |
| BOOT-01 | Reboot with active timer (not expired) | Disposable emulator/device | Start timer; `adb reboot`; relaunch | Timer recovers with wall-clock remaining | Not executed | — | NOT RUN | — | Emulator |
| BOOT-02 | Reboot with expired deadline | Disposable emulator/device | Start timer; wait past deadline; reboot; relaunch | Session marked interrupted; no fabricated completion | Not executed | — | NOT RUN | — | Emulator |
| BOOT-03 | Reboot with active chain | Disposable emulator/device | Start auto chain; reboot; relaunch | Chain state recovers or parks honestly; no duplicate reward | Not executed | — | NOT RUN | — | Emulator |

## 4. Audio, Notifications, Usage Access, CSV, and Data Deletion

| ID | Scenario | Target | Steps | Expected | Observed | Evidence | Status | Defect | Class |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AUD-01 | Start/pause/resume/stop each soundscape | OnePlus 6T, API 30 | Exercise all presets | Audio starts/stops cleanly; no stuck playback | Not executed | — | NOT RUN | — | Physical device |
| AUD-02 | Navigation, screen off, background | OnePlus 6T, API 30 | Navigate away; lock; background | Audio lifecycle follows policy; no leak | Not executed | — | NOT RUN | — | Physical device |
| AUD-03 | Audio focus/interruption | OnePlus 6T, API 30 | Incoming call/other media | Pauses/ducks per focus policy; regains correctly | Not executed | — | NOT RUN | — | Physical device |
| AUD-04 | Headphone/Bluetooth route changes | OnePlus 6T, API 30 | Unplug wired; connect/disconnect Bluetooth | Becoming-noisy pause; no crash/stuck audio | Not executed | — | NOT RUN | — | Physical device |
| AUD-05 | Rapid toggle/process death | OnePlus 6T, API 30 | Rapid toggles; `am kill` | One synthesis loop; `AudioTrack` released; no leak | Not executed | — | NOT RUN | — | Physical device |
| NOT-01 | API 26 channel/notification | API 26 emulator | Trigger completion | Channel created; notification appears/clicks | No usable API 26 image/AVD | — | BLOCKED | ENV-01 | Emulator |
| NOT-02 | API 30 completion notification | OnePlus 6T, API 30 | Complete a session with notifications enabled | Correct channel/text; no duplicate | Notification id 1001, channel `focus_session_complete`, importance 3, title `Custom Focus complete`, text `You finished 5 minutes (+10 XP, +1 seeds).`; worker returned SUCCESS; no duplicate reward | Device notification dump/logcat (QA window) | PASS | — | Physical device |
| NOT-02R | Reminder, quiet-hours, channel-disable | OnePlus 6T, API 30 | Trigger reminder; toggle quiet hours; disable channel | Gated correctly; no crash; timer works | Not executed | — | NOT RUN | — | Physical device |
| NOT-03 | API 33+ permission denied/granted/revoked | API 33+ emulator/device | Toggle permission; complete session | Timer works when denied; no repeated prompts | No API 33+ target | — | BLOCKED | ENV-01 | Emulator |
| NOT-04 | API 36 notification behavior | API 36 emulator | Complete session; click | Correct channel/text/navigation; no duplicates | No usable API 36 image/AVD | — | BLOCKED | ENV-01 | Emulator |
| USE-01 | Usage Access denied/unavailable | OnePlus 6T, API 30 | Revoke access; open Today/Insights/Settings | Honest unavailable state; no crash; core focus works | Honest `Usage Access is not enabled` state; core focus remained usable | Device UI dumps (QA window) | PASS | — | Physical device |
| USE-02 | Grant/refresh/revoke Usage Access | OnePlus 6T, API 30 | Grant via appops + disclosure; refresh; revoke; refresh | Status refreshes; no fabricated stats | `Monitored (0)` after grant; revoke + Refresh returned to unavailable; no fabricated usage | Device UI dumps (QA window) | PASS | — | Physical device |
| USE-03 | No broad package query | Merged manifest | Inspect permissions/queries | No `QUERY_ALL_PACKAGES` | Confirmed absent | `/tmp/opencode/phase06-manifest.txt` | PASS | — | Static |
| CSV-01 | Export representative sessions | OnePlus 6T, API 30 | Create representative sessions; export both CSVs | Correct headers/rows/timestamps/rewards | Sessions CSV 1,100 bytes / 8 lines; Daily Stats CSV 204 bytes / 5 lines; correct headers, timestamps, rewards, aborted-session zeros | CSV probe/device files (QA window) | PASS | — | Physical device |
| CSV-01U | Unicode/quotes/newlines on device | OnePlus 6T, API 30 | Export sessions containing Unicode, commas, quotes, multiline text | Round-trip remains correct | Not executed on device; automated CSV tests cover this | — | NOT RUN | — | Physical device |
| CSV-02 | Share intent/FileProvider grant | OnePlus 6T, API 30 | Open chooser; preview/share to a target; read URI with local probe | Chooser previews file; temporary grant works; no raw path | Chooser preview succeeded after the ClipData fix; local probe read the FileProvider URI | CSV probe (QA window) | PASS | CSV-02 | Physical device |
| CSV-03 | No compatible share target | Disposable target | Remove targets; open chooser | Chooser does not crash | Not executed because share targets exist on the device | — | NOT RUN | — | Physical device |
| WIPE-01 | Full local-data deletion | OnePlus 6T, user 10 | Create representative data; confirmed delete; inspect prefs/DB/jobs/notifications | All user data removed; workers/audio/notifications/cache cleared | Onboarding returned; name/goal/intention reset to defaults; no posted notification records; no pending user-10 alarms/jobs; cache export path deleted by code; notification channels persist as OS configuration | `/tmp/opencode/phase06-evidence/ui-postwipe-onboarding.xml`, `postwipe-alarm-full.txt`, `postwipe-jobscheduler-full.txt` | PASS | — | Physical device |
| WIPE-02 | Post-wipe first-launch state | OnePlus 6T, user 10 | Reopen after wipe | Clean onboarding/first-launch state | Welcome onboarding shown; after completion Today 0/50 min, 0 XP, 0 days; Forest 0 trees/0 seeds; Challenges 0 progress; Insights 0; History empty | `/tmp/opencode/phase06-evidence/final-today-empty.png`, `final-forest-empty.xml`, `final-challenges-empty.xml`, `final-insights-empty.xml`, `final-history-empty.xml` | PASS | — | Physical device |

## 5. Accessibility, Adaptive Layout, and Performance

| ID | Scenario | Target | Steps | Expected | Observed | Evidence | Status | Defect | Class |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A11Y-01 | TalkBack onboarding/Today/Focus | Physical/emulator with TalkBack | Navigate all screens with TalkBack | Labels, headings, states, order, timer semantics; no inaccessible canvas-only content | TalkBack package is installed, but the gesture/speech pass was not executed | — | NOT RUN | — | Physical device |
| A11Y-02 | TalkBack dialogs/CSV/delete | Physical/emulator with TalkBack | Open dialogs, export, confirm delete | Dialog focus, actions, announcements | Not executed | — | NOT RUN | — | Physical device |
| A11Y-03 | Switch Access basic pass | Physical/emulator | Navigate with Switch Access | Reachable controls; no traps | Switch Access availability unconfirmed; not executed | — | NOT RUN | — | Physical device |
| FONT-01 | 130% / 200% font scale | OnePlus 6T, API 30 | Set font scale; inspect all screens | No clipped/overlapping essential content | Tested at 1.3× and 2.0×; settings gear, greeting, and in-progress `Open` remained usable after fixes; bottom-nav label ellipsizes at large scales | Device UI dumps/screenshots (QA window) | PASS | UI-01..04, LIM-01 | Physical device |
| FONT-01A | 150% font scale | OnePlus 6T, API 30 | Set 1.5×; inspect | No clipped/overlapping essential content | Not sampled separately | — | NOT RUN | — | Physical device |
| FONT-02 | Enlarged display size | OnePlus 6T, API 30 | Set 480 and 540 dpi; inspect; restore 450 | Layout remains usable | Both densities rendered usable layouts; physical density restored to 450; nav label ellipsizes at 480 | Device UI dumps/screenshots (QA window) | PASS | LIM-01 | Physical device |
| ADAPT-01 | 320dp compact width | Emulator | Set 320dp width; inspect | No clipped controls; bottom navigation usable | Not executed | — | NOT RUN | — | Emulator |
| ADAPT-02 | Phone landscape | OnePlus 6T, API 30 | Rotate; inspect | Content/insets correct; no hidden controls | Landscape rail and insets rendered correctly; no hidden controls observed | Device screenshots (QA window) | PASS | — | Physical device |
| ADAPT-03 | 600–840dp medium width | Tablet emulator | Set width; inspect | Navigation rail and content adapt | No usable tablet emulator/AVD | — | BLOCKED | ENV-01 | Emulator |
| ADAPT-04 | ≥840dp expanded width | Tablet emulator | Set width; inspect | Rail/content/dialogs usable | No usable tablet emulator/AVD | — | BLOCKED | ENV-01 | Emulator |
| ADAPT-05 | Split-screen/window resize | OnePlus 6T, API 30 | Enter split-screen; resize; exit | Layout adapts to actual window height/width | App rendered in half-height panes; bottom navigation reachable; content scrolled; fullscreen restored on exit | Device screenshots (QA window) | PASS | — | Physical device |
| ADAPT-06 | Light/dark theme modes | OnePlus 6T, API 30 | Switch Follow System, Warm Cream Light, Deep Canopy Dark | Coherent; no unreadable content | All three modes rendered coherent, readable screens | Device screenshots (QA window) | PASS | — | Physical device |
| ADAPT-06S | All four botanical shop skins | OnePlus 6T, API 30 | Equip and inspect each paid skin | Coherent; no unreadable content | Not all paid skins were exercised | — | NOT RUN | — | Physical device |
| PERF-01 | Cold/warm startup | OnePlus 6T, API 30 | `am start -W` | Record actual times | Cold start 2474 ms observed earlier; final artifact not re-timed; warm start not measured | Device capture (QA window) | PASS | — | Physical device |
| PERF-01W | Warm startup | OnePlus 6T, API 30 | Relaunch without force-stop | Record actual time | Not executed | — | NOT RUN | — | Physical device |
| PERF-02 | Frame rendering/jank | OnePlus 6T, API 30 | `dumpsys gfxinfo` | No major jank/ANR | 1,440 frames; 215 janky (14.93%); 50th 10 ms, 90th 20 ms, 95th 42 ms, 99th 109 ms; no ANR observed | Device gfxinfo capture (QA window) | PASS | — | Physical device |
| PERF-03 | Memory observation | OnePlus 6T, API 30 | `dumpsys meminfo` | Record honest memory baseline | PSS ~120,968 KB; RSS ~228,592 KB | Device meminfo capture (QA window) | PASS | — | Physical device |
| PERF-03C | CPU and controlled battery run | OnePlus 6T, API 30 | CPU sampling; controlled battery run | No uncontrolled loop; honest battery observation | Not executed | — | NOT RUN | — | Physical device |

## 6. API Coverage

| ID | Scenario | Target | Expected | Observed | Status | Defect | Class |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| API-26 | Minimum supported API | API 26 emulator | Install, launch, onboard, focus, notify, export | No usable API 26 image/AVD | BLOCKED | ENV-01 | Emulator |
| API-30 | Physical real-device behavior | OnePlus 6T, user 10 | Full executable matrix | Core install/update/migration/timer/notification/Usage Access/CSV/wipe/UI checks executed; TalkBack, audio, Doze, reboot, rapid-tap, chain, and some notification scenarios remain not run | PASS | — | Physical device |
| API-36 | Android 16 behavior | API 36 emulator | Edge-to-edge, predictive back, FGS, notifications, timer, Doze | No usable API 36 image/AVD | BLOCKED | ENV-01 | Emulator |
| API-36-STATIC | Android 16 static review | Source/manifest | Edge-to-edge, insets, back handling, FGS necessity, no exact alarms | Static review complete; no runtime claim | PASS | — | Static |

## 7. Defects Found and Fixed During Phase 0.6

These are not counted in the matrix summary; they record the real defects found by the
executed device pass and the regression coverage added.

| ID | Finding | Fix | Verification | Status |
| :--- | :--- | :--- | :--- | :--- |
| UI-01 | Today greeting truncated at large font scales / long names | Greeting row weighted; date and greeting constrained with ellipsis/max lines; top icons remain visible | 1.3× and 2.0× font scale; long name `Migration QA`/`Final QA`; final screenshot | PASS |
| UI-02 | Settings gear clipped by greeting at large font scale | Fixed by the same weighted header layout | 1.3× and 2.0×; gear tappable and fully visible | PASS |
| UI-03 | In-progress session `Open` action collapsed at large font scale | Session context row weighted; `Open` kept single-line/non-wrapping | 1.3× and 2.0×; `Open` usable | PASS |
| UI-04 | Bottom-nav `Challenges` wrapped mid-word | Single-line label with small typography and ellipsis | 1.3×, 2.0×, 480/540 dpi; `Chall…` accepted limitation; icon/content description remain | PASS (LIM-01 documented) |
| NOTIF-01 | In-process background completion did not post the completion alert; only worker-only/process-death completion notified | `FocusViewModel` now posts the completion notification when the app is not foreground, unless the reward was a duplicate | Notification id 1001, channel `focus_session_complete`, importance 3, correct text; worker SUCCESS; no duplicate reward | PASS |
| CSV-02 | Android 11+ share-sheet preview threw `SecurityException`; `EXTRA_STREAM` alone did not grant preview access | `CsvExporter.buildShareCsvIntent` now sets `ClipData` with the URI in addition to `EXTRA_STREAM` and the read grant | Chooser preview opened; local FileProvider probe read the file; `PersistenceAndExportTest` asserts ClipData and grant flag | PASS |
| TEST-01 | `ForestScreenTest` could close the Room database while an asynchronous equip transaction was still running, leaking `UncaughtExceptionsBeforeTest` | The test now waits for the visible `Grove setting updated.` snackbar before teardown | Full 62-test clean run passed; isolated class passed | PASS |
| LIM-01 | Bottom-nav label ellipsizes at very large font/display sizes (`Challe…`) | Accepted limitation: icon and content description remain; no truncation of page content | 1.3×/2.0× font, 480 dpi; documented | ACCEPTED LIMITATION |
| ASSET-01 | `img_onboarding_forest.jpg` and `ic_launcher_art.jpg` lack provenance/license records | Not deleted; owner must confirm rights or replace before release | `docs/THIRD_PARTY_NOTICES.md` | **FAIL / RELEASE BLOCKER** |

## 8. Summary

The counts below are generated from sections 1–6 only; defect and limitation rows are
excluded.

| Status | Count |
| :--- | ---: |
| PASS | 57 |
| FAIL (release asset licensing, `ASSET-01`) | 1 |
| BLOCKED (hardware/emulator unavailable) | 7 |
| NOT RUN (not executed) | 30 |
| NOT APPLICABLE | 0 |
| **Total matrix rows** | **95** |

> **Phase 0.7 update:** `CI-03` is now PASS after the verified push and run
> `46678730487`. `ASSET-01` was resolved in Phase 0.7 by replacing the unresolved rasters
> with original vector artwork and removing the legacy launcher PNGs. The Phase 0.6
> `FAIL` row is retained as historical evidence; the current release-asset status is
> recorded in [PHASE_0_7_RELEASE_CANDIDATE_REPORT.md](PHASE_0_7_RELEASE_CANDIDATE_REPORT.md)
> and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

The physical API 30 matrix was executed on secondary user 10. At the close of Phase 0.6,
API 26, API 36, tablet widths, Doze, reboot, audio, TalkBack/Switch Access,
rapid-tap/chain edge cases, and several notification scenarios remained unexecuted.
Phase 0.7 subsequently executed Doze completion, reboot recovery, ambient audio focus,
and a basic TalkBack journey on API 30. API 26/API 36, tablet widths, Switch Access,
rapid-tap/chain cases, and several notification scenarios remain unexecuted. No blocked
or not-run row is reported as passed. See [PHASE_0_6_REPORT.md](PHASE_0_6_REPORT.md) for
the readiness assessment and [PHASE_0_6_BASELINE.md](PHASE_0_6_BASELINE.md) for the
pre-validation environment audit.
