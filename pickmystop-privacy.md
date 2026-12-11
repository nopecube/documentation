**NOPECUBE DOCUMENTATION · PICKMYSTOP / PRIVACY POLICY**

[Documentation index](README.md) · [Current original](https://pickmystop.com/privacy-en)

Published website copy captured **2026-12-11**. Product status and policy dates below are preserved from the original; this copy does not announce a release or change the policy.

---

<!-- NOPECUBE:SOURCE:BEGIN -->
Privacy

# Your journey. Your information.

This notice covers Google Places search in Rated places and the independent OSM flow in Discover and CarPlay. Information sent for live searches is handled separately from personal records kept on your device.

Last updated: 25 November 2026

## No account required

No PickMyStop account is required. Live searches go through the Railway gateway to Geoapify for OSM or to Google for Rated places.

## Personal records stay on your device

Your visit answers, ratings, notes and preference profile stay on your device; they are not sent to the search service.

## Controller and contact

The controller for PickMyStop is **NOPECUBE LLC**. For privacy questions or access, correction, deletion and export requests, email [hello@pickmystop.com](mailto:hello@pickmystop.com?subject=PickMyStop%20privacy) . Personal app records are stored on your device; Settings provides local export and deletion controls.

If you email support, the information you choose to send is used to respond to your request. The public support address uses Namecheap email forwarding to the support inbox. Do not include payment details, API keys or an exact location in a support request.

## Location and place search

Choose an authorized foreground device location, manual coordinates or a center from an address/city search. Denying location permission does not prevent manual searches. PickMyStop does not track routes in the background or detect arrival using GPS.

Place searches send your independently selected center coordinates, category and radius to PickMyStop’s HTTPS server hosted on Railway. Discover and CarPlay use Geoapify for OSM searches; Rated places uses Google Places. Address/city searches send the text you submit and its language to Geoapify. They run only when you submit, not as you type. Provider keys stay on the server. Searches are not sent to Foursquare.

To verify driving distance, the server sends your selected starting coordinates and a limited number of destination coordinates to Geoapify Route Matrix for OpenStreetMap searches. For Google rated search on phones, it sends the starting coordinates and selected Google Place IDs to Google Routes. PickMyStop uses the distance and estimated time for that search. Its gateway stores quota counts and timestamps without locations or place content.

The PickMyStop gateway does not save search text, coordinates or provider responses in its database. It keeps durable call-budget records and uses short-lived, in-memory IP-derived rate limits. HTTP, proxy and hosting infrastructure may process IP addresses, request URLs and other technical metadata. This is not a zero-logging service.

[Geoapify’s privacy notice](https://www.geoapify.com/privacy-policy/) says it retains API request bodies, headers, IP addresses and timestamps for service operation, generally for no more than 24 hours for successful requests. Its [data processing agreement](https://www.geoapify.com/data-processing-agreement/) also allows suspicious or fraud-related request details to be retained for up to two months; 24 hours is not an absolute maximum. Connections to Geoapify originate from the server, so Geoapify receives the server’s IP rather than the user’s direct IP. Hosting is also subject to [Railway’s privacy notice](https://railway.com/legal/privacy) . Deleting local app data does not delete third-party technical records.

Google processing is governed by the [Google privacy policy](https://policies.google.com/privacy) , [Maps Platform terms](https://cloud.google.com/maps-platform/terms) and [Places policies](https://developers.google.com/maps/documentation/places/web-service/policies) . The Geoapify retention periods above do not apply to Google or hosting; this notice promises no retention period on Google’s behalf. Google searches originate from the server; opening navigation also involves Google Maps processing on your device.

Opening directions sends the OSM destination coordinates to the Apple Maps, Google Maps or Yandex Navigator service you choose. Apple Maps opens as a web link on Android. Rated places sends its destination coordinates and place ID only to Google Maps. Those services process data separately. For older Apple records, current names/maps may be fetched again from Apple; Apple data is not transferred to another provider. See [Apple Maps & Privacy](https://www.apple.com/legal/privacy/data/en/apple-maps/) .

## Voice commands

Voice input starts only when you start it. Recognition runs on your device when your selected language is supported; there is no silent fallback to online recognition. On iOS, microphone and speech recognition are separate permissions. Android needs microphone permission and an available on-device recognizer.

Audio is not permanently stored or uploaded to a PickMyStop server. Recognized text temporarily helps fill in conditions. When you review and start a search, only the search parameters are sent. Typed commands and touch controls remain available when on-device recognition is unavailable.

Google place content is not spoken or sent to CarPlay. CarPlay keeps its independent OSM source.

## Personal records and preferences

OSM selections, visit answers, personal ratings, notes, drafts and app preferences are kept in the app’s local storage. OSM records may contain the place ID, label, coordinates and available cuisine features. Older Apple records retain only a real Place ID from provider data, not a permanent name or coordinate snapshot. Your own visit answers, ratings and notes remain available.

Rated places results are displayed only transiently for at most five minutes and clear on tab exit or when the app goes into the background. Google place content is not added to history, visit ratings or the preference profile, and is not used for personal learning.

Personalized suggestions are off by default. When enabled, they require at least five distinct, confirmed and rated real places, with at least three observations for a feature to influence choices. Only explicit OSM cuisine/subcategory tags are used; unknown features stay neutral. The profile is calculated from local records and is not sent to a server or other users. Turning the option off stops weighting without deleting records.

Opening directions is not proof of arrival or a visit. Returning to the app at least 15 minutes after a successful handoff may show a visit question; you explicitly confirm whether you went. This is not background tracking or an automatic notification. “I did not go” is not a negative rating. Your personal rating is not a public business review.

Deleting a record or removing its rating also removes its influence when the profile is recalculated. Language, appearance, navigation and personalization choices are stored on the device.

## Subscriptions and payments

Saved modes, manual/OSM centers you explicitly save and the repeat preference stay on device and are included in export and deletion. Raw GPS location is not saved as a fixed mode center. Choose Together names and preferences stay in memory for the open app session. Apple StoreKit handles payment and restoration; we do not receive card details. Access is checked using Apple-verified transactions. Local deletion does not remove Apple purchase history or request a refund; modes do not automatically sync across devices.

PickMyStop Premium is an optional monthly subscription. Apple checks trial eligibility and verifies subscription status and expiry. PickMyStop does not receive card details or create a separate payment account. Expiry or revocation disables paid access without deleting local records; deleting records does not cancel Apple billing. Manage or cancel through Apple’s subscription settings.

When Google Play billing is available, Google Play handles Android payment and restoration. PickMyStop sends the purchase token and product identifier to its server, which uses the Google Play Developer API to verify the subscription and acknowledge an eligible purchase. PickMyStop does not receive card details and does not log or retain the purchase token. Billing verification does not use your location, searches or visit history. Android can save anonymous Choose Together preferences on the device. You can export or delete them with your other app data.

## Export and deletion

In Settings, you can export personal records as JSON or delete them. You choose where to save the file and whom to share it with. In-app deletion does not delete previously exported copies or third-party service logs.

Local records remain until you clear them or remove the app. On iOS, optional cleanup removes selections at least 90 days old with no confirmed visit, rating, note or draft; it does not run automatically. Use the delete-all option to remove all records. The local profile is recalculated from the records that remain.

## Permissions and choices

Manage location and microphone access in your phone’s app permissions, and speech recognition separately on iOS. Revoking permission does not delete existing records.

- Use a manual center if you do not want device location access; the center you choose is still sent when you run a live search.
- Use typed commands and touch controls if you do not want microphone access.
- Keep personalized suggestions off if you do not want your preferences to influence choices.
- Connecting to CarPlay does not activate the microphone by itself.

For permission setup, see [CarPlay support](https://pickmystop.com/support-en.html#carplay) .

## This website

This static website explains PickMyStop and provides support and privacy information. We have not added advertising or analytics tags. Hosting and email infrastructure may process IP addresses, connection information and technical service records. Visiting this site does not create a PickMyStop account or start a subscription.

## Scope and updates

This notice covers Discover and Rated places on phones, CarPlay search and the iOS Premium subscription. It is not proof of physical-device acceptance or store approval. It will be updated if providers or data processing change.

Current public notices: [privacy policy](https://pickmystop.com/privacy-en.html) and [terms of use](https://pickmystop.com/terms-en.html) . See [Support](https://pickmystop.com/support-en.html) for usage and permission steps.
<!-- NOPECUBE:SOURCE:END -->

---

**Related:** [Product guide](pickmystop-guide.md) · [Terms](pickmystop-terms.md) · [Support](pickmystop-support.md) · [Documentation index](README.md)
