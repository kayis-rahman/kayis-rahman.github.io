---
layout: page
title: Wool Support
permalink: /wool/support/
sitemap: false
---

Wool is an on-device GTD task manager for iPhone and Android, with companion apps for Mac and Apple Watch.

## Get help

Email [apricotz.inc@gmail.com](mailto:apricotz.inc@gmail.com) with your question or feedback. Please include your device model and iOS or Android version if you are reporting a problem.

## Common questions

### How does sync work?

On Apple devices, Wool syncs through your private iCloud (CloudKit) database when you are signed in to iCloud. If sync is not working, confirm you are signed in to iCloud and have a network connection.

On Android, Wool has no account and no sync service, and iCloud is not used. Your data stays on your phone. If Android Auto Backup is turned on in your phone settings, Android can copy the Wool database to your own Google account and restore it when you reinstall Wool or set up a phone.

### Where is my data stored?

Your tasks, projects, areas, and settings are stored on your device (on Android, in the app's private storage). The developer does not run a server for task data. On Apple devices, the developer also cannot see your private iCloud database.

### How do I export my data?

On iPhone, go to Settings > Data & Privacy. Export as JSON for a full backup of tasks, projects, areas, and weekly reviews, or export as CSV for a spreadsheet of tasks. On Android, the same options are in Settings > Data & privacy, and Wool writes the file to the location you choose in the system file picker.

### How do I restore a backup?

On iPhone, in Settings > Data & Privacy, tap "Restore from JSON" and choose your backup file. Before anything is replaced, Wool saves a JSON export of your current data to Files > On My iPhone > Wool > Pre-Restore Backups. On Android, Wool asks you to confirm before replacing your data and first saves a copy of your current data in private app storage, keeping the three most recent copies.

### How do I delete my data?

Wool does not keep your task data on a developer server. On Apple devices, deleting the app removes the data stored on your device, and you can clear focus history and local session records in Settings.

On Android, to erase the data Wool keeps on your phone, clear Wool's storage in your phone settings or uninstall the app. This does not delete files you exported or a backup already stored in your Google account, and Android may restore that backup if you install Wool again.

### Voice capture or calendar is not working

On iPhone, check microphone and speech recognition permissions (voice capture) or calendar permission (calendar context) in iOS Settings. The Android app does not use microphone or calendar permissions.

## Privacy

Read the [Wool Privacy Policy](/wool/privacy/).
