# Focus Forest Release Checklist — Google Play Internal Testing

**Release:** 1.0.0 (versionCode 1)
**Package:** `com.azanahmed.focusforest`
**Branch:** `phase-0.7/release-candidate-preparation`
**Checklist date:** 2026-12-03

Use this checklist for a Google Play **internal testing** release. Uploading to internal
testing is not the same as a public production release; see section 10.

Status values: `PASS`, `BLOCKED`, `NOT RUN`, `OWNER ACTION REQUIRED`.

## 1. Owner facts to complete first

- [ ] Legal publisher name: `[OWNER ACTION REQUIRED]`
- [ ] Privacy contact email: `[OWNER ACTION REQUIRED]`
- [ ] Postal address, if required: `[OWNER ACTION REQUIRED]`
- [ ] Privacy policy public HTTPS URL: `[OWNER ACTION REQUIRED]`
- [ ] Google Play developer account with access to create the app: `[OWNER ACTION REQUIRED]`
- [ ] Upload keystore created and backed up outside the repository: `[OWNER ACTION REQUIRED]`
- [ ] Store listing copy, screenshots, and support contact: `[OWNER ACTION REQUIRED]`
- [ ] Content rating and target-audience answers: `[OWNER ACTION REQUIRED]`

Do not commit a keystore, `key.properties`, passwords, or signing certificates containing
private material. Do not paste passwords into chat, issue trackers, or build logs.

## 2. Repository preflight

Run from the repository root:

```bash
git status --short
git rev-parse --abbrev-ref HEAD
git rev-parse HEAD
```

Expected:

- branch `phase-0.7/release-candidate-preparation`;
- clean working tree after the release commit;
- `main` untouched;
- no signing material tracked: `git ls-files | grep -Ei '\.(jks|keystore)$|key\.properties'`
  returns nothing.

Confirm the release identity in `app/build.gradle.kts`:

| Setting | Required value |
| :--- | :--- |
| `applicationId` | `com.azanahmed.focusforest` |
| `namespace` | `com.azanahmed.focusforest` |
| `versionCode` | `1` |
| `versionName` | `1.0.0` |
| `minSdk` | `26` |
| `targetSdk` | `36` |
| Release minification | Disabled unless separately validated |
| Release manifest | No release-specific manifest that weakens privacy controls |

Verify privacy invariants:

```bash
grep -R "android.permission.INTERNET" app/src/main/AndroidManifest.xml
grep -n "allowBackup" app/src/main/AndroidManifest.xml
```

The `INTERNET` grep must return nothing. `allowBackup` must be `false`.
`ACCESS_NETWORK_STATE` must be removed with `tools:node="remove"`.

## 3. Verification gate (debug + JVM + lint)

Use JDK 21 and the committed Gradle wrapper:

```bash
JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 \
  ./gradlew clean test lint assembleDebug --no-build-cache
```

Record:

- tests passed / total: `[RECORD]`
- lint errors / warnings: `[RECORD]`
- debug APK SHA-256: `[RECORD]`
- any failures and their disposition: `[RECORD]`

Release-variant checks:

```bash
JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 \
  ./gradlew :app:lintRelease :app:lintVitalRelease --no-build-cache
```

Note: this project exposes only `testDebugUnitTest`; `:app:testReleaseUnitTest` does not
exist. Do not invent a release unit-test result.

## 4. One-time upload-key setup (owner machine only)

Create the upload key outside the repository. The Play Console alias expected by
`app/build.gradle.kts` is `upload`.

```bash
mkdir -p ~/AndroidSigning/FocusForest
chmod 700 ~/AndroidSigning/FocusForest

keytool -genkeypair -v \
  -keystore ~/AndroidSigning/FocusForest/focus-forest-upload.jks \
  -alias upload \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000 \
  -dname "CN=Focus Forest Upload, O=[OWNER ORGANIZATION], C=[TWO-LETTER COUNTRY]"

chmod 600 ~/AndroidSigning/FocusForest/focus-forest-upload.jks
```

Back up the keystore and passwords in a secure location. Losing the upload key can
require a Play App Signing key reset. Do not create this key in CI or commit it.

Export credentials in the shell without echoing them:

```bash
export KEYSTORE_PATH="$HOME/AndroidSigning/FocusForest/focus-forest-upload.jks"
read -rsp "Store password: " STORE_PASSWORD; echo
read -rsp "Key password: " KEY_PASSWORD; echo
export STORE_PASSWORD KEY_PASSWORD
```

If the store and key passwords are the same, enter the same value twice. Clear them
when finished:

```bash
unset STORE_PASSWORD KEY_PASSWORD
```

## 5. Build the signed Android App Bundle

```bash
JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 \
  ./gradlew --no-daemon clean :app:bundleRelease
```

Expected output:

```text
app/build/outputs/bundle/release/app-release.aab
```

A release bundle is not a debug APK. Do not upload `app-debug.apk`.

If the build fails at `:app:signReleaseBundle` because the keystore is missing, stop and
complete section 4. Do not disable signing or fake an artifact.

## 6. Verify the AAB

```bash
AAB=app/build/outputs/bundle/release/app-release.aab
ls -l "$AAB"
sha256sum "$AAB"
jarsigner -verify -verbose -certs "$AAB" | tail -20
unzip -l "$AAB" | sed -n '1,40p'
```

Optional, if `bundletool` is installed:

```bash
bundletool validate --bundle="$AAB"
bundletool dump manifest --bundle="$AAB" | grep -E 'package=|versionCode|versionName|minSdkVersion|targetSdkVersion'
```

Record:

- AAB size: `[RECORD]`
- AAB SHA-256: `[RECORD]`
- signing certificate SHA-256 (from `keytool -list -v -keystore ... -alias upload`):
  `[RECORD — do not record passwords]`
- `jarsigner` verification result: `[RECORD]`

Confirm the bundle contains no `INTERNET` permission and no unexpected native
libraries, SDKs, or permissions. If `bundletool` is unavailable, inspect the merged
release manifest from the Gradle build and the AAB archive listing.

## 7. Play Console setup — internal testing

- [ ] Create the app with package `com.azanahmed.focusforest`.
- [ ] Select app category and contact details.
- [ ] Enroll in **Play App Signing** (Google manages the app-signing key; the local key
      is only the upload key).
- [ ] Complete **App content** declarations:
  - [ ] Privacy policy URL.
  - [ ] Data safety form using `docs/PLAY_DATA_SAFETY.md`.
  - [ ] Ads: no.
  - [ ] App access: no login required.
  - [ ] Content rating questionnaire.
  - [ ] Target audience and children's policy.
  - [ ] Government / financial / health declarations: no.
  - [ ] News app: no.
  - [ ] Data deletion: yes, in-app.
- [ ] Complete the store listing:
  - [ ] App name, short description, full description.
  - [ ] App icon: `docs/store-assets/play-store-icon-512.png`.
  - [ ] Feature graphic: `docs/store-assets/play-store-feature-graphic-1024x500.png`.
  - [ ] At least two phone screenshots captured from the release build.
  - [ ] Support email and website, if any.
- [ ] Create an **Internal testing** release.
- [ ] Upload the signed AAB.
- [ ] Add release notes.
- [ ] Add tester email addresses / Google Group.
- [ ] Roll out the internal test.
- [ ] Copy the opt-in link and distribute it to testers.

## 8. Post-upload verification

- [ ] Play Console accepts the AAB without signing or manifest errors.
- [ ] Play App Signing shows the expected upload certificate.
- [ ] Install from the internal-testing opt-in link on a clean device or clean user.
- [ ] Launch onboarding and complete it.
- [ ] Start, pause, resume, and complete one focus session.
- [ ] Confirm one tree is planted and rewards are granted once.
- [ ] Confirm notifications behave according to the OS permission state.
- [ ] Confirm Settings → Privacy & Data → Delete All Local Data works.
- [ ] Confirm the installed app has no Internet permission in its app info.
- [ ] Record the Play Console version code and upload time.
- [ ] Collect tester feedback before promoting further.

## 9. Release artifact record

| Field | Value |
| :--- | :--- |
| AAB path | `app/build/outputs/bundle/release/app-release.aab` |
| AAB size | `[RECORD]` |
| AAB SHA-256 | `[RECORD]` |
| Version code | `1` |
| Version name | `1.0.0` |
| Upload certificate SHA-256 | `[RECORD]` |
| Play Console release name | `[RECORD]` |
| Internal test opt-in URL | `[RECORD]` |

## 10. Internal testing vs. public production

**Internal testing ready** means the signed AAB installs through Play, the listing and
policy declarations are complete, and the internal testers can exercise the app.

**Public production ready** additionally requires, at minimum:

- [ ] A completed closed test if Google requires one for this developer account
      (requirements vary; check the current Play Console policy for new personal
      accounts).
- [ ] A stable privacy-policy URL and completed legal review.
- [ ] Final content rating, target-audience, and Data Safety review.
- [ ] Production screenshots, descriptions, and support details.
- [ ] A tested rollback/staged-rollout plan.
- [ ] Confirmation that the upload key is backed up and access is controlled.
- [ ] A final production build with a new `versionCode` if the internal build was
      already uploaded.
- [ ] Review of any remaining `NOT RUN` device checks in the Phase 0.7 report.

Do not describe an internal-testing upload as a public production release.

## 11. Signing troubleshooting

| Symptom | Cause | Action |
| :--- | :--- | :--- |
| `storeFile ... doesn't exist` | `KEYSTORE_PATH` unset or wrong | Create/point to the upload keystore outside the repo |
| `Keystore was tampered with, or password was incorrect` | Wrong store/key password | Re-enter via `read -s`; do not log it |
| `Alias <upload> does not exist` | Wrong alias or keystore | Use alias `upload` or update the owner key |
| Play rejects upload certificate | Key changed since enrollment | Use Play App Signing key reset flow; do not generate random keys repeatedly |
| AAB unsigned | Build ran without env credentials | Re-run with credentials exported; never upload an unsigned bundle |
