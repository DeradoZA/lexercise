# Project, Manifest, and Lifecycle

## App structure

A Connect IQ app has an `Application.AppBase` entry class declared in `manifest.xml`. The app type determines where it appears and which APIs are available. Garmin documents these types: watch face, data field, widget, watch app, and audio content provider.

The manifest is a runtime contract, not just packaging metadata. Review these fields whenever project capabilities change:

- `id`: unique app identifier.
- `entry`: the `AppBase` implementation.
- `type`: the application category.
- `minApiLevel`: lowest API level the app intends to support.
- `products`: devices the export should target.
- `permissions`: sensitive capabilities the app requests.
- localization and library dependencies, when applicable.

Keep the declared API floor and product list aligned with the code and actual testing. An API available on one watch may not be available on another.

## Startup path

1. The system creates the application object.
2. `AppBase.onStart(state)` runs for initialization or state restoration.
3. The system requests the initial view through `getInitialView()`.
4. Return the initial `View`, optionally paired with an input delegate, as an array.

Do not try to push a view from `onStart`; construct/return the initial view through the documented startup hook.

```monkeyc
function getInitialView() as Array {
    return [ new MainView(), new MainDelegate() ];
}
```

Use the exact signature and return typing supported by the installed SDK and project style.

## Lifecycle and state

Apps can be active, inactive, or suspended depending on product and launch context. Hardware access can change across those states. `onStop(state)` may be used to save state when a suspend is reported, and `onStart(state)` can restore it when resumed. Do not rely on install/update callbacks for essential behavior; Garmin notes they are not guaranteed to run.

Widgets may be launched from a glance list or from a full app/activity context. Glances are a separate, constrained entry point; design their data and resources specifically rather than treating them as a full app screen.

## Permissions and least privilege

Request only permissions needed for a feature. Explain the user-facing reason, handle denied or unavailable capabilities gracefully, and keep data collection proportionate. Permission IDs and their supported app types are listed in Garmin's manifest guide; check the table for the API level and products you target.

## Official sources

- [Manifest and permissions](https://developer.garmin.com/connect-iq/core-topics/manifest-and-permissions/)
- [Application and system modules](https://developer.garmin.com/connect-iq/core-topics/application-and-system-modules/)
- [Glances](https://developer.garmin.com/connect-iq/core-topics/glances/)
- [Backgrounding](https://developer.garmin.com/connect-iq/core-topics/backgrounding/)
- [Build configuration](https://developer.garmin.com/connect-iq/core-topics/build-configuration/)
