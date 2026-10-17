# Toybox API Reference Guide

This guide is a map for looking up APIs, not a replacement for Garmin's generated reference. The generated API pages should be treated as the authority for signatures and product availability; the quick notes below explain where to start.

## How to read an API page

For a method or class, check all of these before calling it:

1. **Namespace and ownership:** module/class path tells you what to import and who owns the behavior.
2. **Since / API level:** establishes the minimum runtime level for that symbol.
3. **App types and runtime contexts:** module availability does not guarantee each method works in every app type or foreground/background/glance state.
4. **Supported devices:** some entries include a product list; absence of one broadens the listed support but does not remove method-specific constraints.
5. **Permissions:** request required manifest permissions only when the feature needs them.
6. **Signature and options:** check optional/nullable values, callback arity, enum values, dictionary keys, and units.
7. **Throws:** catch only documented exceptions that the app can recover from.
8. **Related classes and examples:** callbacks often depend on delegate/data classes shown in the same module.

For broad compatibility, set the project's `minApiLevel` intentionally and use a runtime `has` check for optional methods when supporting older APIs. A `has` check cannot make an unsupported app type/context legal; consult the method's notes too.

## High-value API areas

| Area | Start with | Useful neighboring references |
|---|---|---|
| App lifecycle, settings, resource loading | [`Toybox.Application`](https://developer.garmin.com/connect-iq/api-docs/Toybox/Application.html) | `Application.AppBase`, `Application.Storage`, `Application.Properties`, `Application.WatchFaceConfig` |
| Screens, controls, input | [`Toybox.WatchUi`](https://developer.garmin.com/connect-iq/api-docs/Toybox/WatchUi.html) | `View`, `Drawable`, delegates, menus, pickers, `GlanceView`, maps |
| Drawing, fonts, bitmaps | [`Toybox.Graphics`](https://developer.garmin.com/connect-iq/api-docs/Toybox/Graphics.html) | `Dc`, `BoundingBox`, `BufferedBitmap`, bitmap/font references, vector fonts |
| Device state, clock, diagnostics, handoff | [`Toybox.System`](https://developer.garmin.com/connect-iq/api-docs/Toybox/System.html) | `DeviceSettings`, `ClockTime`, `Intent`, `Stats`, `ServiceDelegate` |
| Current and high-rate sensors | [`Toybox.Sensor`](https://developer.garmin.com/connect-iq/api-docs/Toybox/Sensor.html) | `Info`, `SensorData`, sensor data classes, `SensorDelegate` |
| Position and coordinates | [`Toybox.Position`](https://developer.garmin.com/connect-iq/api-docs/Toybox/Position.html) | `Location`, `Info`, location-event callbacks |
| FIT activity sessions | [`Toybox.ActivityRecording`](https://developer.garmin.com/connect-iq/api-docs/Toybox/ActivityRecording.html) | `Session`, `FitContributor`, `Fit`, `SensorLogging` |
| HTTP, OAuth, phone messages, sync | [`Toybox.Communications`](https://developer.garmin.com/connect-iq/api-docs/Toybox/Communications.html) | `Authentication`, `PhoneAppMessage`, `OAuthMessage`, `SyncDelegate` |
| Routes, workouts, tracks and other stored content | [`Toybox.PersistedContent`](https://developer.garmin.com/connect-iq/api-docs/Toybox/PersistedContent.html) | `Iterator`, `Course`, `Route`, `Track`, `Waypoint`, `Workout`, `System.Intent` |
| Activity/wellness totals | [`Toybox.ActivityMonitor`](https://developer.garmin.com/connect-iq/api-docs/Toybox/ActivityMonitor.html) | `Info`, `History`, `SensorHistory`, `UserProfile` |
| User attention | [`Toybox.Attention`](https://developer.garmin.com/connect-iq/api-docs/Toybox/Attention.html) | tones, vibration, backlight, flashlight capability/results |
| Background events | [`Toybox.Background`](https://developer.garmin.com/connect-iq/api-docs/Toybox/Background.html) | `Application.AppBase`, `System.ServiceDelegate`, persistence |
| Watch-face data exchange | [`Toybox.Complications`](https://developer.garmin.com/connect-iq/api-docs/Toybox/Complications.html) | `Complication`, IDs, callbacks, publisher/subscriber permissions |
| User profile and wellness history | [`Toybox.UserProfile`](https://developer.garmin.com/connect-iq/api-docs/Toybox/UserProfile.html) | profile permission, heart-rate zones, activity history |
| Activity prompts | [`Toybox.ActivityPrompts`](https://developer.garmin.com/connect-iq/api-docs/Toybox/ActivityPrompts.html) | voice-prompt handler, delegate, user selection, permission |
| User-facing system notifications | [`Toybox.Notifications`](https://developer.garmin.com/connect-iq/api-docs/Toybox/Notifications.html) | notification actions, callbacks, launch state |
| Test framework | [`Toybox.Test`](https://developer.garmin.com/connect-iq/api-docs/Toybox/Test.html) | logger and simulator-run unit tests |

## Toybox directory: common module purposes

The online index is generated and includes a much larger module list than any short offline map can reproduce. Common areas include:

- **App/runtime:** `Application`, `System`, `Lang`, `Timer`, `Background`.
- **UI/rendering:** `WatchUi`, `Graphics`, `Fonts`, resource-related generated `Rez` code.
- **Wearable data:** `Sensor`, `SensorHistory`, `ActivityMonitor`, `UserProfile`, `Position`, `Weather`, `Activity`, `ActivityRecording`, `Fit`, `FitContributor`.
- **Communications:** `Communications`, `Authentication`, `BluetoothLowEnergy`, `Ant`, `AntPlus`, `PersistedContent`.
- **Device experiences:** `Attention`, `Notifications`, `Complications`, `ActivityPrompts`, audio/media-related modules where supported.
- **Utilities:** `Math`, `Time`, `StringUtil`, `System`, `PersistedContent` and module-specific exception types.

Use the full generated module index for current names and exact casing; modules/classes have been added and signatures change between SDK releases.

## Patterns when browsing the API

- Start at the namespace overview, then click the class actually returned/accepted by the method. For example, sensor registration leads to sensor-data wrapper classes; activity recording leads to `Session`.
- Search for `Since:` and `App Types and Runtime Contexts` in the method page, not only at module level.
- Read callback types carefully. A callback expecting `Method(responseCode, data)` is not interchangeable with one expecting a single data wrapper.
- Check unit documentation before conversion. Garmin APIs mix meters, centimeters, radians/degrees, milliseconds, seconds, and device/user-selected units.
- Check nullability and invalid data: a supported API can still return `null` when data is unavailable.
- Look for lifecycle restrictions and side effects such as app termination, view-stack mutation, starting a radio, or persisting content.
- Use the SDK's sample apps to learn call order and then verify all actual signatures against the installed release.

## Offline references

The public API site is generated online. The Connect IQ SDK installation includes tools and supporting reference material, but the exact local documentation packaging depends on SDK/extension version. Keep the SDK Manager, VS Code extension, and device definitions installed for offline builds; save this wiki alongside any SDK reference material permitted by Garmin's license. API docs and product catalogs are large generated datasets, so copying this entire site into markdown is not an appropriate substitute.

## Official sources

- [API reference index](https://developer.garmin.com/connect-iq/api-docs/)
- [Connect IQ SDK](https://developer.garmin.com/connect-iq/sdk/)
- [Device Reference](https://developer.garmin.com/connect-iq/device-reference/)
- [Core Topics index](https://developer.garmin.com/connect-iq/core-topics/)
- [Reference Guides](https://developer.garmin.com/connect-iq/reference-guides/)
