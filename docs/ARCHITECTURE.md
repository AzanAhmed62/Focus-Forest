# Architecture

Focus Forest follows single-Activity MVVM with manual constructor dependency injection (`AppContainer`), clean separation between pure Kotlin domain engines, Room + DataStore persistence, Android platform gateways, background workers, and Jetpack Compose UI.

## Package Layout (`app/src/main/java/com/azanahmed/focusforest/`)

- **`core/`**
  - `di/AppContainer.kt`: Application-scoped manual dependency graph.
  - `time/ClockProvider.kt`: Wall-clock, monotonic elapsed realtime, boot count, and timezone abstraction (`SystemClockProvider`) for deterministic timing and tests.
  - `monetization/EntitlementGateway.kt`: Local honest entitlement abstraction (`LocalFreeEntitlementGateway`) keeping all local features open with zero simulated IAP/pro unlocks.
  - `util/CsvExporter.kt`, `util/ShareFormatter.kt`: `FileProvider` CSV exports and usage-free share summaries.
- **`domain/`**
  - `model/`: Pure models (`FocusModels.kt`, `UsageModels.kt`, `ChallengeModels.kt`, `GamificationModels.kt`).
  - `engine/`: Pure, testable business logic:
    - `FocusTimerEngine.kt`: Monotonic countdowns, pause/resume, reboot recovery (`ReadyToComplete`, `Active`, `InterruptedAfterReboot`), abort states.
    - `ChainStateMachine.kt`: Pure, side-effect-free Pomodoro Chain transitions shared by the worker, ViewModel, and cold-start recovery (single progress rule, completion, interruption pause).
    - `XpLevelEngine.kt`: XP & Seed reward rules (strictly `0 XP` and `0 seeds` for restorative breaks), level thresholds, streak milestones.
    - `UsageAnalyticsEngine.kt`: Millisecond-first app aggregation, `SnapshotCompleteness` classification, completed-day and 7v7 baseline comparison.
    - `ChallengeEngine.kt`: Deterministic daily/weekly generation, custom bounds validation, period expiration, side-effect-free evaluation (`ChallengeEvaluationOutput`).
    - `InsightsAnalyticsEngine.kt`: 7/30/90-day windows, genuine `startedAtWallMs` time-of-day buckets, session-type breakdown, category/routine breakdowns from completed sessions in the selected window, average completed-block duration, monthly streak calendar grids.
    - `AchievementEngine.kt`, `StreakCalculator.kt`, `ForestGrowthEngine.kt`.
- **`data/`**
  - `local/db/`: `FocusForestDatabase` (Room v3 + `MIGRATION_1_2` + `MIGRATION_2_3` + schema export), DAOs, entities including `FocusRoutineEntity`, `FocusCategoryEntity`, `RewardLedgerEntity`, mappers.
  - `local/datastore/UserPreferencesDataStore.kt`: Onboarding state, theme, notification preferences, active timer & chain snapshots (including routine/category snapshots), ambient audio settings, the default single-session type/length, monitored packages, daily usage budget, and the independent weekly goal (initialized once from `daily × 7`).
  - `repository/`:
    - `RewardAuthority.kt`: Single transactional ledger authority (`reward_ledger`) preventing duplicate reward credits across ViewModels, workers, challenges, achievements, and milestones, plus anti-farm custom challenge caps (`3/day`).
    - `FocusRepository.kt`: Focus session & Pomodoro chain persistence + completion transactions. Chain continuation is serialized with a `Mutex`, guarded by `lastAdvancedSessionId` (exactly-once progression) and persisted atomically with the next timer (`saveChainAndTimer`); `recoverChainState()` reconciles chain + timer + session after process death or WorkManager-only completion, refuses to attach a timer from another chain, and completion/abort clear the active timer only when it still matches the finished session (`clearActiveTimerIfSession`). Completed sessions copy routine/category snapshots; `updateSessionMetadata` uses a narrow SQL update that can only change `note`/`reflection` on finished sessions.
    - `FocusContextRepository.kt`: Local-only routine and category CRUD, validation, pinning, archive/delete, starter-template seeding, and snapshot propagation into the existing timer/chain models.
    - `ChallengeRepository.kt`: Challenge generation, custom challenge CRUD/validation/archiving, atomic reward evaluation, and a `challengeHistory` flow for archived, expired, and past-period challenges.
    - `UsageRepository.kt`: Coalesced (`Mutex` + `CompletableDeferred`) 30s-cached Android usage polling, 14-day history backfill, budget updates. Coroutine cancellation is propagated instead of being converted into a cached usage error.
    - `ShopAndForestRepository.kt`: Catalog seeding, Leaf Points spending, equipping themes/environments/decorations, and `equipOwnedItem` so the Forest screen can never implicitly purchase a locked item.
    - `DataManagementRepository.kt`: CSV export intents and full atomic wipe (`deleteAllLocalData`).
- **`platform/`**
  - `usage/UsageStatsGateway.kt`, `AndroidUsageStatsGateway.kt`: `PACKAGE_USAGE_STATS` check, least-privilege launcher queries, typed `UsageQueryResult`, safe system/shared-lib icon exclusion. Platform-query cancellation is rethrown rather than wrapped as a usage failure.
  - `audio/AmbientSoundEngine.kt`: Procedural PCM `AudioTrack` synthesizer (`SOFT_RAIN`, `FOREST_WIND`, `OCEAN_WAVES`, `HEARTH_FIRE`, `BROWN_NOISE`) with audio-focus handling, becoming-noisy pause, lifecycle-aware start/pause, guarded `AudioTrack` state/write checks, single-loop mutex, cancellation propagation, and release in `finally`.
- **`notifications/`**
  - `NotificationHelper.kt`: Notification channels (`focus_session_complete`, `focus_gentle_reminders`), API 33+ permission check, quiet-hours enforcement.
  - `FocusWorkers.kt`: `SessionCompletionWorker` (`SessionCompletionCoordinator`), `FocusReminderWorker`, `WeeklySummaryWorker` (`WeeklySummaryCoordinator`), and `FocusWorkers` central scheduler/canceller. Recovered chain timers are evaluated against the monotonic clock and rescheduled for their remaining duration rather than a fresh full block; worker cancellation is rethrown.
- **`features/` & `navigation/` & `ui/`**
  - StateFlow ViewModels + Compose screens for `onboarding`, `home` (Today), `focus`, `routines`, `history`, `challenges`, `insights`, `forest`, `shop`, `settings`, and `privacy`.
  - Today leads with greeting/date, today's focus, and one obvious start/resume action, followed by active session/chain context, rhythm stats, pinned routines, weekly intention, recent activity, challenge, a small forest preview, and optional usage last.
  - Onboarding is a three-page, skippable flow (welcome, rhythm, first session). It writes the profile, daily goal, and default session preference before marking onboarding complete, so navigation disposal cannot cancel the writes. `SavedStateHandle` preserves in-progress choices across process recreation.
  - Forest is the main product surface: a deterministic stage-aware canvas, empty-state CTA, plantable-species counts, owned environments, decoration placement, timeline, milestones, and a text summary for non-visual access. `ForestIllustrationCanvas` derives stable per-tree variation from persisted tree ids and draws a static scene; it has no infinite idle animation.
  - Settings is grouped into Appearance, Focus, Goals, Audio, Notifications, Privacy & data, and About. The default session preference is applied by `FocusViewModel` only when no timer or chain is active, so recovery never rewrites a running session.
  - `ui/theme/Dimens.kt` provides spacing, radius, size, and motion tokens; `Color.kt`/`Theme.kt` add semantic forest colors for light and dark themes; `CommonComponents.kt` provides token-based cards, section headers, icon buttons, and empty states. The focus countdown exposes explicit spoken-duration semantics for screen readers.

## Routines, Context, and Historical Integrity

- A routine is a template, never a live timer. Starting one copies its configuration and name/category snapshots into `ChainConfig` and `ActiveTimerState`; the existing `FocusTimerEngine` and `ChainStateMachine` remain the only timer/chain authorities.
- Sessions store `routineId`/`categoryId` for filtering plus `routineNameSnapshot`/`routineSnapshot`/`categoryNameSnapshot` for display. There are no foreign keys, so renaming, archiving, or deleting a template cannot rewrite an active session or completed history.
- Notes and reflections are written only through `updateSessionMetadata`, which cannot touch reward, duration, status, or ledger columns. They never feed XP, seeds, trees, achievements, or challenges.
- History queries are bounded and filtered in SQL; default views include finished sessions (`COMPLETED`, `ABORTED`, `INTERRUPTED`).

## Reliability Invariants

- A session reward is credited at most once through `reward_ledger`, even when foreground completion, a worker, and cold-start recovery race.
- A late duplicate completion cannot clear a newer chain-step timer.
- An interrupted chain step is parked for explicit user action and cannot clear a newer pending step.
- Cancellation is never treated as a storage failure, usage failure, or audio failure.
- Routine/category edits and deletion cannot mutate an active timer or completed history; display always uses session snapshots.
- Metadata edits cannot change rewards, durations, status, or the reward ledger.
- Forest stage and level are derived only from persisted lifetime Seeds; spending Leaf Points never reduces growth, and breaks never add a tree, Seed, or Leaf Point.
- The saved default session preference is applied only when no timer or chain is active; timer/chain recovery always wins.
- Forest artwork is deterministic for persisted tree ids and static by default; reduced-motion settings disable decorative motion, and no infinite background animation runs.
- Room is version 3 with genuine, non-destructive `MIGRATION_1_2` and `MIGRATION_2_3` migrations; no destructive fallback is registered.

## Phase 0.6 Reliability and Device-Validation Notes

Phase 0.6 made no architectural change to the timer, Room schema, reward authority,
permissions, or dependencies. It closed four device-observed defects and one test race:

- **In-process background completion:** when the UI ticker finishes a session while the
  process is alive but not foreground, the scheduled completion worker sees no active
  timer. `FocusViewModel` therefore posts the completion notification itself after a
  non-duplicate completion; worker-only and process-death completion remain unchanged.
  The reward authority is still the single idempotency boundary.
- **CSV share grants:** `CsvExporter.buildShareCsvIntent` sets `ClipData` on the share
  intent in addition to `EXTRA_STREAM` and `FLAG_GRANT_READ_URI_PERMISSION`, so API 30+
  share-sheet previews and receiving apps get a valid temporary grant. The provider
  remains non-exported and cache-only.
- **Large-text layout:** the Today header and in-progress session row use weighted
  children and explicit max-lines/ellipsis so the greeting, Settings gear, and `Open`
  action remain usable at large font/display sizes. Bottom-nav labels are single-line and
  may ellipsize at extreme scales; icons and content descriptions remain.
- **Test teardown:** `ForestScreenTest` waits for the visible equip confirmation before
  closing its in-memory Room database, preventing an asynchronous transaction from
  leaking an uncaught exception.
- **Real upgrade and wipe:** the v2 → v3 migration and the full local-data wipe were
  executed on secondary user 10 of the physical API 30 device. The data-preservation
  invariants are documented in [PHASE_0_6_REPORT.md](PHASE_0_6_REPORT.md).

No network permission, account, backend, or new persistent table was introduced.

## Future Backend Boundary

Focus Forest currently has no backend, accounts, or network permission. Any future server-backed feature must preserve the local-first guarantees documented in [FUTURE_BACKEND_BOUNDARIES.md](FUTURE_BACKEND_BOUNDARIES.md).
