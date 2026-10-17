# Sensors, Position, and Activity Data

## Sensor API layers

`Toybox.Sensor` has two broad jobs:

- Read current/periodic sensor information (built-in and user-paired sensors) through enabled sensor types and callbacks.
- Request higher-frequency batches for supported motion sensors through a single registered sensor-data listener.

These are distinct flows. Ordinary sensor events are a low-rate current snapshot; high-frequency registration supplies arrays of samples over a requested period. The high-frequency path has device, app-type, permission, and active/inactive constraints. It allows only one listener at a time, and a data field must not call APIs that Garmin documents as crashing in that app type. Always unregister when finished and handle registration failures.

For high-frequency data, set only the sensors and sample rate needed, use the max rate for the current device/context rather than assuming a fixed number, and account for batched callback timing. Optional timestamps help synchronize streams. Apply filters only when the algorithm needs them; test with captured data as well as synthetic simulator sensor values.

## Pairing external sensors

If an app/data field supports its own ANT/BLE peripheral, the system sensor-pairing flow is preferable to an undocumented custom pairing UI. Implement the app-base sensor delegate hooks, scan quickly, report discovered sensors, pair/unpair, and call the system completion methods. Pairing runs without the usual foreground view flow; design it as a system-managed workflow and test it with the simulator's Manage Sensors feature or native pairing launch mode.

Use `AntPlus` when a supported ANT+ profile and system-managed paired sensor fit the need. Use generic `Ant` channels when you must communicate with a supported ANT device at a lower level. Support varies across products. For BLE, the `BluetoothLowEnergy` APIs and their detailed security/connection lifecycles should be read directly before implementation.

## Positioning

`Toybox.Position` represents coordinates and location events. Request location callbacks only when needed, then stop them when the feature ends. A position result may contain unavailable/invalid components while the receiver acquires a fix; do not assume that a callback instantly means a usable GPS fix. Treat accuracy, age, and signal status as part of the data decision.

Multi-band/constellation options are product-specific. Use capability checks such as configuration-support APIs rather than forcing an unsupported GPS mode. Position access requires the manifest permission and is restricted by app type and foreground/background state.

## Activity recording and FIT

The recording lifecycle is explicit:

1. Request the relevant `Fit` permission and decide sport/subsport/session metadata.
2. Create a session through `ActivityRecording.createSession()`.
3. Start it only in response to an appropriate user action and supported context.
4. Stop/pause according to the intended state machine.
5. Save to retain the FIT activity or discard it intentionally; clear references after finalization when useful for memory.

Only one session may be active/exist under the documented session rules. A sport enum describes FIT metadata but does not magically enable every native sport-specific behavior on every device. Swimming lap sessions can require pool length. Test the whole recording lifecycle with simulator FIT data and on-device activity controls.

### FIT developer fields

`FitContributor` lets an app write custom values into FIT records/laps/sessions. Declare fields and presentation metadata in resource XML, use the same stable numeric ID in the code that creates the field, and choose the appropriate FIT message type. Numeric record values can be plotted; labels, units, precision, and display flags affect how the values appear after sync. Validate output with the SDK's FIT tooling and Garmin Connect before publication.

## Activity control and data fields

A data field integrates into Garmin's native activity pages and has a stricter execution/input contract than a full app. Newer activity-control methods can update routes/workouts during activity with explicit permission/API constraints. Treat route/workout changes as high-impact actions: validate current activity state, get user intent, and provide understandable feedback.

## Wellness/profile/history data

- `Toybox.UserProfile`: personal profile information and some athletic metrics; requires `UserProfile` permission.
- `Toybox.ActivityMonitor`: current-day activity totals and available history.
- `Toybox.SensorHistory`: on-device historical sensor samples, typically delivered by iterators.
- `Toybox.Weather`: cached weather/forecast on supported devices and connected contexts.

Data availability, history depth, sample interval, unit, and user privacy state vary. Optional fields should be feature-checked and null-checked. Do not infer a continuous uniform time series from a history iterator. Treat health/profile data as sensitive, request only what is needed, disclose use, and avoid retaining it longer than needed.

## Testing checklist

- Build each declared target with the relevant permissions.
- Test no sensor, sensor not paired, sensor disconnect, partial/old readings, and user permission denial.
- Test active-to-inactive transitions and repeated start/stop.
- Feed simulator sensor data or FIT playback, then compare physical hardware.
- Inspect FIT output and verify custom field IDs and units after upload/sync.
- Check that the feature uses expected battery and can operate if GPS/network is unavailable.

## Official sources

- [Sensors](https://developer.garmin.com/connect-iq/core-topics/sensors/)
- [Pairing wireless devices](https://developer.garmin.com/connect-iq/core-topics/pairing-wireless-devices/)
- [ANT and ANT+](https://developer.garmin.com/connect-iq/core-topics/ant-and-ant-plus/)
- [Bluetooth Low Energy](https://developer.garmin.com/connect-iq/core-topics/bluetooth-low-energy/)
- [Positioning](https://developer.garmin.com/connect-iq/core-topics/positioning/)
- [Activity recording](https://developer.garmin.com/connect-iq/core-topics/activity-recording/)
- [Activity control](https://developer.garmin.com/connect-iq/core-topics/activity-control/)
- [Quantifying the user](https://developer.garmin.com/connect-iq/core-topics/quantifying-the-user/)
- [API reference: Sensor](https://developer.garmin.com/connect-iq/api-docs/Toybox/Sensor.html)
- [API reference: ActivityRecording](https://developer.garmin.com/connect-iq/api-docs/Toybox/ActivityRecording.html)
- [API reference: Position](https://developer.garmin.com/connect-iq/api-docs/Toybox/Position.html)
