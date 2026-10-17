# Debugging and Testing

## A useful test matrix

- Compile for the declared minimum API level and every product family you intend to support.
- Run the simulator on representative screen sizes and app launch contexts.
- Test hardware-dependent behavior on a physical device: sensors, GPS, buttons/touch, connectivity, battery, and lifecycle transitions.
- Exercise denied permissions, missing data, timeouts, and suspended/resumed state.
- Re-test after changing the manifest, resources, API floor, or SDK version.

## Console and breakpoints

`System.println()` is a quick way to trace state. In VS Code, output appears in the relevant console. On device, app text logs use `/GARMIN/APPS/LOGS`; create a file named for the app's PRG when needed. Use breakpoints and the Variables/Call Stack views in a simulator debugging session for stateful issues. Garmin documents VS Code debugging as simulator-based.

The SDK also includes `mdd`, a command-line debugger for loading a PRG with its debug XML and target product, then inspecting stack frames, variables, and execution. Prefer the extension for ordinary workflows; use `mdd` when its command-level inspection is useful.

## Crash logs

- App crashes commonly produce/update `/GARMIN/APPS/LOGS/CIQ_LOG.YAML` on supported devices. The trace includes app and source context.
- Device-level freezes/reboots may produce `/GARMIN/ERR_LOG.txt`; this is distinct from an app exception.
- Keep logs small and capture the SDK/API level, target product, reproduction steps, and relevant app version when diagnosing.

Exact log formats and locations can vary by Connect IQ/device version; consult the current debugging guide.

## Unit tests and regression checks

Garmin's Run No Evil framework (the `Toybox.Test` module) runs unit tests in the Connect IQ simulator, including tests for reusable Monkey Barrels. Mark test functions with the `:test` annotation; a test receives a `Test.Logger` and returns a Boolean pass/fail result. Test classes/custom test modules use the framework's required static-method pattern. `Test.assert*` calls are useful for simulator-time invariants and are removed from release executables.

The Monkey C extension Test Explorer can discover tests and configure simulator devices. The command-line path compiles with the unit-test option and runs the executable through the SDK tools; `barreltest` is the corresponding barrel workflow. Keep tests focused on deterministic logic that does not require a device: parsing, calculations, state transitions, and boundary conditions. Hardware/simulator integration still needs a separate test pass because a unit test cannot prove sensor availability, radio behavior, rendering differences, or app lifecycle timing.

For each bug fix, preserve a small reproducer or regression test where practical. After changing a manifest permission, API floor, resource qualifier, or supported-product list, rebuild every affected target instead of relying on a single successful compile.

## Profiling and exception reports

The simulator profiler reports total/self/average function time, call count, and call stacks. On supported hardware, compile with profiling enabled and inspect the generated `.PRF` file in the simulator profiler. A frequently called function can matter even with a low per-call average, so sort by both total time and call count.

The SDK's Error Reporting Application (ERA) can retrieve aggregated crash reports for published apps; the Garmin page describes a recent-report window, so investigate quickly. Use its app/crash grouping to find recurring filename/function/line combinations, then reproduce locally with the same app version, API level, and product family. Do not include personal or token data in diagnostic output.

## Official sources

- [Testing and debugging](https://developer.garmin.com/connect-iq/core-topics/debugging/)
- [Unit testing](https://developer.garmin.com/connect-iq/core-topics/unit-testing/)
- [Exception reporting tool](https://developer.garmin.com/connect-iq/core-topics/exception-reporting-tool/)
- [Profiling](https://developer.garmin.com/connect-iq/core-topics/profiling/)
- [Exception reporting tool](https://developer.garmin.com/connect-iq/core-topics/exception-reporting-tool/)
- [VS Code Monkey C extension and SDK](https://developer.garmin.com/connect-iq/sdk/)
