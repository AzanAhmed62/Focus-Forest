# Testing Strategy & Suites

Focus Forest uses local JVM unit tests and Robolectric tests (targeting SDK 36) without relying on emulators or ADB. Gradle, tests, and CI run on **JDK 21** while app bytecode targets Java 17.

## Test Suites (`app/src/test/java/com/azanahmed/focusforest/`)

1. **`domain/DomainEnginesTest.kt`**
   - Verifies `XpLevelEngine` rewards (focus blocks grant XP & seeds; `SHORT_BREAK` / `LONG_BREAK` strictly return `0 XP` and `0 seeds`).
   - Verifies monotonic XP levels, overflow-safe level calculation for extreme lifetime XP, `StreakCalculator` rest-day bridging & grace rules, deterministic daily/weekly challenges, `ChallengeEngine` deferred reward crediting, custom validation & expiry rules, `InsightsAnalyticsEngine` time-of-day buckets / 30D trend / calendar cell kinds / window-scoped category and routine breakdowns with snapshot names, `AchievementEngine`, `ForestGrowthEngine` stage thresholds and next-stage hints, and `ChainConfig.validated()`.
2. **`domain/FocusTimerEngineTest.kt`**
   - Verifies start, pause, resume, elapsed monotonic countdown, duplicate session reward suppression, reboot recovery (`Active` vs `InterruptedAfterReboot`), and aborted session zero rewards.
3. **`domain/UsageAnalyticsEngineTest.kt`**
   - Verifies self/system package exclusions, sub-minute `<1m` aggregation (`displayDuration` & exact millisecond sums), `SuccessZeroUsage` vs `Unavailable` distinction, and honest completed-day / 7-vs-7-day baseline calculations without partial-today inflation.
4. **`platform/usage/AndroidUsageStatsGatewayTest.kt`**
   - Exercises `AppOpsManager` permission checks (`DENIED` vs `GRANTED`), `UsageQueryResult.PermissionDenied`, `SuccessZeroUsage`, future-date rejection, and icon safety filtering.
5. **`data/PersistenceAndExportTest.kt`**
   - Exercises transactional `FocusRepository` + `ShopAndForestRepository` flows, including that equipping from the forest never purchases a locked item or spends points, that default session preferences persist, clamp to 5–240 minutes, and reject break types, and that ambient preference keys update independently. Also covers `UsageRepository` 30s cache TTL & concurrent `Mutex` / `CompletableDeferred` coalescing, cancellation propagation without caching a phantom usage error, CSV exports, privacy-safe share formatter, DataStore preferences, and full data wipe.
6. **`data/RoomMigrationAndLedgerTest.kt`**
   - Tests Room `1 -> 2` and `2 -> 3` SQLite migrations plus the chained `1 -> 3` path, preserving pre-existing rows and rewards, validating the Room v3 schema, `focus_routines` / `focus_categories` / session-context columns, one-time starter seeding, and `reward_ledger`. It also verifies zero break rewards in repository persistence, `ChallengeRepository` atomic reward crediting, custom challenge edit/delete/archive, and `MAX_REWARDED_CUSTOM_CHALLENGES_PER_DAY = 3`.
7. **`data/FocusContextWorkflowTest.kt`**
   - Behavioral and adversarial coverage for Phase 0.4: routine start copies routine/category snapshots; editing, renaming, and deleting a template cannot rewrite an active timer or completed history; metadata edits cannot change XP, seeds, durations, status, aggregates, or the ledger; active sessions reject notes; overlong/missing updates fail; weekly goal stays independent from the daily goal and initializes exactly once; full wipe clears routines, categories, notes, weekly goal, theme, and usage consent; CSV keeps the stable header prefix and round-trips Unicode, commas, quotes, multiline fields, and locale-independent timestamps.
8. **`notifications/NotificationHelperTest.kt` & `TimerWorkerAndChainTest.kt`**
   - Tests quiet-hours overnight logic, `SessionCompletionCoordinator` (stale, active reschedule, reboot interrupted, idempotent completion), Pomodoro Chain lifecycle (`POMODORO -> SHORT_BREAK -> POMODORO -> complete`), auto-chain recovery after process death (`pendingStepSessionId` + `lastAdvancedSessionId`, exactly-once continuation), worker-only chain completion while no Activity exists, manual chains waiting for the user, reboot pausing an auto chain, final-focus chain completion, `WeeklySummaryCoordinator` quiet-hours gating, and `AmbientAudioController` state transitions.
   - Phase 0.3 adds adversarial cases: duplicate completion never clears a newer chain timer; chain recovery refuses an unrelated standalone timer; a stale interruption cannot clear a newer chain step; and challenge history exposes expired daily challenges without duplicating today's list.
9. **`ui/FocusForestUiTest.kt`**
   - End-to-end Compose UI journey in Robolectric covering the three-page onboarding (welcome → optional name → first-session default), weekly goal summary, single session start/pause/abort, spoken countdown semantics while running and paused, starter-routine management navigation, aborted-session history and detail dialog, Pomodoro Chain setup, ambient soundscape toggle, custom challenge validation & creation, 30D insights filter & calendar day selection, usage permission unavailable state, Botanical Shop `Owned` filter, forest environment selection, dark theme switch, and strict local-first Privacy screen.
10. **`features/onboarding/OnboardingViewModelTest.kt`**
    - Verifies `SavedStateHandle` restores an in-progress page and choices, skipping onboarding persists profile/goal/default-session preferences and finishes without Usage Access, and break types cannot become the default focus selection.
11. **`features/forest/ForestScreenTest.kt`**
    - Verifies the empty forest explains planting, exposes a non-visual canvas summary, and shows the start-first-focus CTA and stage progress. Also verifies owned environments equip in place while locked environments route to the Shop, and that owned decoration controls render.
12. **`features/settings/SettingsViewModelTest.kt`**
    - Verifies the settings default-session setter persists and rejects break selections, and that ambient preset/volume/playback setters update one DataStore key without clobbering the others.

## Running Tests

Use JDK 21 and the committed Gradle 9.3.1 wrapper:

```bash
JAVA_HOME=/opt/jdk-21 ./gradlew clean test lint assembleDebug --no-build-cache
```

The first Robolectric run downloads the 213 MB `android-all-instrumented` API 36 jar into the local Maven cache (`~/.m2/repository`); it is cached for later runs.

Phase 0.4 local result: **51 tests executed, 51 passed, 0 failed, 0 skipped** on JDK 21.0.8, Gradle 9.3.1, Robolectric 4.16.1 (`@Config(sdk = [36])`). This includes the new `FocusContextWorkflowTest` (snapshot immutability, metadata reward invariants, weekly-goal independence, full wipe, and CSV Unicode/multiline parsing), Room `2 -> 3` and chained `1 -> 3` migration coverage, window-scoped insight breakdowns, and the extended UI journey through starter routines and aborted-session history. `FocusViewModelCompletionTest` waits for asynchronous initialization readiness instead of racing the first DataStore emission. See [PHASE_0_4_REPORT.md](PHASE_0_4_REPORT.md) for the exact suite table and verification limits.

Phase 0.5 local result (clean build, `--no-build-cache`): **62 tests executed, 62 passed, 0 failed, 0 skipped** on JDK 21.0.8, Gradle 9.3.1, Robolectric 4.16.1. New coverage includes three onboarding ViewModel tests, two forest screen tests, two settings ViewModel tests, forest next-stage thresholds, `equipOwnedItem` purchase safety, default-session persistence/clamping, and independent ambient preference keys. The existing 51 Phase 0.1–0.4 tests still pass. See [PHASE_0_5_REPORT.md](PHASE_0_5_REPORT.md) for exact evidence and limits.

## Phase 0.6 Device and Release-Readiness Testing

Final local result (2026-12-01, JDK 21.0.12.1, committed Gradle 9.3.1 wrapper, `clean`,
`--no-build-cache`):

- **62 tests executed, 62 passed, 0 failed, 0 errors, 0 skipped**
- **Lint 0 errors, 63 warnings**
- Debug APK **20,675,293 bytes**, SHA-256
  `6a6b4c4580f86276b8e2d1bf90341c46654424b9d41e7bbfa188b336a805f254`
- The installed user-10 `base.apk` was pulled back and matched the host APK hash

The 62 tests are the same suite count as Phase 0.5. `PersistenceAndExportTest` now also
asserts the CSV share intent's `ClipData` item and `FLAG_GRANT_READ_URI_PERMISSION`.
`ForestScreenTest` now waits for the visible `Grove setting updated.` snackbar before
teardown so an asynchronous Room equip transaction cannot outlive the test database.

### Physical API 30 device pass (secondary user 10)

Executed and passed:

- fresh install, onboarding (`QA Tester`, 75 min/day, `Focused Work`, `Deep Work`), starter
  routines/categories, empty forest;
- update install over existing data;
- real Room v2 → v3 upgrade from the Phase 0.3 APK, with profile/goal/XP/streak/forest/theme
  preserved and no duplicate credit;
- timer start/pause/resume, screen lock/background, `am kill` process death, force-stop
  distinction, completion/reward-once;
- API 30 background completion notification (id 1001, `focus_session_complete`, importance
  3, correct text, worker `SUCCESS`, no duplicate);
- Usage Access denied/unavailable, grant (`Monitored (0)`), revoke;
- CSV Sessions (1,100 bytes / 8 lines) and Daily Stats (204 bytes / 5 lines), FileProvider
  probe read, share-sheet preview after the ClipData fix;
- full wipe → onboarding → empty Today/Forest/Challenges/Insights/History, no posted
  notifications, no pending user-10 alarms/jobs, user 0 intact;
- font scale 1.3×/2.0×, display size 480/540 dpi, phone landscape, split-screen, Follow
  System/Light/Dark themes;
- performance baseline: PSS ~120,968 KB, RSS ~228,592 KB; 1,440 frames, 215 janky
  (14.93%), 50th 10 ms, 90th 20 ms, 95th 42 ms, 99th 109 ms; cold start 2474 ms observed
  earlier.

Not executed or blocked: TalkBack/Switch Access, audio, Doze, reboot, rapid-tap/chain
edge cases, clock/timezone, reminders/quiet hours/channel-disable, API 33+ notifications,
API 26, API 36, tablet/320dp layouts, 150% font, all paid skins, CSV no-target/device
Unicode, post-migration note/reflection editing, warm start, CPU/battery profiling, and
onboarding skip. The full per-row status is in
[PHASE_0_6_DEVICE_MATRIX.md](PHASE_0_6_DEVICE_MATRIX.md). See
[PHASE_0_6_REPORT.md](PHASE_0_6_REPORT.md) for exact evidence and remaining blockers.

`connectedDebugAndroidTest` was not run because no emulator was available; the existing
instrumentation test only checks the package name. Device evidence came from ADB, UI
dumps, notification dumps, logcat, and a FileProvider probe.
