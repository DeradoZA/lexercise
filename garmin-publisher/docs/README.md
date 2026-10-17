# Garmin Connect IQ Development Wiki

Personal, offline-first field notes for building Garmin wearable apps with Connect IQ and Monkey C. The notes are written as summaries and practical reminders, not as a copied mirror of Garmin's documentation.

**Checked:** 2026-10-08. Garmin's SDK page listed Connect IQ SDK 9.2.0 on 2026-10-06. Treat version numbers, device support, APIs, policies, and store steps as changeable; verify them against the installed SDK before release.

## Start here

- [SDK setup and build loop](setup-and-build.md)
- [Monkey C essentials](monkey-c.md)
- [Project, manifest, and lifecycle](project-model.md)
- [Platform services, storage, and build configuration](platform-services.md)
- [Views, layouts, and input](ui-and-layouts.md)
- [UI, graphics, and native controls](ui-graphics-controls.md)
- [Resources and data](resources-and-data.md)
- [Runtime constraints and device APIs](runtime-and-device-apis.md)
- [Sensors, positioning, and activity/FIT data](sensors-and-activities.md)
- [Connectivity and mobile integration](connectivity-and-mobile.md)
- [Advanced Core Topics](advanced-core-topics.md)
- [Toybox API reference guide](api-reference-guide.md)
- [Debugging and testing](debugging-and-testing.md)
- [UX and publishing checklist](ux-and-publishing.md)
- [Official documentation map](reference-map.md)

## A practical learning path

1. Install the SDK and Monkey C extension, verify the toolchain, and run a generated app in the simulator.
2. Read the manifest and entry-point notes; identify the app type, API floor, permissions, and supported products.
3. Trace startup from `AppBase` to the initial `View`, then inspect how that view renders and receives input.
4. Add one feature at a time, checking device/API compatibility and memory/battery implications as you go.
5. Test on a simulator and at least one real device when hardware behavior matters; export and review the `.iq` package before submission.

## Offline boundary

These Markdown notes are available offline and summarize the practical model for the major API and Core Topic areas. Exact method signatures, supported products, API levels, device catalog data, SDK downloads, store policy/dashboard, and forums remain linked externally because they are generated or change over time. For fully offline work, install the SDK/device definitions and keep Garmin's SDK-provided reference materials locally where available. The wiki is a guide, not a replacement for the licensed SDK or its reference.

## This workspace

The open project is a Monkey C app with `manifest.xml`, `monkey.jungle`, `source/`, and `resources/`. Its compiled artifacts are under `bin/`; treat those as build output, not source. This wiki lives one directory above the project in `Lexercise/docs/`.
