---
layout: page
title: Wool Privacy Policy
permalink: /wool/privacy/
sitemap: false
---

Effective date: 2026-11-29

Wool is a privacy-first task manager. This policy describes how the iPhone app, its Mac and Apple Watch companions, and the Android app handle information.

The sections from "Local-first task data" to "Optional integrations not in v1" apply to the iPhone, Mac and Apple Watch apps (Wool v1). The Android app is covered under "Wool for Android". "Data collection", "Your choices" and "Contact" cover all of them.

## Local-first task data

Wool stores tasks, projects, areas, review history, focus sessions, and settings on your device using the local database. Your task data belongs to you.

## Sync

Wool uses Apple CloudKit private database sync when you are signed in to iCloud. Wool app data is stored in your private CloudKit database in the container `iCloud.com.sparkage.wool`, under your own iCloud account. The developer does not operate a custom backend for task data and has no access to your private database.

### Encryption and Advanced Data Protection

CloudKit encrypts private database data in transit and at rest. Wool does not use CloudKit encrypted fields (`encryptedValues`) or any client-side keys of its own, so Wool task data is not end-to-end encrypted. Apple holds the encryption keys for this data, and turning on iCloud Advanced Data Protection does not change that for Wool task data. If you need data that Apple cannot decrypt, keep Wool offline (see "Your choices").

## On-device triage and AI

Wool suggests a status, Area, and due date for captured items. Where Apple Intelligence is available (iOS 26 or later on supported devices), this uses Apple's on-device Foundation Models. Otherwise Wool uses a simple rule-based fallback on your device. Daily briefing text and weekly review prompts are generated the same way. Your task text is not sent to the developer or to any third-party AI service for these features. Suggestions can be wrong, so you can always change them yourself.

## Remote configuration

Wool reads release settings (feature flags) from the public CloudKit database of the Wool container. This request does not include your tasks or other personal data.

## Calendar

If you enable calendar access, Wool reads calendar events to prepare the daily briefing. Calendar data is used locally for read-only display and planning. It is not sent to the developer.

## Voice capture

English voice capture uses Apple's Speech framework. Wool does not require on-device recognition, so depending on your device and settings Apple may process the audio on its servers under Apple's own privacy terms. The developer does not receive or store recordings or transcriptions on a server.

## Sign in with Apple

Sign in with Apple is optional. If you use it, Apple provides the app with an account identifier and, if you share them, your name and email. Wool stores these only in the device Keychain. CloudKit sync depends on your iCloud sign-in, not on Sign in with Apple. Wool does not use Sign in with Apple for tracking.

## Optional integrations not in v1

Gmail import, GitHub Projects mapping, Apple Reminders migration, and Malayalam voice capture are not part of the v1 App Store release. If enabled in a future version, they remain opt-in and require explicit permission.

## Wool for Android

### Data on your phone

The Android app stores your tasks (including notes, due dates and context tags), projects, areas and weekly reviews in a database in the app's private storage. Settings, such as appearance, reminder choices and first-run progress, are also stored in private app storage. There is no Wool account, no sign-in and no Wool sync service.

### Android Auto Backup and device transfer

Android Auto Backup is turned on for Wool. When backup is enabled on your phone, Android can copy the Wool database (your tasks, projects, areas and weekly reviews) to your own Google account, and restore it when you reinstall Wool or set up a phone. A direct device-to-device transfer during phone setup can copy the same database. Wool's settings and the copies saved before a restore are not included.

Android and Google run this backup. The developer cannot access it. Wool adds no encryption of its own to it, and Google's terms and privacy policy govern how it is protected and kept. You can control backup in your phone's settings.

### Network and permissions

The Android app does not request Android's internet permission, so the app itself does not send your data to the developer or to any other service. It does not use calendar, microphone, camera, contacts or location permissions.

- Notifications: Wool asks for this permission only when you choose a reminder or turn notifications on. The weekly review reminder is scheduled on your phone, and its text does not include your tasks.
- Background scheduling: the Android library that schedules the reminder adds permissions to check network state, keep the phone awake, run a foreground service and resume scheduling after a restart.

Suggestions for captured items and the Today lists are produced by rules that run on your phone. The Help & support and Privacy policy links open web pages in your browser.

### Export and restore

In Settings > Data & privacy you can export a JSON backup (tasks, projects, areas and weekly reviews) or a CSV file of your tasks. Wool writes the file only to the location you choose in the system file picker and does not encrypt it. If you choose a cloud storage location, that provider's terms apply.

Restore from JSON reads the file you choose, checks it, and asks you to confirm before replacing your data. Before replacing it, Wool saves a copy of your current data in private app storage. It keeps the three most recent of these copies.

### Keeping and deleting your data

Data stays on your phone until you remove it. Deleting a stale item during a weekly review moves it to Cancelled and does not erase it. "Reset settings to defaults" does not delete your tasks, saved restore copies or exported files. To erase the data Wool keeps on your phone, including saved restore copies, clear Wool's storage in your phone's settings or uninstall the app. This does not delete files you exported or a backup already stored in your Google account, and Android may restore that backup if you install Wool again.

## Data collection

Wool does not collect personal data on a developer-operated server. Analytics, if present in older Apple app code, is not the operational data path for v1. The apps contain no advertising SDK and no cross-app tracking. The Android app contains no analytics or crash reporting SDK.

## Your choices

On Apple devices, you can leave your data on device by staying offline or not signing in to iCloud. Sign out leaves local task data on your device. You can clear focus history and local session records in Settings.

On Android, you can keep your data on your phone by turning off backup in your phone's settings and not copying Wool data during a device transfer.

## Contact

For questions about this policy, use the contact details on the [Wool support page](https://app.apricotz.workers.dev/apps/wool/support/).
