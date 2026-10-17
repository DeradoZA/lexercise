# UI, Graphics, and Native Controls

## App type determines interaction

Do not treat `WatchUi` as a universal full-screen UI toolkit. Watch apps can use richer input and view navigation; watch faces, data fields, and glances have narrower interaction contracts. A watch face may receive press/tap behavior in supported cases, and data fields have tightly constrained touch/alert support. Confirm the app type in the Core Topic guide and the target class's API documentation before building an interaction.

## Views, delegates, and page navigation

A view owns a screen of content. An input delegate translates user actions into behavior. Use `BehaviorDelegate` when the product-level intention (back, select, menu, next page) is more portable than a raw button/touch event. Use `InputDelegate` when specific events such as taps, swipes, holds, or keys matter. Return `true` only when the handler consumed the event; otherwise let the platform handle it.

View stack operations such as `pushView`, `popView`, and `switchToView` are not valid in every app/runtime context. Some app types cannot push views at all. Prefer native controls where the UX matches, and verify the throwing conditions in the API reference.

## Touch and button portability

Garmin devices combine touch displays, physical buttons, and different screen formats. Avoid designing a workflow that depends only on a gesture or a screen location unless the target set guarantees it. Selectables provide state-aware hit regions; buttons add behavior mapping. On button-only products, compatibility behavior can map up/down/select inputs to selectables. The exact supported input handlers vary by API level and device.

A portable input checklist:

1. Identify the lowest common input method across declared devices.
2. Provide an alternate path for touch-only or button-only differences.
3. Give visible focus/pressed/disabled states.
4. Make hit targets practical for the small display.
5. Test navigation with the simulator's device buttons and touchscreen emulation.

## Native controls

Use standard controls when they suit the task:

- **Menu/Menu2:** selectable actions, with Menu2 adding richer items and state.
- **Picker:** choose from an ordered set of values through a device-consistent interface.
- **Confirmation:** simple yes/no confirmation.
- **ProgressBar:** determinate or indeterminate progress feedback.
- **ViewLoop:** related pages browsed as a carousel.
- **Toast:** transient, non-interactive status message.
- **Action menu:** contextual actions related to the current view.
- **MapView/MapTrackView:** native map rendering on supported products.

XML resources are useful for static menus. Programmatic Menu2 is useful when the set or state of items is dynamic. Use the matching input delegate, and keep selection identifiers stable enough to handle in one place.

## Drawing with `Graphics.Dc`

The device context is supplied to view callbacks. Query its width/height at runtime and draw relative to those values, not a hard-coded product resolution. It provides text measurements, bitmap rendering, primitives, clipping, and (on newer APIs) alpha-aware fills/strokes, blending, transforms, and anti-aliasing.

For custom rendering:

- Clear or paint only the intended region and establish color/font/pen state before drawing.
- Measure text and fit it to the actual bounds; fonts and glyph metrics differ across products.
- Check whether newer methods exist if the app keeps a lower API floor; use a `has` check or separate product/API build path where necessary.
- Avoid large temporary buffers and repeated resource loads in `onUpdate()`.
- Use a graphics-pool resource reference only within its intended lifetime; a reference can be locked while dereferenced.
- Buffered bitmaps can be purged; unlike compiled static images, generated contents may need to be redrawn after reload.

## Fonts and layout geometry

System fonts are predictable but vary by product. Custom bitmap fonts provide control and glyph coverage but cost resource/runtime memory. Scalable vector fonts are only available on supported devices; query the Device Reference and provide acceptable fallback faces. Use text dimension APIs or text-fitting helpers instead of estimating widths by character count.

For layout XML, labels suit short strings; text areas handle constrained blocks by choosing fonts, wrapping, or truncating. Relative coordinates and sizes improve reuse but do not replace testing on round, rectangular, and small screens.

## Watch face configuration

Newer supported watch faces can expose native configuration data such as styles, complications, data colors, and accent colors. Declare configuration in resources, read the active configuration via the watch-face configuration API, and react to editor changes in the watch-face delegate. The on-device editor is only available on supported API/product combinations; retain a sensible default and older companion-app settings path if supporting older watches.

## Actionable API families

- `Toybox.WatchUi`: views, stack, delegates, menus, pickers, controls, glance and map views.
- `Toybox.Graphics`: drawing context, fonts, colors, images, buffers, geometry.
- `Toybox.Application.WatchFaceConfig`: native watch-face editor configuration.
- `Toybox.Timer`: scheduled callbacks for UI updates (not a guarantee of real-time execution).

## Official sources

- [User interface](https://developer.garmin.com/connect-iq/core-topics/user-interface/)
- [Layouts](https://developer.garmin.com/connect-iq/core-topics/layouts/)
- [Graphics](https://developer.garmin.com/connect-iq/core-topics/graphics/)
- [Input handling](https://developer.garmin.com/connect-iq/core-topics/input-handling/)
- [Native controls](https://developer.garmin.com/connect-iq/core-topics/native-controls/)
- [Monkey Style](https://developer.garmin.com/connect-iq/core-topics/monkey-style/)
- [Editing watch faces on device](https://developer.garmin.com/connect-iq/core-topics/editing-watch-faces-on-device/)
- [API reference: WatchUi](https://developer.garmin.com/connect-iq/api-docs/Toybox/WatchUi.html)
- [API reference: Graphics](https://developer.garmin.com/connect-iq/api-docs/Toybox/Graphics.html)
