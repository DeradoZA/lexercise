# Advanced Core Topics

## Complications

Complications are watch-face-oriented data items with a publish/subscribe model. Device apps and audio-content provider apps can publish; watch faces subscribe. The manifest permissions differ for those roles. A publisher declares stable complication IDs and descriptive labels/resources, then publishes updated values. A subscriber declares its permission, discovers supported IDs, registers for changes, and re-establishes subscriptions when the app starts. Handle publisher uninstall/removal and `ComplicationNotFoundException` instead of assuming a source stays installed.

Treat labels, units, ranges, and value types as a contract. Use stable IDs across releases; changing them can break consumers. Convert unit-backed numeric values into the user's configured units as required by the API. Public complications can have additional Face It presentation constraints.

## Activity prompts

At API level 5.2, `Toybox.ActivityPrompts` lets a data field register as the activity voice-prompt output handler, for example to route lap/workout speech through a separate TTS system. This is a specialized opt-in integration, not an app notification API. The user must authorize prompt handling; the app needs the `ActivityPrompts` permission and must respond to changes in output-handler state. If the external speech engine is unavailable, unregister so the device can fall back to its built-in prompt handler. Check exact callback/API availability and supported products before relying on it.

## Monkey Style and personality

Monkey Style is a resource-oriented property language for adapting UI values to product personality. Define named style/personality classes with constants such as position, font, color, and resource references; use them from layouts or generated `Rez.Styles` values. This can keep layout styling out of runtime code and allow Jungle configuration to select product-specific personalities. Use it for shared visual decisions, not as a replacement for genuine device-specific layout testing.

## Maps and map overlays

On products with onboard mapping, `WatchUi.MapView` displays a map region and `MapTrackView` can show active-position context. Choose preview versus browse interaction, define a geographic visible area, and reserve an appropriate screen area if overlaying UI. `MapPolyline` and `MapMarker` add a route and point annotations. The simulator's map rendering may depend on network-backed imagery and can differ from device map coverage; validate on actual supported products.

## Data-field-specific UX

Data fields are extensions of the built-in activity experience. Keep content glanceable while moving, account for activity-recording lifecycle, and avoid interactions that require prolonged attention. Touch support is limited and product-dependent; the data-field alert path is separately gated and user-configurable. Use Garmin's UX and review guidelines when deciding whether a feature belongs in a data field or a full watch app.

## User attention and accessibility

The `Attention` module can provide short haptic/audio/visual feedback. Display technology changes how backlight behaves; an AMOLED screen may spend substantial power while bright. Use the flashlight API only when the device supports it and only for an appropriate task. Check return values and capability APIs because brightness, color, and strobe choices differ by hardware.

Enhanced readability settings can change font scale on supported devices. React to device-setting changes where necessary, and measure text after applying the effective font. Localization also changes string length and character coverage; test translated resources and avoid layouts that rely on a single language's width.

## Release and store workflow

The technical release path is build for declared products, run tests, export `.iq`, upload in the developer portal, supply accurate listing material, and respond to review feedback. The exact portal forms, review policies, monetization arrangements, and review times may change. Check the live review guidelines and developer agreement before each release.

For apps that collect data, evaluate applicable privacy, security, retention, and deletion obligations. Request only relevant permissions; explain collection/use to users; secure backend data; and do not imply Garmin endorsement without authorization. This is a development reminder, not legal guidance.

## Core-topic sources

- [Complications](https://developer.garmin.com/connect-iq/core-topics/complications/)
- [Activity prompts](https://developer.garmin.com/connect-iq/core-topics/activity-prompts/)
- [Monkey Style](https://developer.garmin.com/connect-iq/core-topics/monkey-style/)
- [Native controls and mapping](https://developer.garmin.com/connect-iq/core-topics/native-controls/)
- [Getting the user's attention](https://developer.garmin.com/connect-iq/core-topics/getting-the-users-attention/)
- [User Experience Guidelines](https://developer.garmin.com/connect-iq/user-experience-guidelines/)
- [Publishing to the Store](https://developer.garmin.com/connect-iq/core-topics/publishing-to-the-store/)
- [App Review Guidelines](https://developer.garmin.com/connect-iq/app-review-guidelines/)
- [Garmin developer agreement](https://developer.garmin.com/connect-iq/sdk/)
