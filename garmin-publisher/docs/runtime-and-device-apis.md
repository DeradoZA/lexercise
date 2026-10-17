# Runtime Constraints and Device APIs

## Design for constraints

Garmin watches vary substantially in screen, memory, battery, sensors, radios, and API level. A feature should be gated by documented API availability and product capability, not merely by whether it worked on one simulator target.

- Keep allocations and redraw work bounded.
- Treat sensor, GPS, network, and BLE access as intermittent and permission-dependent.
- Avoid work that drains battery or blocks the primary activity experience.
- Save only the state needed to resume; do not assume the process remains alive.
- Make disconnected/offline operation a normal state when the feature allows it.

## Sensor and activity data

Read Garmin's API docs for each sensor's event model, permissions, frequency restrictions, and availability in active/inactive/background states. Activity recording and FIT access are a separate capability with their own permission and product constraints. Do not infer behavior from similarly named APIs.

## Background work and glances

Background services, glances, and foreground apps have distinct resource and API access. Keep their resources scoped appropriately. A glance should answer a quick question with minimal interaction; it is not a miniature always-running full application.

## Network and companion communication

Communications, authenticated web services, downloads, BLE, and mobile SDK integration have separate lifecycle and permission requirements. Design for timeout, no phone, no network, authentication expiry, and user cancellation. Avoid making a watch feature unusable when its connection disappears unless connectivity is its explicit purpose.

## Runtime inspection

`Toybox.System.getDeviceSettings()` exposes device/runtime information; use the documented API to make device-aware choices. Avoid brittle product-name checks when a capability/API-level check is available.

## Official sources

- [Application and system modules](https://developer.garmin.com/connect-iq/core-topics/application-and-system-modules/)
- [Backgrounding](https://developer.garmin.com/connect-iq/core-topics/backgrounding/)
- [Glances](https://developer.garmin.com/connect-iq/core-topics/glances/)
- [Sensors](https://developer.garmin.com/connect-iq/core-topics/sensors/)
- [Positioning](https://developer.garmin.com/connect-iq/core-topics/positioning/)
- [Activity recording](https://developer.garmin.com/connect-iq/core-topics/activity-recording/)
- [Bluetooth Low Energy](https://developer.garmin.com/connect-iq/core-topics/bluetooth-low-energy/)
- [HTTPS](https://developer.garmin.com/connect-iq/core-topics/https/)
- [Authenticated web services](https://developer.garmin.com/connect-iq/core-topics/authenticated-web-services/)
- [Communicating with mobile apps](https://developer.garmin.com/connect-iq/core-topics/communicating-with-mobile-apps/)
- [Toybox API reference](https://developer.garmin.com/connect-iq/api-docs/)
