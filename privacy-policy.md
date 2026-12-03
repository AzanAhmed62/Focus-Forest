---
permalink: /privacy-policy.html
layout: null
title: Focus Forest Privacy Policy
---

# Focus Forest Privacy Policy

**Effective date:** 2026-12-03
**Publisher:** Azan Ahmed
**Contact:** aizenkhaan@gmail.com

Focus Forest is an Android focus timer and digital-wellness app published under the
application ID `com.azanahmed.focusforest`.

This policy explains what information Focus Forest handles, where it is stored, and what
choices you have. It describes the app as built for its first Google Play release.

## 1. The short version

- Focus Forest works without an account.
- Focus Forest has **no Internet permission** and does not transmit your data to the developer or its servers.
- If you explicitly export a CSV and choose another app in Android's share sheet, that app receives the file you chose to share.
- There are **no ads, analytics, crash-reporting SDKs, trackers, or cloud sync**.
- Your profile, focus history, notes, routines, rewards, and forest progress are stored
  only on your device.
- Optional Android Usage Access is used only to show you on-device app-usage insights.
  It is never required, and turning it off deletes stored usage snapshots.
- You can export your focus history as a CSV file, and only when you choose to do so.
- You can erase all Focus Forest data from inside the app.

## 2. Information stored on your device

Focus Forest stores the following information locally in an app-private Room database
and app-private preferences. This information is not transmitted off your device by the
app.

### 2.1 Profile and preferences

- An optional display name and focus intention that you enter during onboarding.
- Daily and weekly focus goals.
- Theme, appearance, default session type and duration, and other app preferences.
- XP, level, current and longest streak, equipped avatar and theme.
- Notification preferences, quiet hours, and ambient-audio preferences.
- Active timer and Pomodoro-chain state, so a session can recover after backgrounding,
  process death, or a reboot.

### 2.2 Focus history and planning

- Focus and break sessions, including session type, planned and completed minutes,
  status, start and end times, and reward results.
- Daily focus statistics and challenge progress.
- Routines and categories you create, including names, descriptions, and defaults.
- Optional session labels, notes, and reflections that you choose to write.
- Routine and category snapshots attached to completed sessions, so later edits to a
  template do not rewrite history.

### 2.3 Rewards and forest progress

- Trees planted, seeds, Leaf Points, XP awards, and reward-ledger entries.
- Achievements and challenge history.
- Shop ownership, environments, and decorations.

### 2.4 Optional app-usage insights

If you grant Android **Usage Access** (`PACKAGE_USAGE_STATS`) after reading the in-app
disclosure, Focus Forest reads recent foreground-app usage from Android's on-device
`UsageStatsManager` and stores summaries locally. These summaries can include:

- app names and package names of launchable apps;
- foreground duration per app;
- daily usage totals and your optional daily usage budget;
- which apps you chose to monitor.

This data is used only to display usage insights and comparisons inside Focus Forest.
It is not included in shareable text, is not used for advertising, and is never sent off
the device. Usage Access is optional: timers, routines, ambient audio, challenges,
history, and forest growth all work without it.

You can revoke Usage Access at any time in Android Settings. When you turn off usage
monitoring inside Focus Forest, the app deletes its stored usage snapshots and clears
its in-memory usage cache. Android itself may retain its own system usage records under
its own settings and policies; those records are controlled by Android, not Focus
Forest.

### 2.5 Cached exports

When you export a CSV file, Focus Forest creates it in the app's private cache directory
and shares it through a non-exported `FileProvider` with the app you select in the
Android share sheet. You can delete the cache by exporting again, clearing app storage,
or using **Delete All Local Data**.

## 3. Network collection and sharing

Focus Forest does not collect data off the device or transmit data to the developer or a
developer-operated server. In particular, the app has:

- no `INTERNET` permission and no `ACCESS_NETWORK_STATE` permission in its merged
  manifest;
- no account, sign-in, email collection, or cloud sync;
- no advertising SDK, analytics SDK, crash-reporting SDK, or attribution SDK;
- no location, camera, microphone, contacts, calendar, SMS, call-log, or health-data
  access;
- no advertising identifier access;
- no server or backend that receives app data.

The CSV export feature is different: when you deliberately start an export and select a
receiving app in Android's share sheet, Focus Forest provides that app with the CSV file
through Android's temporary, read-only content URI permission. This is a transfer you
specifically initiate and direct. The receiving app or service may process or retain the
copy under its own terms and privacy policy. Focus Forest does not make this transfer
silently or automatically, and cannot control copies after you share them.

Android, Google Play, and your device manufacturer may independently collect
diagnostic, installation, or usage information under their own privacy policies. That
processing is outside Focus Forest's control.

## 4. Permissions and special access

| Permission / access | Why it exists | Required? |
| :--- | :--- | :--- |
| `PACKAGE_USAGE_STATS` (Usage Access) | Show optional on-device app-usage insights after an explicit disclosure and system consent. | No |
| `POST_NOTIFICATIONS` (Android 13+) | Show optional session-completion and reminder notifications. | No |
| `WAKE_LOCK`, `RECEIVE_BOOT_COMPLETED`, `FOREGROUND_SERVICE` | Reliably complete focus sessions in the background and recover timer state after a reboot. These are library/app lifecycle permissions and do not grant access to personal data. | Required for reliable timer behavior |
| Launcher `<queries>` intent filter | List launchable apps for the optional usage-insights feature without requesting broad package visibility. | Used only with Usage Access |

Focus Forest does **not** request `QUERY_ALL_PACKAGES`. It does **not** request Internet,
location, camera, microphone, contacts, or storage-wide access.

## 5. Notifications

If you enable notifications, Focus Forest creates notifications locally on your device
for session completion, daily reminders, incomplete-goal reminders, and weekly
summaries. Notification content is generated from your local data (for example, session
type, completed minutes, XP, and seeds) and is not sent anywhere.

You can disable notifications inside Focus Forest, use quiet hours, or turn off the
notification channels in Android Settings. On Android 13 and later, you can deny or
revoke the notification permission without affecting timers or focus tracking.

## 6. Exporting your data

Focus Forest can export your focus sessions and daily summaries to a CSV file. This is a
user-initiated action:

1. You tap the export control.
2. The app writes a CSV file to its private cache.
3. Android's share sheet opens.
4. You choose which app receives a temporary read-only copy.

Once you share a file with another app or service, that recipient's own privacy policy
and retention practices apply. Focus Forest cannot control or delete copies that you
have shared. The transfer occurs only after your explicit export/share action and your
selection of a receiving app. The exported CSV contains focus-session and/or daily
summary fields described in the app's export feature; it does not include observed
app-usage data. Shareable milestone text contains only focus milestones, streaks, and
tree counts; it does not include notes, reflections, or observed app-usage data.

## 7. Retention and deletion

Your data remains on your device until you delete it. Focus Forest does not keep a
server-side copy.

**Delete All Local Data** in Focus Forest:

- stops ambient audio;
- cancels scheduled background work and reminders;
- clears Focus Forest notifications;
- deletes cached CSV exports;
- wipes the local Room database, including profile, sessions, notes, reflections,
  routines, categories, challenges, achievements, rewards, and forest progress;
- clears local preferences, including goals, theme, notification settings, and the
  weekly goal;
- resets the in-memory usage cache.

Uninstalling Focus Forest removes its app-private data through Android. Android cloud
backup and device-to-device transfer are disabled for Focus Forest (`allowBackup="false"`
and explicit exclusion rules), so the app does not copy its database or preferences
through those mechanisms.

To remove usage records that Android itself maintains, use Android's own usage-access
and digital-wellbeing controls.

## 8. Security

Focus Forest stores data in Android's app-private sandbox. The app does not add a
separate database password or end-to-end encryption layer. Your device's operating
system, screen lock, and storage encryption protect the data at rest to the extent they
are enabled and working. Because the app has no network permission, there is no developer-operated server or
cloud account to secure. A CSV that you deliberately share is handled by the receiving
app or service under its own security practices.

You are responsible for protecting access to your unlocked device and for deciding
whether to share exported files.

## 9. Children and intended audience

Focus Forest is a productivity and focus-management app intended for adults aged 18 and
over, including adult learners, university students, and working professionals. It is
not designed, marketed, or directed to children under 13, and children are not an
intended audience. The publisher's Google Play target-audience declaration is intended
to select **Ages 18 and over** only.

The app does not require an account or transmit personal information to the publisher.
However, local on-device processing and any user-initiated CSV export are still described
in this policy. If the intended audience or marketing changes to include minors or
children, the publisher must reassess applicable child-privacy laws, Google Play's
Families requirements, the target-audience declaration, and this policy before release.

## 10. International users

Focus Forest does not transmit personal information to the developer or its servers.
If you choose a receiving app or service that processes data outside your country, that
recipient's own international data-handling practices and privacy policy apply. Google
Play's own processing is governed by Google's policies.

## 11. Changes to this policy

If Focus Forest's data practices change, this policy will be updated and the effective
date above will be revised. Material changes should be reflected in the Google Play
listing and, where appropriate, in the app.

## 12. Contact

Questions about this policy or Focus Forest's local data handling:

**Azan Ahmed**

**Email:** aizenkhaan@gmail.com

## 13. Document history

| Version | Date | Change |
| :--- | :--- | :--- |
| 1.0 | 2026-12-03 | Initial public-release policy for Focus Forest 1.0.0. |
