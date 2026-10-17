# SDK Setup and Build Loop

## Toolchain pieces

- **Connect IQ SDK:** Monkey C compiler, resource compiler, simulator, debugger, and device/API definitions.
- **SDK Manager:** Garmin's recommended way to install SDK releases and simulator device definitions.
- **Monkey C VS Code extension:** project commands, manifest editing, build integration, simulator launch, and debugging.
- **Simulator/device:** the simulator is fast for iteration; a physical device is needed to validate hardware-specific behavior.

The Garmin SDK page currently lists Connect IQ 9.2.0 (checked 2026-10-08; page updated 2026-10-06). SDK releases and supported devices change, so use the current SDK Manager rather than relying on a pinned download link in these notes.

## Initial setup

1. Install and launch Garmin's SDK Manager; complete its setup and install an SDK plus the device definitions you plan to test.
2. Install Garmin's Monkey C extension from the VS Code Marketplace.
3. Run **Monkey C: Verify Installation** from the command palette.
4. Open the project folder containing `manifest.xml` and `monkey.jungle`.
5. Select a target product, build, and run in the simulator before adding features.

## Iteration loop

1. Edit Monkey C under `source/`; edit XML/resource files under `resources/`.
2. Build for the intended product(s), not just the simulator default.
3. Inspect compiler/resource-compiler errors first; they often identify a manifest, resource ID, or XML issue precisely.
4. Run the selected product in the simulator. Use breakpoints and console output for behavior.
5. Re-test on physical hardware for sensors, GPS, battery, display characteristics, permissions, and lifecycle behavior.
6. Export a release `.iq` only after checking product support, permissions, versioning, and user-facing assets.

## Project landmarks

- `manifest.xml`: app identity, type, entry class, API floor, products, permissions, and other app metadata.
- `monkey.jungle`: project/build configuration.
- `source/`: Monkey C implementation.
- `resources/`: strings, layouts, images, fonts, menus, and other compiled resources.
- `bin/`: generated `.prg` and debug metadata; don't edit these by hand.

## Command-line orientation

The SDK includes command-line tools such as `monkeyc`, `monkeydo`, `simulator`, and `mdd`. Their exact arguments depend on SDK version and setup. Use the command help and installed SDK documentation as the authority; VS Code commands are generally the least error-prone route for a standard project.

## Official sources

- [Get the Connect IQ SDK](https://developer.garmin.com/connect-iq/sdk/)
- [Connect IQ overview](https://developer.garmin.com/connect-iq/overview/)
- [Programmer's Guide](https://developer.garmin.com/connect-iq/connect-iq-basics/)
- [Compatible devices](https://developer.garmin.com/connect-iq/compatible-devices/)
