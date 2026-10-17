# Platform Services

This chapter connects several Core Topics that shape how an app is built and stays alive: data persistence, settings, background services, glances, intents, notifications, build configuration, signing, and reusable libraries.

## Persistence: choose the right storage layer

Think of the data by ownership and lifetime:

| Need | Mechanism | Mental model |
|---|---|---|
| Bundled, read-only app content | Resources (`Rez`) | Shipped with the app; localized/qualified at build time |
| User-facing configuration | Properties and settings | Declared in XML; settings are edited through Garmin's companion tools or supported on-device UI |
| App-owned mutable state | `Application.Storage` | Persistent key/value storage, distinct from resources |
| Legacy device compatibility | `AppBase` object-store methods | Older APIs with different semantics and migration concerns |
| Device-managed routes, courses, workouts, etc. | `PersistedContent` | Garmin-managed objects, often used with intents |

On API 2.4+, prefer `Application.Storage` for app-owned state and `Application.Properties` for declared property/settings values. Older object-store data does not automatically migrate to the newer storage format. If you support old APIs, check availability and implement any required migration deliberately. Validate serialized values against the documented supported data types; dictionaries/arrays cannot contain arbitrary runtime objects.

The object store consumes runtime memory. The newer storage module has documented size limits and persists writes differently. Check the current API reference for exact quotas and behavior before designing large data stores; this wiki avoids making those numbers a compatibility guarantee.

## Properties and app settings

A property is declared in a resource file with an ID and type; a setting binds a user-visible control/configuration to that property. The setting configuration controls presentation and validation (list, boolean, numeric, text-like input, etc.). Titles and prompts should use string resources and be localized. Group related options; use conditional groups for optional features. Array settings model a bounded list of repeated structured entries and return dictionaries at runtime.

When Garmin Connect or Garmin Express changes settings while the app is running, the application can respond through its settings-change lifecycle hook. Test settings changes through the simulator's persistent-storage/settings editor, and test the exported settings experience in Garmin's current companion apps. Some app types can offer on-device settings through dedicated view hooks; watch faces/data fields have special constraints around general input and views.

## Background services

Background code is a separate execution context, not an always-running thread. An app registers for supported events and returns a service delegate; a callback should do bounded work, persist what is needed, communicate with the foreground app when appropriate, and exit through the background API. The system may terminate services for resource pressure, so treat background work as best-effort and repeatable rather than guaranteed exactly-once work.

Important design consequences:

- Background services have a substantially smaller memory budget than foreground apps.
- Only code reachable and marked for background use should be included; use the `:background` annotation consistently for classes, globals, and dependencies required by that context.
- Resources may need a background/glance/foreground `scope`.
- Do not assume UI APIs or foreground sensor access are available in a service.
- Make event handling idempotent where duplicate or retried work would otherwise corrupt state.
- Simulate background events in the SDK simulator, then verify device behavior and service timing on hardware.

The event catalog varies; Garmin documents temporal, goal, sleep, step, activity-completion, OAuth, and phone-message event families with API-level annotations.

## Glances

A glance is a dashboard-sized summary for a widget, not a miniature full-screen app. Implement `AppBase.getGlanceView()` and a `WatchUi.GlanceView` where supported. API level 4+ devices require a real glance implementation for a widget to appear in the glance list; older devices can show a fallback.

Glance behavior depends on device resources: some devices keep the app alive for live updates, while constrained devices may launch it only for a scheduled/visible update and cache the rendered result. Requesting a redraw is not a promise of immediate execution. Keep startup and render work cheap, use glance-scoped resources, and move suitable expensive work to a background service. A displayed glance must remain useful when stale or disconnected.

## Intents and persisted content

`System.Intent` provides a system-mediated handoff. Watch apps/widgets can request launch of another compatible app with a URI scheme and a dictionary payload; the target receives launch state in `AppBase.onStart()`. Treat arguments as untrusted, optional input and validate them. Launching is asynchronous and can show a confirmation; handle app-not-installed, app-type, and overlapping-operation exceptions.

For Garmin-managed content such as courses, routes, tracks, waypoints, and workouts, use `PersistedContent` objects and their intent conversion rather than inventing a native-app URI. Enumerate with the relevant iterator and account for empty results, unsupported formats, and storage-full responses when content is downloaded.

## Notifications and attention

There are two different concepts:

- An application wake request asks the user to open the app; it is a request, not a forced launch.
- The notifications API can show actionable notifications on supported API/device combinations; actions are delivered back through launch state or registered notification callbacks.

Notification availability and presentation depend on API level and product personality. Avoid using notifications for advertising or essential operation. For immediate physical feedback, `Toybox.Attention` covers tones, vibration, and display backlight; flashlight hardware is optional and must be capability-checked. Keep alerts brief, user-relevant, and respectful of battery and safety context.

## Build configuration and resource qualifiers

Resource folders can be qualified for device, family (screen shape and optionally size), and language. More-specific resources override less-specific variants. Put language suffixes last; device and family qualifiers should not be combined in unsupported ways. Use this to adapt imagery, strings, and layout without branching every view in code.

Jungle configuration can select source/resource paths by product or screen family, add library barrels, and exclude annotated declarations for a product. A practical strategy is shared base code plus small, targeted overrides. Keep a product build matrix so that each qualified path is actually compiled.

## Signing and trust

Connect IQ uses signing keys to distinguish developer builds and store-approved packages. Keep the developer key backed up and stable: updates to a published app need the same key. Store it outside source control with appropriate protection. Never commit the private signing key or user/service credentials. Device support, trust level, and store-signed package behavior are described in Garmin's current security docs.

## Monkey Barrels

A Monkey Barrel is a reusable library/package containing Monkey C source and optionally resources. Export it, declare it in the consuming app's manifest/Jungle configuration, and constrain compatible versions deliberately. Annotations can let a consumer include only selected portions of a barrel. Remember that a barrel is distributed source material in compiled packaging, not a server-side opaque binary library.

## Official sources

- [Persisting data](https://developer.garmin.com/connect-iq/core-topics/persisting-data/)
- [Properties and app settings](https://developer.garmin.com/connect-iq/core-topics/properties-and-app-settings/)
- [Backgrounding](https://developer.garmin.com/connect-iq/core-topics/backgrounding/)
- [Glances](https://developer.garmin.com/connect-iq/core-topics/glances/)
- [Intents](https://developer.garmin.com/connect-iq/core-topics/intents/)
- [Notifications](https://developer.garmin.com/connect-iq/core-topics/notifications/)
- [Build configuration](https://developer.garmin.com/connect-iq/core-topics/build-configuration/)
- [Security](https://developer.garmin.com/connect-iq/core-topics/security/)
- [Shareable libraries](https://developer.garmin.com/connect-iq/core-topics/shareable-libraries/)
- [API reference: Application](https://developer.garmin.com/connect-iq/api-docs/Toybox/Application.html)
- [API reference: System](https://developer.garmin.com/connect-iq/api-docs/Toybox/System.html)
- [API reference: PersistedContent](https://developer.garmin.com/connect-iq/api-docs/Toybox/PersistedContent.html)
