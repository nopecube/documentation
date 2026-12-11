**NOPECUBE DOCUMENTATION · NOPECUBE / PRIVACY DRAFT**

[Documentation index](README.md) · [Current original](https://nopecube.com/privacy/)

Published website copy captured **2026-12-11**. Product status and policy dates below are preserved from the original; this copy does not announce a release or change the policy.

---

<!-- NOPECUBE:SOURCE:BEGIN -->
[The atelier](https://nopecube.com/)

1.2 privacy draft · source dated 30 September 2026

# Your choice stays yours.

This draft describes the NOPECUBE 1.2 development experience for Android, Wear OS, iPhone, iPad and Apple Watch. It is not a statement that 1.2 has been publicly released. Legal review and checks against the eventual submitted builds remain required; earlier test builds can have different features and data handling.

## Who this draft is from.

Publisher: Nopecube LLC, 8 The Grn Ste 24854, Dover, DE 19901-3618, United States. Contact: hello@nopecube.com. This draft concerns the NOPECUBE app; the atelier’s other products have their own privacy information.

## No account. No app-data server.

The 1.2 design works offline without an account. The apps contain no advertising, analytics, tracking or crash-reporting SDKs, use no advertising identifier and do not sell information. NOPECUBE operates no server that receives your app data.

Apple, Google and your device’s operating system process their own distribution and diagnostic information under their policies. If you allow platform diagnostics to be shared with developers, those services may provide crash or performance reports. These do not include your NOPECUBE choice, return time or private text.

## What is saved locally.

The app keeps your current OPEN or NOPE choice; a NOPE’s start and return time, random event identifier and source; and information to undo the most recent choice. It saves your work start, answer hour, workdays and preferences for language, sound, haptics, sync, signals and outside views.

It also keeps text-free operational information: which one-time offers you have seen, whether the first screen was seen, whether a NOPE has happened, a short signal log of at most 16 entries, a text-free index for at most 50 notes or requests, notices waiting to be shown, and minimal random installation, sync, delivery and reset identifiers. These are not advertising identifiers or a count of your app use.

On Android, local state includes a dismissed lock-screen notification and, if configured, NOPE Mode’s rule identifier, options and error state. A text-free copy of its rule identifier and return time is available before first unlock so the app can end the mode after a restart. On Apple devices, a small local status file contains only the choice and return time. A short-lived shortcut handoff timestamp can be kept for 60 seconds after you explicitly request it.

Saved files use private app storage. Android excludes it from cloud and device-transfer backup; Apple storage uses operating-system file protection and is marked excluded from backup, including an App Group area if used. There is no account-based recovery. Removing the app or losing a device can mean losing its local information.

## Notes and requests stay separate.

On phones and iPad, Tuck it under and Hold a request keep up to 50 one-line items, each up to 280 characters. The separate encrypted file holds the text, creation and due times, first-presentation time and whether a note has been kept under once more. Watches have no notes or requests.

On iPhone and iPad the file uses complete data protection and cannot be read while locked. Android encrypts it with AES-256-GCM and a key in the device’s Android Keystore. The file is excluded from backup and device transfer. Private text is never synced, logged or included in an app export, and is not analysed, scored or sent to AI.

Text appears only inside the unlocked app, never on a lock screen, notification, control, tile, complication or watch. An outside view may say that something tucked under returns at the time; it never says what or how many. Items return one at a time when OPEN or when the NOPE return time has passed. Early OPEN does not reschedule them; Take out now can bring them back early.

An item is deleted when planned, finished, let go or answered, or 24 hours after it first comes back. An item never shown is not deleted merely with time. A note can be kept under once more. Undoing its NOPE within five minutes returns the note to the in-memory paper; afterwards it remains and becomes due immediately.

If the encrypted file is permanently unreadable, its contents are removed and the app shows one notice. A temporary lock does not delete it. Delete everything removes the file and, on Android, its key; uninstalling also removes it. A backup or device transfer does not recover these items.

## Only you move text elsewhere.

Add to calendar opens the system calendar editor with a step and time. NOPECUBE requests no calendar access, cannot read your events and does not learn whether you save one. Your calendar then handles the event under its own policy.

Copy puts a chosen line on your clipboard. Share opens the system share sheet, and you choose the app and recipient. The iPhone paste button reads the clipboard only when tapped. NOPECUBE never sends a message or learns whether you did.

On Android, sharing plain text into NOPECUBE can fill an empty request field; nothing is saved before you slide. Files and attachments are ignored, and the app offers no Direct Share targets. Text you intentionally pass to another app is handled under that app’s policy.

## Signals and outside views.

Signals are off until you turn them on, at which point notification permission is requested. They are local, not push notifications: only on workdays at work start or answer hour, only when an item is waiting, never before a running NOPE’s return time and at most twice a day. They contain only the fixed line What you set aside is back. Three unused signals at the same time of day pause that signal. The operating system may deliver a signal late, and paired watches may mirror it under their own settings.

While NOPE runs, the iPhone Live Activity shows state, return time and an OPEN button, optionally with a neutral tucked-note line. It contains no private text, makes no sound and uses no push service. It is on by default, including after an update, unless previously declined or disabled; Settings can turn it off. iPad has none. iOS can limit how long a Live Activity remains, while the choice continues in the app.

Android’s silent lock-screen notification shows only NOPE, return time and OPEN. Below Android 13 it is on by default; on Android 13 and later it starts off until enabled in Settings with notification permission. It is not sent to a watch and, if dismissed, stays dismissed for that NOPE. Android 16 may show the same text-free state as a Live Update. With NOPE Mode access, the app may allow its own state notification through its rule.

OPEN, Undo, Delete everything and a paired reset end these outside views. At the return time Android removes its notification; the iPhone view can show that the time has come until the next app opening or deliberate action. Tiles and watches show only state and return time. Anyone holding the device may be able to see lock-screen content.

## Controls, Shortcuts and tags.

A control, tile, watch button, OPEN action, supported Siri or Shortcuts action, or an Android tag written with 1.0 can count as your deliberate press. The choice is saved before feedback, and Undo is available in the app. Opening an app, link or notification does not itself choose NOPE. NOPECUBE creates no automation and makes no choice from sensors, location, mood or usage.

On iPhone, NOPE actions can hand the calling shortcut the state and return time, but no private text. What your own shortcut does then runs under your control in Apple’s Shortcuts app. A guide does not change a system setting. If you request that your shortcut run again to reverse something it did, the app opens Shortcuts only after your tap. Siri processes voice requests under Apple’s policy; NOPECUBE receives the resulting action.

1.2 no longer writes NFC tags. An Android tag made with NOPECUBE 1.0 contains only a versioned NOPECUBE record and the app’s package name, not personal data. Tapping it contacts no NOPECUBE server. The iPhone app does not read or write tags; an automation you made yourself remains your automation.

## Optional NOPE Mode on Android.

On Android 15 and later, NOPE Mode is off unless you set it up. Setup opens Android’s Do Not Disturb access screen and creates NOPECUBE’s own rule only with that access. This is 1.2’s only new special access. The app learns nothing about your calls, messages or notifications and changes only its own rule, not other schedules.

Starred contacts, repeat callers and alarms are allowed by default, media still plays, and Android’s settings let you choose exceptions. Gray-screen and dimmed-wallpaper options are off until enabled. OPEN, Undo, Delete everything, a paired reset or unreadable saved state deactivate the rule in the same step. Return-time expiry is not exact because the app requests no exact-alarm access; Android can delay it. If background restrictions prevent reliable operation, the mode stays off for that NOPE.

The app uses Android restart, clock and time-zone notices to end expired rules and reschedule its local alarms, including before first unlock using only the text-free rule identifier and return time. These notices never choose NOPE and nothing is sent to NOPECUBE. Remove NOPE Mode deletes its rule; you can revoke its access in Android’s settings. The mode does not exist on Apple devices, Wear OS or earlier Android versions.

## Optional phone and watch sync.

Sync starts off and must be enabled on both supported devices: Android and Wear OS, or iPhone and paired Apple Watch. It transfers replaceable current snapshots, not a choice history: state, the phone’s NOPE return time, random identifiers, version counters, reset markers and delivery acknowledgements.

It never includes note or request text, your times, signals, an old record, undo information or other preferences. Android uses Google Play services’ Wear OS Data Layer; traffic can travel through Google’s infrastructure and may wait for reconnection. Apple uses Watch Connectivity and can retain a pending snapshot. NOPECUBE receives none of it on a developer-operated server.

Turning sync off stops new choice transfers from that device but does not immediately delete every platform-retained copy or acknowledgement. A reset already requested while sync was on may continue until acknowledged.

## Earlier records and updates.

1.2 keeps no new choice or closure history. An optional earlier record stays local, unchanged, only for export as JSON or deletion. It can include dates, times, old door names, closure outcomes and an optional helped answer, but no private text or durations. It is not synced or backed up.

At the first 1.2 opening, saved data is rewritten once. The choice, sync information, language, sound and haptics, old record and waiting notice remain. A running earlier moment becomes NOPE with a return time; an earlier first step becomes an encrypted note. Earlier work and cube times become work start and answer hour, and enabled return reminders become signals.

The update removes old ritual plans, intentions, Shortcut names and links, selected doors and presets, sessions, receipts, Focus-filter preparation, closing-bell settings and reminder logs. Earlier scheduled notifications are removed and the lock-screen view is replaced; a previous decline remains respected.

## Deletion and recovery limits.

Use Settings → Delete everything on each phone or iPad, or the Wear OS watch’s Settings. Apple Watch has no such button: an enabled iPhone reset clears its shared choice, and uninstalling the watch app removes the rest. Deletion clears the local choice, return time, notes and requests, their encrypted file and Android key, times, signals, notices, old record, preferences and undo. It ends outside views and removes NOPECUBE’s Android rule.

A random installation identifier and minimal reset marker remain to prevent an old choice returning. With sync enabled, a reset is retried until the other device acknowledges it. The receiving device clears its shared choice and effects, but its own notes and settings remain; delete separately there. Storage-error recovery on Apple devices may not transmit a reset, so clear each device separately after such an error.

Deletion does not undo a shortcut’s actions, remove saved calendar events or messages sent elsewhere, remove a control or tile from system settings, or rewrite an NFC tag. It cannot promise immediate removal of every platform transport copy. Retained reset information has no private text or previous choice.

## Permissions and external links.

The app does not request contacts, calendar-reading, location, camera, microphone, photo or health access. Notification permission is requested only when you enable a feature that needs it. Android NFC, restart handling and Live Update declarations are system permissions without a separate prompt. There is no exact-alarm permission.

Science notes and sources ship with the app and can be read offline. Links you choose open in a browser, where the destination processes connection data under its own policy. Links carry no tracking parameters, and NOPECUBE does not learn whether you opened them.

## This website.

nopecube.com is a static site hosted through Sites with Cloudflare infrastructure. Hosting infrastructure processes connection and request data, such as an IP address and browser details, to deliver and protect the pages, and may use security cookies. No advertising or analytics integrations are included in the site.

When you choose a desk theme, sound preference or language, the site saves that setting in your browser’s localStorage. An initial language preference may come from your browser’s configured language when it is supported. The studio home-page sound is off by default; the cube demo has a separate click-sound control. You can change these preferences on the site or remove saved preferences by clearing this site’s localStorage.

This website’s connection data is separate from the app’s local information. Following a source or other external link opens a service governed by its own privacy policy.

## Children, rights and contact.

NOPECUBE is designed for adults and is not directed at children. Text entered in the app stays on the device and can be removed there. Because NOPECUBE has no copy of your local app information, it cannot access, correct, recover, export or delete it for you. You can exercise the app’s local controls and contact us with privacy questions; you may also have rights to complain to a data protection authority.

If you email hello@nopecube.com, the documented policy is to use your address and message to answer you, not add you to a list, and delete the conversation when resolved or when you ask. Please do not send private notes or held requests. Mailbox and delivery checks, the publisher’s legal review and all build-specific statements must be completed before this 1.2 draft becomes a final release policy.

A final policy will be updated before a data-handling change is released. New data leaving a device or a new permission must also be disclosed in the release notes that introduce it.
<!-- NOPECUBE:SOURCE:END -->

---

**Related:** [App guide](nopecube-guide.md) · [Physical cube](nopecube-physical-cube.md) · [Principles](nopecube-principles.md) · [Support](nopecube-support.md) · [Documentation index](README.md)
