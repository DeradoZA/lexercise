# Connectivity and Mobile Integration

## Pick the communication route

| Goal | Relevant Connect IQ surface | Important distinction |
|---|---|---|
| Simple REST/JSON or image request | `Toybox.Communications` | Asynchronous; commonly proxied through Garmin Connect Mobile or supported Wi-Fi |
| OAuth-assisted service access | `Communications` / `Authentication` OAuth flow | User completes sign-in through a companion-app web view; result is delivered later |
| App-to-companion messages | Phone app message/mailbox APIs or the separate Mobile SDK | Mailbox-style delivery; app can be suspended between send and receive |
| Custom nearby sensor/peripheral | `BluetoothLowEnergy` or ANT APIs | Low-level connection, pairing, capability, and lifecycle concerns |
| Bulk sync | Communications sync mode and delegate | System restarts app into a sync context and expects explicit progress/completion |
| Import FIT/GPX content | Web request response type plus `PersistedContent` | Parsed content is stored by the device and accessed through iterators |

Check module app-type and runtime-context tables before choosing. A module may be broadly available but have individual methods restricted to certain app types, permission state, or context.

## REST and image requests

Web and image requests are asynchronous: construct the URL/parameters/options, provide a `Method` callback, and handle status and nullable result data. Keep the callback small and treat transport failures, HTTP errors, malformed payloads, and unavailable phone/Wi-Fi as normal. A bounded retry policy is safer than an unending retry loop.

For JSON:

- Use `makeWebRequest` with explicit HTTP method, headers, response type, and optional callback context.
- Do not pre-encode parameters unless the API specifically expects encoded values; request APIs may encode/serialize them.
- Inspect the response code before reading data.
- Do not assume every server Content-Type can be parsed by the runtime.
- Limit parallel work and cancel outstanding requests when the view/app no longer needs them.

For images, request a practical maximum width/height and palette/dither settings for the target display. A huge remote bitmap is slow over BLE and may exceed display/resource budgets after decoding.

## OAuth and secrets

OAuth is a phone-assisted workflow. The watch requests sign-in, the user completes it in a companion-app web view, and a later callback provides selected result values. Register for OAuth messages early because a widget may close before sign-in finishes; the result may be waiting for the next registration. Use the returned credential only for the intended service request and account for expiry/revocation.

Do not embed a reusable client secret in a watch executable. A binary should be treated as inspectable. Prefer public-client-safe OAuth patterns or a backend that can protect confidential credentials. Keep personally identifying tokens out of logs and disclose collection/storage in the app's privacy materials.

## Phone app messages and Mobile SDK

The Connect IQ side uses a mailbox/event model rather than a persistent socket. Messages can arrive while the wearable app is not active; register for message callbacks and make the handler resilient to delayed delivery, app restarts, duplicate commands, and stale state. Keep payloads small and use only serializable supported types (primitive values and supported arrays/dictionaries).

The Connect IQ Mobile SDK is separate from the watch SDK:

- **Android:** distributed separately (Garmin currently links the artifact through Maven Central). Its initialization is asynchronous; wait for the ready callback before using further APIs. Device/app status and message delivery are asynchronous. Garmin Connect Mobile is part of the communication route.
- **iOS:** distributed as a framework/package. Device discovery and store/install actions hand off to Garmin Connect Mobile; plan for your app to background/suspend during that handoff. Register to receive connection events and messages.
- **Simulator:** Android ADB mode is a development path distinct from physical BLE communication.

For a true phone companion application, follow Garmin's platform-specific setup instructions exactly; versions, package coordinates, callback names, and Apple/Android requirements change over time.

## Bulk synchronization and content import

A bulk sync transitions the app into a system-managed sync context. Provide the expected sync delegate, check whether work is needed, report progress, handle cancellation, and always send completion with either success or a useful error. Use this flow for large downloads when ordinary BLE transfer is unsuitable and the target device supports the required connection.

FIT/GPX responses can be parsed into device-managed content. The response path may return an iterator, indicate full storage, or yield no compatible items. `PersistedContent` exposes the resulting courses/routes/tracks/waypoints/workouts and can convert supported objects to native-app intents.

## Failure-state checklist

- Phone absent, Bluetooth disabled, and Wi-Fi unavailable.
- Request timeout, non-success HTTP code, empty body, unexpected content type.
- OAuth denied, expired token, delayed callback, and revoked account.
- Message received after app restart or for an older schema.
- Transfer cancellation, device storage full, unsupported FIT/GPX content.
- Companion-app handoff causes foreground activity to suspend.

## Official sources

- [HTTPS and web requests](https://developer.garmin.com/connect-iq/core-topics/https/)
- [Authenticated web services](https://developer.garmin.com/connect-iq/core-topics/authenticated-web-services/)
- [Communicating with mobile apps](https://developer.garmin.com/connect-iq/core-topics/communicating-with-mobile-apps/)
- [Downloading content](https://developer.garmin.com/connect-iq/core-topics/downloading-content/)
- [Android Mobile SDK](https://developer.garmin.com/connect-iq/core-topics/mobile-sdk-for-android/)
- [iOS Mobile SDK](https://developer.garmin.com/connect-iq/core-topics/mobile-sdk-for-ios/)
- [API reference: Communications](https://developer.garmin.com/connect-iq/api-docs/Toybox/Communications.html)
- [API reference: Authentication](https://developer.garmin.com/connect-iq/api-docs/Toybox/Authentication.html)
- [API reference: BluetoothLowEnergy](https://developer.garmin.com/connect-iq/api-docs/Toybox/BluetoothLowEnergy.html)
- [API reference: PersistedContent](https://developer.garmin.com/connect-iq/api-docs/Toybox/PersistedContent.html)
