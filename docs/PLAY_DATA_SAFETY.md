# Google Play Data Safety Decision Worksheet

**App:** Focus Forest
**Package:** `com.azanahmed.focusforest`
**Version covered:** 1.0.0 (versionCode 1)
**Worksheet date:** 2026-12-03
**Status:** Release-candidate worksheet. The Play Console form must be completed by the
account owner; this document records the evidence and the recommended answers.

> This is an engineering worksheet, not legal advice. Re-check the current Play Console
> wording when the form is submitted, because Google occasionally changes question
> structure.

## 1. Recommended top-level answers

| Play Console question | Recommended answer | Evidence |
| :--- | :--- | :--- |
| Does your app collect or share any of the required user data types? | **No** | The merged manifest has no `INTERNET` permission. No analytics, ads, crash-reporting, account, or cloud SDK is active. Nothing is transmitted to the developer or a developer-operated server. The only app-to-app transfer is the CSV export, which the user specifically initiates and directs by choosing a receiving app; Google's user-initiated-action exception applies when the user reasonably expects the transfer. |
| Is all of the user data collected by your app encrypted in transit? | **Not applicable** (no data collected) | No network transmission exists. Do not answer "yes" as if a transport existed. |
| Do you provide a way for users to request that their data be deleted? | **Yes** | **Settings → Privacy & Data → Delete All Local Data** wipes Room, DataStore, cached exports, notifications, and scheduled work. |
| Do you commit to follow the Play Families policy? | **Not applicable** unless the owner later targets children | The app is a general-audience productivity app. Owner must confirm target audience. |
| Have you had an independent security review? | **No** | No independent review has been performed. Do not claim one. |
| Is your app's data collection limited to what is described? | **Yes** | Local-only processing; no collection. |

## 2. Data types — collection and sharing

Under Google Play's Data Safety definitions, data processed only on the device and not
sent off the device is **not collected**. Focus Forest has no network capability and does
not transmit data to a developer server. The CSV export does hand a file to another app
on the device, so it must be assessed under Google's separate data-sharing rules.

| Data type | Collected? | Shared? | Local use |
| :--- | :--- | :--- | :--- |
| Name (optional display name) | No | No | Onboarding profile, greeting |
| Email address | No | No | Not requested |
| User IDs | No | No | No account or identifier |
| Address, phone number | No | No | Not requested |
| Race, ethnicity, political or religious beliefs, sexual orientation | No | No | Not requested |
| Financial info | No | No | Not requested; no billing SDK |
| Health and fitness | No | No | Focus sessions are productivity records, not health data |
| Messages, contacts, calendar, call logs, SMS | No | No | No permission or access |
| Photos, videos, audio files | No | No | Not accessed; ambient audio is synthesized on-device |
| Files and docs | No | No | CSV is created locally only on user action and handed to a user-chosen app |
| Other user-generated content (notes, reflections, routines, categories) | No | No | Stored locally; never transmitted by the app |
| App activity / in-app actions | No | No | Focus history is stored locally |
| App info and performance (crash logs, diagnostics) | No | No | No crash or analytics SDK |
| Device or other IDs | No | No | Advertising ID not accessed |
| Location | No | No | No location permission |
| Web browsing history | No | No | Not accessed |
| Installed apps / app usage | No | No | Optional Usage Access reads on-device usage summaries; never transmitted |

### User-initiated CSV export

Google's current Data Safety guidance explicitly excludes a transfer from the sharing
declaration when it is based on a specific action initiated by the user and the user
reasonably expects the data to be shared (or the transfer is covered by a qualifying
prominent disclosure and consent). Focus Forest's CSV flow is designed to fit the
user-initiated-action exception:

- The user taps the export control.
- Focus Forest creates the CSV in its private cache.
- Android's share sheet opens and the user chooses the receiving app.
- The app grants that selected recipient temporary read access to the chosen file.
- Focus Forest does not transmit the file to its own server or automatically send it to
  any recipient.

On that basis, this worksheet recommends **No** for collection and **No** for sharing in
the Data Safety summary, while the privacy policy explicitly explains the user-directed
transfer and the recipient's responsibility. This conclusion depends on the actual
release UX continuing to make the export and recipient choice explicit. If the flow is
changed to automatic transfer, background transfer, or a transfer the user would not
reasonably expect, reassess the declaration and disclose sharing as required.

If the owner later adds automatic upload, cloud sync, analytics, crash reporting, ads,
or any SDK that transmits data, this worksheet and the privacy policy must be updated
before that build is uploaded.

## 3. Data accessed locally (not "collected" under Play definitions)

This inventory is for transparency and Play policy review.

| Local data | Stored in | Purpose | User control |
| :--- | :--- | :--- | :--- |
| Optional display name, intention, goals | Room + DataStore | Personalize onboarding and goals | Edit in Settings; full wipe |
| Focus sessions, breaks, timer/chain state | Room + DataStore | Timer, history, recovery | Delete history/wipe |
| Notes and reflections | Room | User-authored session context | Edit/delete; full wipe |
| Routines and categories | Room | Reusable focus planning | Edit/delete; full wipe |
| XP, seeds, Leaf Points, achievements, challenges | Room | Local rewards and forest growth | Full wipe |
| Forest trees, shop ownership, decorations | Room | Local forest experience | Full wipe |
| Notification, quiet-hours, theme, audio preferences | DataStore | App behavior | Edit in Settings; full wipe |
| Optional app-usage snapshots and monitored-app list | Room | Usage insights | Disable monitoring deletes snapshots; revoke Usage Access; full wipe |
| CSV exports | App cache | User-initiated portability | Delete All Local Data; clears cache |

## 4. Permissions review

| Permission | Play policy area | Review |
| :--- | :--- | :--- |
| `PACKAGE_USAGE_STATS` | Special app access; sensitive data | Optional; prominent in-app disclosure before opening system settings; consent stored locally; monitoring can be disabled and snapshots deleted. Not required for core functionality. |
| `POST_NOTIFICATIONS` | Runtime permission (Android 13+) | Optional; requested only with notification features; user can deny/revoke. |
| `WAKE_LOCK`, `RECEIVE_BOOT_COMPLETED`, `FOREGROUND_SERVICE` | Normal lifecycle permissions | Used for reliable timer completion and reboot recovery; no personal-data access. |
| Launcher `<queries>` | Package visibility | Limited to `MAIN`/`LAUNCHER` intent; used only for optional usage insights. No `QUERY_ALL_PACKAGES`. |
| `ACCESS_NETWORK_STATE` | Manifest hygiene | Explicitly removed in the merged manifest; no network-constrained work. |
| `INTERNET` | — | Not declared. |

### Usage Access disclosure evidence

The disclosure dialog (`UsageAccessDisclosureDialog`) is shown before the app opens
Android's Usage Access settings. It states that usage data is optional, processed 100%
locally, never transmitted or shared with ads, and can be excluded or deleted. The
disclosure text is in `app/src/main/res/values/strings.xml`
(`usage_disclosure_title`, `usage_disclosure_body`) and the dialog is implemented in
`app/src/main/java/com/azanahmed/focusforest/ui/components/CommonComponents.kt`.

Call sites that gate the system settings intent: Today, Insights, Settings, and Privacy &
Data. The app does not request Usage Access during onboarding and does not require it for
any core feature.

## 5. Security practices answers

| Question | Answer | Notes |
| :--- | :--- | :--- |
| Data encrypted in transit | N/A | No data leaves the device. |
| Data deletion mechanism | Yes | In-app full wipe plus uninstall. |
| Committed to Play Families policy | N/A / owner decision | Do not opt in unless the app is actually directed to children. |
| Independent security review | No | Not performed. |

## 6. Store listing and policy declarations

- **Ads:** No ads.
- **In-app purchases:** None in 1.0.0. The shop uses local Leaf Points only.
- **Account creation / login:** None.
- **App access:** All functionality is available without credentials.
- **Government app:** No.
- **Financial features:** No.
- **Health features:** No medical or health claims.
- **News app:** No.
- **Data safety:** No off-device collection; no separately reportable sharing for the explicit user-initiated CSV share exception; deletion available.
- **Privacy policy URL:** `[OWNER ACTION REQUIRED: host docs/PRIVACY_POLICY.md at a public HTTPS URL and paste that URL into Play Console]`
- **Target audience:** `[OWNER ACTION REQUIRED: select the intended age groups; confirm whether the app is child-directed]`
- **Content rating questionnaire:** `[OWNER ACTION REQUIRED: complete in Play Console]`

## 7. Owner actions

1. Complete the placeholders in `docs/PRIVACY_POLICY.md`.
2. Publish the policy at a stable public HTTPS URL.
3. Re-verify the merged manifest immediately before upload:
   `./gradlew :app:processReleaseMainManifest` then inspect
   `app/build/intermediates/merged_manifests/release/AndroidManifest.xml` (path may vary
   by AGP version) for `INTERNET`.
4. Submit the Data Safety form using the answers above.
5. If any future build adds network, analytics, ads, accounts, billing, or cloud sync,
   stop and redo this worksheet and the privacy policy before uploading.
