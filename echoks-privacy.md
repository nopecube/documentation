**NOPECUBE DOCUMENTATION · ECHOKS / PRIVACY POLICY**

[Documentation index](README.md) · [Current original](https://echoks.com/en/privacy)

Published website copy captured **2026-12-11**. Product status and policy dates below are preserved from the original; this copy does not announce a release or change the policy.

---

<!-- NOPECUBE:SOURCE:BEGIN -->
PRIVACY

# Privacy Policy

With echOKs, you choose where, when, and for whom an Echo opens. This policy explains how we handle data in the app and on this website.

Last updated: 11 October 2026

On this page

01

## Controller and contact

echOKs is provided by **NOPECUBE LLC**. For privacy questions and personal data requests, contact [privacy@echoks.com](mailto:privacy@echoks.com) .

02

## Data we process

- **Account and verification:** your Apple or Google sign-in identifier and information supplied by that provider, verified phone number, session details, and a server-side fingerprint of an installation identifier for the one-device rule.
- **Profile and content:** username, display name, bio, profile photo, Echo text and media, chosen place and timing, comments, likes, reshares, follow relationships, and messages.
- **Preferences and safety:** visibility, notification preferences; blocks, reports, moderation records, and security or rate-limit records.
- **When you opt in:** a device push token for notifications; zone/day records for local participation and badges; account ID and UTC visit-day records linked to a hashed Google Place key for venue leadership.
- **Nearby alerts and personal reopening:** the optional arrival-alert preference, private records of a recently alerted Echo and UTC day, and reopening cadence and timestamps for Echoes saved to your personal list.

We request birth year and month to determine eligibility. In your private account record, we keep your age bracket and the dates you become eligible for access at 16 and 18, derived from the declared year and month. Those dates can indirectly reveal the declared year and month. We do not request a birth day or separately retain the entered year and month.

03

## How location works

Location is used to show the map, attach an Echo to a place, find nearby Echoes, or check an on-site unlock. Map, Echo creation, and on-site opening checks begin while you use the relevant feature in the foreground. If you separately enable nearby Echo arrival alerts, the app may use high-accuracy movement location updates and operating-system region events in the background with device permission. It requests updates around 250 metres of movement to refresh nearby regions, but the operating system may defer or stop them. An on-site unlock sends a fresh location fix for spoofing, accuracy, distance, and speed checks; the latest verification fix may remain in a private account record.

If you separately opt in to venue leadership, you manually start a check-in while the app is in the foreground for a fresh server-resolved Google Place selection. The server checks whether your fresh phone location fix is within 150 metres of that venue plus the reported accuracy allowance, accepting only fixes with accuracy of 35 metres or better. Raw phone coordinates are not stored for leadership. The selected Google Place coordinates are temporary and valid for no more than 15 minutes. At most one visit day counts per venue per UTC day.

The location of an Echo you create may be shown on the map to people allowed to see that Echo. Optional local participation stores an approximate zone and day, rather than a precise coordinate history. The app does not infer passive location from Wi-Fi names/BSSIDs or apartment numbers.

04

## Nearby alerts and personal reopening

If you separately enable nearby Echo arrival alerts, we may ask for notification and background location/region permissions on your device. The app refreshes at most 20 nearby Echo regions using background movement location updates, and the operating system monitors region-entry events; region metadata for currently visible Echo candidates is held in secure device storage for the active account and session, treated as stale after 15 minutes, and refreshed before reuse. The device list is cleared when you turn the preference off or sign out. This is not a continuous location history. A fresh phone location fix may be sent to the server to recheck whether a candidate Echo remains eligible and visible while refreshing regions after movement or handling a region-entry event; the arrival-alert path does not store those raw phone coordinates. A separate private account record may hold the latest fix used for an on-site Echo opening, as explained above.

To limit repeat alerts, a private account record keeps an Echo ID and the last alert UTC day, capped at 200 entries; records outside a rolling 30-UTC-day window are pruned on new activity and by about-hourly cleanup, which can lag. Nearby push text may show the sharer’s display name or username and media kind, but never sealed text, media or exact location. The in-app center rechecks current access rules. You may turn off the preference and revoke device permissions; the operating system may delay or omit background events.

If you save an Echo to your personal list, you may choose default, permanent, hourly, daily, weekly, monthly, or yearly reopening. The server stores that choice and saved/opened timestamps in your private Echo unlock record. Every personal reopening outside the default mode requires returning to the Echo location and supplying a fresh fix, even if that Echo was originally openable from anywhere. A personal preference cannot extend the creator’s Echo lifetime or override audience, block, or deletion rules.

05

## Venue leadership

Visit days in the most recent 90 UTC days determine the ranking. Leadership requires at least two distinct visit days. The current leader changes only when another person has more visit days; the incumbent remains on a tie. While you lead, your username may be shown as the venue leader, subject to blocking rules. This in-app ranking gives no ownership, operating right, or other legal right over the venue.

06

## Purposes and recipients

We use data to verify accounts, host content and show it to your chosen audience, apply place and time conditions, deliver notifications, review abuse reports, provide support, and keep the service secure.

Other users may see the profile fields and content allowed by your visibility choices. Authorized moderators may review reports, uncertain content, and appeals; new Echoes without the automated-check choice wait for human review. We use Google Firebase/Google Cloud for infrastructure, Google Maps/Places for maps and place search, and the Apple or Google sign-in provider you choose. See [Firebase privacy information](https://firebase.google.com/support/privacy) and the [Google Privacy Policy](https://policies.google.com/privacy) for more information.

07

## Optional automated Echo screening

When this feature is enabled, we send Echo text and media to the OpenAI API for safety screening only if you give separate, explicit consent while creating a new Echo or for your own Echo still awaiting human review. OpenAI moderation checks text and images; an additional vision model may check text in images and context. Audio is transcribed by OpenAI and screened. About two frames per second are sampled from video and its audio is transcribed and screened. Sampling does not cover every video frame, and automated screening cannot guarantee detection of every violation.

We do not add your user ID, phone number, or phone-location coordinates as separate fields in OpenAI requests, though the content itself may contain such information. Without that explicit choice, we do not send that Echo to OpenAI for automated screening and it remains in the existing human-review path. If automated screening is unavailable, the Echo remains in human review. Errors or uncertain results keep content unpublished for human review.

OpenAI states that API data is not used to train its models unless the customer separately opts in. OpenAI processing may occur in countries outside our Firestore data region. Safety-data retention, periods, and image exceptions vary by endpoint; see the [OpenAI data controls](https://developers.openai.com/api/docs/guides/your-data) . Echo content rejected or hidden through automated screening remains inaccessible during the 30-day period for requesting one human review. If you do not appeal within that period, scheduled deletion may start. A timely appealed Echo is not purged by that cleanup while it awaits a human decision. If you request account deletion sooner, the account-deletion process applies. We process decision categories, appeal state, and minimal audit records for safety and support.

08

## Retention and deletion

Account data is kept while your account is active and for as long as needed to provide a feature. A Google Place selection for an Echo or venue leadership is valid for 15 minutes. Expired selections are removed by a cleanup job that runs about every 15 minutes; processing can lag briefly. A selection is also removed when replaced, used to create an Echo, or during account deletion. Unfinished Echo uploads are scanned for cleanup after about 24 hours, and optional local presence day records are marked to expire after about 366 days. Opted-in venue leadership visit-day records are used for a rolling 90-day window and cleaned up by scheduled jobs as they expire. Nearby-arrival alert records are capped at 200 entries containing an Echo ID and UTC day; records outside a rolling 30-UTC-day window are pruned on new activity and by about-hourly cleanup, so physical deletion can lag. Personal reopening choices and timestamps remain in your private unlock record until you remove the Echo from your personal list or delete your account. Withdrawing nearby-alert consent stops new monitoring and starts cleanup of feature records. Scheduled cleanup means the exact deletion time depends on processing.

Withdrawing venue leadership consent starts a retryable process to erase your visit records; you cannot re-enable the feature until cleanup finishes. When you request account deletion, access to your session closes immediately. Profile data, Echoes, media, historical message records, and account-linked feature records are then erased in the background. A minimal, de-identified audit record of a report category and moderation outcome may remain. Copies or screenshots already taken by others are outside our control. Read the [account deletion instructions](https://echoks.com/en/delete-account) .

09

## Your choices and requests

In the app, you can edit your profile, Echo audience, blocking and notification preferences, and delete your own Echoes or account. You can separately enable or disable nearby Echo arrival alerts, manage saved Echoes and reopening choices, and change location and notification permissions in device settings. For access, correction, deletion, or other rights that may apply under local law, email [privacy@echoks.com](mailto:privacy@echoks.com) . We may need to verify your connection to the account; do not send your password or SMS code.

10

## Age and security

You must be at least **16** to create an echOKs account. Some features are limited to users aged 18 or older. We use server-side checks, a single active device session, authorized content unlock records, and abuse review to protect access. No security measure offers absolute protection.

11

## Processing locations and changes

Our Firestore database is configured in a European multi-region. Firebase Authentication processes authentication data in the United States; other provider processing may occur in other countries. We may update this policy when the app or data practices change and will communicate material changes through appropriate channels.

12

## Preparing shared media

Echo and profile-photo uploads are processed on our server. Image orientation is applied, colors are converted to sRGB and dimensions are bounded; embedded EXIF/GPS, camera and other personal metadata are removed from the published copy. Transparent images are delivered as PNG and other photos as JPEG. Audio and video are re-encoded with duration preserved and embedded metadata removed. Invalid or unsupported files are not published. This does not remove addresses, faces or private information visible in the pixels.

For new content, safety screening uses the same immutable media revision that will be delivered. Photos are checked without making another smaller copy; audio is transcribed and video is sampled at about two frames per second across its time range. This does not guarantee detection of every frame or non-speech risk. Completed original uploads are erased after the record commits; unfinished uploads and uncommitted prepared files enter bounded cleanup after an approximately 24-hour retention window. Background processing can delay physical deletion.

13

## Separate profile and comment safety preference

Your per-Echo screening choice does not authorize processing your profile or comments. If you enable the separate optional social-safety preference in account settings, your submitted display name, bio, changed profile photo and comment text may be sent to the OpenAI API for safety screening. Unnecessary phone, account identifier or raw-location fields are not added; the content itself may contain such information. Without that preference, or when the service cannot decide, new content waits for human review. Enabling the preference later does not automatically send previous human-review records to the provider. Withdrawal stops subsequent provider requests; a transfer already initiated cannot be recalled.

A new comment stays hidden from other users and does not increase counts or send an interaction notification before approval. Your last approved display name, bio and photo remain public while profile changes are reviewed. You can view your own pending items and decisions and request one human review within 30 days of rejection. Review copies and decision records normally remain for 30 days. A timely appealed item is excluded from that cleanup while it awaits a human decision; the retention period restarts after the decision. Account deletion also starts erasure of these records and media.

14

## Child safety and reports

Child sexual abuse or exploitation, grooming, sexual extortion and child sexual abuse material are prohibited on echOKs. Choose the child-safety category when reporting an Echo, profile or comment, or send a link/identifier and brief description to [support@echoks.com](mailto:support@echoks.com) . Do not download, redistribute or attach suspected material to email.

Content flagged as suspected child-abuse material is removed from ordinary automatic review and publication, is not sent to OpenAI and requires a restricted safety process. Automated screening is not a CSAM-detection service. See our [Child Safety Standards](https://echoks.com/en/child-safety) for the rules and contact route.

15

## Optional translation and place summaries

Separate from content safety screening, you can choose to send an Echo text you are authorized to open to OpenAI for translation, with an explicit choice for each action. Place summaries use at most 10 texts currently accessible to you at that place. Hidden and sealed content is excluded. The target language and text are transferred; unnecessary account, phone and raw GPS data are not. Results are scoped to the user and content revision, retained for 24 hours and cleared on consent withdrawal or source deletion. AI translations and summaries may be inaccurate.

16

## Optional contact matching

Address-book access is requested only after you choose this feature and grant permission. Raw numbers and contact names are not uploaded. Your device hashes international phone numbers with a one-use random challenge valid for 5 minutes. Up to 200 hashes per day are sent to the server and matched in memory only against members with verified phones who enabled discoverability. Hashes are not retained; the challenge is removed on use or by cleanup after expiry. This is not a formal cryptographic private-set-intersection protocol. Discoverability is off by default and can be withdrawn. Member-to-member private messaging is not offered.

17

## Optional AR and building floors

AR starts only with your camera and precise-location permission. Google ARCore Geospatial may process camera images and device location through Google to localize the scene. echOKs does not retain raw AR camera frames; a spatial anchor you choose for a shared Echo stores its position, orientation and content revision. Map and two-dimensional photo alignment are available when device support or localization quality is insufficient. Meter-level and floor accuracy are not guaranteed.

SuperEcho checks a registered real building boundary against a current GPS fix. Device floor and pressure signals can help estimate floor changes; you confirm the floor you are actually on. Private, session-bound floor confirmation lasts 2 minutes and pressure calibration 30 minutes. Reconfirmation is required after changing floors or expiry. Raw GPS and Wi-Fi identifiers from these checks are not retained as a history. A floor-restricted Echo stores its building ID and floor as an access rule.

18

## Charmecho

Charmecho is optional and available only to verified members aged 18 or over. A location sample establishes the zone; zone identifiers and short-lived session presence are stored instead of raw coordinates. Votes, bounded interactions, account trust and confirmed moderation outcomes contribute to rankings over 90 days. A server-side keyed phone hash limits repeated influence from the same phone. A leader can hide their identity. You choose whether to display your username, score and ring in the local ranking.

Free daily virtual Charm balances and 5/10-unit gifts have no monetary value. Purchasing, cash redemption and use as a payment method are not offered. Ring privileges may temporarily highlight a profile or Echo. A public Echo temporarily hidden by a local leader for a bounded safety reason is referred to an authorized moderator; leadership confers no property or permanent deletion right. Opting out removes current local session presence and hides your ranking. Retained score events and votes are removed after their 90-day retention period or through account deletion; minimal de-identified moderation audit records may remain.

Personal daily and weekly goals and a participation streak capped at seven days are derived from these existing valid records; no separate raw-location history or permanent achievement record is created. If you select Share, an anonymous progress card or generic goal invitation can be transferred to the application you choose in the system share sheet. Cards and invitations contain no name, user identifier, zone, venue or raw GPS. Personal card sharing is disabled when leader identity hiding is enabled. Sharing creates no proof of delivery or ranking reward.

19

## Echochain

Enrolling a photo in Echochain is a separate optional action. Derived photo-similarity fingerprints and chronological links you confirm are retained for up to 365 days. Suggestions use only photos you are authorized to access and never create links automatically. Two-dimensional alignment is a comparison aid, not proof of the same place or event. Derived data and links are cleared after editing, hiding, deletion or withdrawal.

20

## Data processed by the map service

The native Google Maps SDK in the app may process IP addresses, device/request metadata, an SDK-specific pseudonymous identifier, SDK crash/performance information, and map pan/zoom events depending on the camera APIs used, to operate and improve Google services. This processing is separate from echOKs’s optional participation-analytics preference.

When you search for a place, your typed query and any map-center location bias are sent to Google Places. The app’s not storing raw search history does not establish that the provider never retains this data.

[Google privacy information](https://policies.google.com/privacy)

21

## Precision of stored location

The coordinates you choose when creating an Echo are stored with that Echo and shown only to people allowed to access it. Optional local participation stores account-linked days and a geohash7 zone code. This code identifies an area of roughly 150 metres and we treat it as precise-location data; discarding raw GPS coordinates does not mean no location data is collected.

Local participation days are marked for cleanup after about 366 days; scheduled deletion may lag. These records are not a continuous raw movement route. Separate venue-leadership visit-day records use a 90-day window.

22

## Technical and security logs

Infrastructure may generate logs containing request/operation identifiers, technical errors and security information. Our current Google Cloud Logging buckets retain ordinary logs for 30 days and required audit logs for 400 days. These periods are separate from Echo or feature-record retention; deleting an account does not immediately erase all such logs.

The log buckets’ “global” location does not establish an exact storage country. Provider backups and other service logs can have separate rules; we do not claim that all diagnostics are anonymous or remain only on the device.

23

## Limited records retained after deletion

Account deletion starts cleanup of the app’s profile, content and account-linked feature records. In addition to minimal moderation audit records, we retain a deletion status and request/completion timestamps keyed to the account UID to prevent reactivation of the former account. This limited record is not anonymous and currently has no automatic expiry.

Firebase Authentication may retain IP logs for a few weeks; removal of other authentication data from live and backup systems can take up to 180 days after user deletion is initiated. Deleting Firebase messaging installation IDs requires a separate provider API operation, followed by up to 180 days for removal. Deleting our server-side push registration does not prove the installation ID was deleted. App account deletion and provider retention have different scopes.

[Firebase data processing and retention](https://firebase.google.com/support/privacy)

24

## Optional participation analytics

Eligible members aged 18 or over can separately opt in to limited participation analytics. Indicators such as active UTC days during the first 8 days and whether an Echo by another author was opened are processed under a random pseudonymous identifier. A separate account-to-identifier mapping means the data is not fully anonymous.

These analytics records do not include Echo text/IDs, raw location or advertising IDs. Records enter scheduled cleanup after 30 days; withdrawing the preference or deleting the account starts removal of the mapping and analytics record. This preference does not control the map SDK’s own processing.

25

## Separate OpenAI and app retention

We retain translation and place-summary results in our application data for 24 hours. This is not OpenAI’s retention period. Responses requests use store:false; that setting alone is not Zero Data Retention. Standard Responses abuse-monitoring logs may retain content and derived information for up to 30 days, subject to longer legal/safety retention and image/file-review exceptions.

Moderation, audio transcription and Responses endpoints have different rules. Sending content requires the separate explicit choice in the app. A provider transfer already started cannot be recalled; removing our app copy does not instantly erase provider records.

[OpenAI data controls](https://developers.openai.com/api/docs/guides/your-data)
<!-- NOPECUBE:SOURCE:END -->

---

**Related:** [Product guide](echoks-guide.md) · [Terms](echoks-terms.md) · [Support](echoks-support.md) · [Documentation index](README.md)
