# Phase 0.7 Release Candidate Report

**Project:** Focus Forest
**Branch:** `phase-0.7/release-candidate-preparation`
**Base commit:** `60154722097beb33f09e008e674ec945865af772`
**Report date:** 2026-12-03
**Release candidate:** 1.0.0 (versionCode 1)
**Package:** `com.azanahmed.focusforest`

## Status summary

| Area | Status |
| :--- | :--- |
| Base verification and branch creation | PASS |
| Artwork rights (`ASSET-01`) | PASS |
| Phase 0.6 remote CI verification | PASS |
| Phase 0.7 remote CI | NOT RUN — branch intentionally not pushed |
| Privacy policy and Data Safety worksheet | PASS (owner placeholders remain) |
| Release configuration audit | PASS |
| Signed release AAB | BLOCKED / OWNER ACTION REQUIRED — no upload key |
| Release lint and JVM tests | PASS — 62/62 tests, lint 0 errors / 58 warnings (debug and release) |
| API 30 device closure checks | PASS — Doze, reboot recovery, ambient audio focus, and basic TalkBack journey |
| API 26 and API 36 runtime checks | BLOCKED — no usable images/AVDs |
| Android 13+ notification permission states | BLOCKED — no Android 13+ device |
| Clean worktree and final commit | PASS — release commit `c17a31b`; report commit is branch HEAD |

## 1. Base, branch, and Git status

- The Phase 0.6 branch and remote both resolved to
  `60154722097beb33f09e008e674ec945865af772`.
- Phase 0.6 GitHub Actions run `46678730487` completed successfully at that commit.
- `phase-0.7/release-candidate-preparation` was created from that exact commit.
- `main` was not modified, reset, or force-pushed.
- Final implementation commit:
  `c17a31bc4e8886cb83d6e7e91b060cdf204004cc`.
- Final report commit / branch HEAD: the commit containing this report; verify with
  `git log -1 --format=%H`.
- Worktree: clean after the report commit.

## 2. Artwork rights resolution (`ASSET-01`)

The unresolved JPEGs and derived launcher PNGs were replaced with original
project-authored vector artwork:

- `app/src/main/res/drawable/ic_launcher_background.xml` — new gradient background.
- `app/src/main/res/drawable/ic_launcher_foreground.xml` — new sun-and-pine launcher mark.
- `app/src/main/res/drawable/img_onboarding_grove.xml` — new onboarding grove
  illustration.
- `app/src/main/java/com/azanahmed/focusforest/features/onboarding/OnboardingScreen.kt` —
  now references `img_onboarding_grove`.
- `app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml` and `ic_launcher_round.xml` —
  continue to use the adaptive vector foreground/background.
- `docs/store-assets/play-store-icon-512.png` and
  `docs/store-assets/play-store-feature-graphic-1024x500.png` — original Play listing
  graphics derived from the new artwork.

Removed after reference checks:

- `app/src/main/res/drawable/img_onboarding_forest.jpg`
- `app/src/main/res/drawable/ic_launcher_art.jpg`
- all density-specific `mipmap-*/ic_launcher*.png`

No source or resource still references the deleted files. The app was built and the new
onboarding artwork and adaptive launcher icon were visually checked on the physical
device. The rights record is in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

**Status: PASS.** The old raster rights issue is removed from the 1.0.0 distribution. The
owner should still confirm the legal copyright holder name used in the Play listing.

## 3. CI

The Phase 0.6 branch push passed:

- Run: `46678730487`
- URL: https://github.com/AzanAhmed62/Focus-Forest/actions/runs/46678730487
- Event: `push`
- Head SHA: `60154722097beb33f09e008e674ec945865af772`
- Result: `completed` / `success`
- Workflow: `Android CI`
- Job: `Build, test, lint and assemble`

The Phase 0.7 trigger now includes `phase-0.7/**` in
`.github/workflows/android-ci.yml`. The Phase 0.7 branch was **not pushed automatically**,
so there is no Phase 0.7 remote run to report. Local verification is not presented as a
substitute for remote CI.

**Status:** Phase 0.6 PASS; Phase 0.7 NOT RUN (branch not pushed).

## 4. Privacy and Play documentation

Created:

- [PRIVACY_POLICY.md](PRIVACY_POLICY.md) — local profile/preferences, focus history,
  routines/categories, notes/reflections, rewards/forest, optional Usage Access,
  notifications, user-initiated CSV export, local deletion, and the absence of accounts,
  analytics, ads, cloud sync, and network permissions. Owner/legal placeholders are
  clearly marked.
- [PLAY_DATA_SAFETY.md](PLAY_DATA_SAFETY.md) — recommended Play Console answers: no data
  collected, no data shared, deletion available, no independent security review. It
  distinguishes local processing from off-device transfer and records the
  user-initiated CSV export exception.
- [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md) — preflight, signing, AAB build/verify,
  Play Console internal-testing setup, post-upload checks, artifact record, and the
  internal-testing versus production distinction.

The policy and worksheet were checked against the manifest and source. The app has no
`INTERNET` permission, no analytics/ads/account/cloud SDK, `allowBackup="false"`, a
non-exported cache-only `FileProvider`, and an in-app full wipe.

Owner placeholders that remain: legal publisher name, privacy contact email, postal
address if required, public policy URL, target audience, content rating, and store
listing copy/screenshots.

**Status: PASS for the release-candidate drafts; OWNER ACTION REQUIRED before
publication.**

## 5. Release configuration and signing

Verified in `app/build.gradle.kts`:

| Setting | Value |
| :--- | :--- |
| `applicationId` | `com.azanahmed.focusforest` |
| `namespace` | `com.azanahmed.focusforest` |
| `versionCode` | `1` |
| `versionName` | `1.0.0` |
| `minSdk` | `26` |
| `targetSdk` | `36` |
| `compileSdk` | `36.1` |
| Release minification | Disabled (`isMinifyEnabled = false`) |
| Release manifest | None that weakens privacy controls |
| Signing | Env `KEYSTORE_PATH`, `STORE_PASSWORD`, `KEY_PASSWORD`; alias `upload` |

`./gradlew :app:bundleRelease` reached `:app:signReleaseBundle` and failed because the
configured upload keystore
`/home/aizen/Data/FlutterProjects/Focus-Forest/my-upload-key.jks` does not exist. No
keystore exists at the default or expected owner location. No credential was invented,
printed, or committed. No AAB was produced or uploaded. The failure is the intended
fail-closed behavior.

The exact one-time key-generation, environment export, build, and verification commands
are in [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md) section 4–6. The key must be created
outside the repository; the environment variables must never be committed or pasted into
logs.

**Status: release configuration PASS; signed AAB BLOCKED / OWNER ACTION REQUIRED.**

## 6. Build, test, and lint

Final clean verification used JDK 21.0.12.1, two Gradle workers, and a 2 GB Gradle heap:

```bash
JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 ./gradlew clean test lint assembleDebug --no-build-cache
```

- Result: `BUILD SUCCESSFUL`.
- JVM tests: **62/62 passed**. The project exposes only the debug unit-test task;
  `:app:testReleaseUnitTest` does not exist. Release production code is compiled by
  `:app:bundleRelease` (which reached signing) and analyzed by `:app:lintRelease`; no
  release-only unit-test task is claimed.
- Debug lint: **0 errors / 58 warnings**.
- Debug APK: `app/build/outputs/apk/debug/app-debug.apk`, **19,459,264 bytes**, SHA-256
  `3a0b659918b82cd531fa74ac296ff55895960d0978268950ab28c7dccbc77ff1`.
  The copy installed on device user 10 matched this hash.
- Release lint: `:app:lintRelease` completed `BUILD SUCCESSFUL`; the release report
  contained **0 errors / 58 warnings**.
- Release merged manifest checked: no `INTERNET` and no `ACCESS_NETWORK_STATE`.
  Declared permissions are `PACKAGE_USAGE_STATS`, `POST_NOTIFICATIONS`, `WAKE_LOCK`,
  `RECEIVE_BOOT_COMPLETED`, `FOREGROUND_SERVICE`, and the AndroidX internal
  `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`. `allowBackup="false"`; the cache-only
  `FileProvider` is `exported="false"`.
- Release minification/shrinking remains disabled; none was enabled during this phase.

No signed release AAB was generated because signing is blocked by the missing upload key
(section 5). The debug APK is a test artifact, not a distributable Play artifact.

## 7. Device and runtime checks

Physical device: OnePlus 6T (`7cdf8c61`), Android 11 / API 30, isolated secondary
user 10. The final debug APK was reinstalled over the existing test data and the installed
copy's SHA-256 matched the local build.

| Check | Result |
| :--- | :--- |
| Doze completion | PASS — a 5-minute focus session completed in deep idle; exactly one tree/seed was granted, with no duplicate reward. |
| Reboot with active timer | PASS (observed) — after reboot the timer resumed at 18:37 remaining with “Growing Scots Pine”. Further reboot variants were stopped at the owner's request. |
| Reboot with expired deadline | PASS — recorded as `Interrupted` at 5/5 min with 0 XP and 0 seeds; no fabricated completion or reward. |
| Ambient audio | PASS — Soft Rain start/stop, audio-focus ownership, pause when YouTube took focus, and no auto-resume after permanent focus loss were verified. |
| TalkBack | PASS (basic journey) — Today → Focus → timer Pause/Resume → Forest, including labels and the paused-state announcement. |
| Switch Access | NOT RUN — no switch-navigation pass was performed. |
| Android 13+ notification permission granted/denied | NOT RUN / BLOCKED — no Android 13+ device or usable emulator image. |
| API 26 runtime | NOT RUN / BLOCKED — no usable API 26 system image/AVD. |
| API 36 runtime | NOT RUN / BLOCKED — no usable API 36 system image/AVD. |

After the pass, the test focus session was ended early, TalkBack and touch exploration
were disabled, and user 0 was left untouched.

## 8. Remaining owner actions

1. Create the upload keystore outside the repository using the release checklist
   command; back it up securely.
2. Export `KEYSTORE_PATH`, `STORE_PASSWORD`, and `KEY_PASSWORD`; run the signed
   `:app:bundleRelease`; record AAB path, size, SHA-256, and upload certificate.
3. Complete the privacy-policy placeholders and publish the policy at a public HTTPS URL.
4. Complete the Play Console app, store listing, content rating, target audience, and
   Data Safety form.
5. Capture at least two phone screenshots from the release build.
6. Push the branch and let the Phase 0.7 CI workflow run; inspect the result.
7. Upload the signed AAB to internal testing and complete the post-upload checks.
8. Decide and implement the distribution mechanism for Apache 2.0/OFL notices before
   public production.
9. Before public production, close or explicitly accept the unexecuted runtime matrix:
   API 26 and API 36 devices/emulators, Android 13+ notification-permission states, and
   Switch Access navigation.

## 9. Internal testing versus public production

**Internal testing ready** requires the signed AAB, a Play Console app, a privacy-policy
URL, completed declarations, and testers. It does not require the production rollout
review.

**Public production ready** additionally requires the closed-testing requirement
applicable to the developer account, final legal review, production listing assets and
screenshots, a reviewed Data Safety form, a rollback/staged-rollout plan, and a new
version code after any internal upload.

The current branch is **not** an uploaded internal-testing release and is **not** public
production ready because the signed AAB and owner Play Console setup are still blocked.

## 10. Final handoff

- Exact push command: `git push -u origin phase-0.7/release-candidate-preparation`
- Do not merge into `main` until the owner has reviewed the report and completed signing.
- Implementation commit: `c17a31bc4e8886cb83d6e7e91b060cdf204004cc`.
- Branch HEAD: the commit containing this report; verify with
  `git log -1 --format=%H`.
- Worktree: clean after the report commit.
