# Views, Layouts, and Input

## View and rendering model

A `WatchUi.View` represents a page. The framework calls lifecycle methods such as `onShow()`, `onLayout(dc)`, `onUpdate(dc)`, and `onHide()` at appropriate times. A view can own a layout composed of drawables; custom drawing is usually done with the supplied drawing context (`dc`).

If overriding `onUpdate()` while using a resource layout, call the parent implementation when you still want the layout's drawables rendered. Keep redraw work light: don't repeatedly load resources or perform slow data work just to paint a frame.

## Resource layouts

Layouts are XML under `resources/layouts/`. They let the resource compiler create device-specific drawable objects and can express labels, text areas, bitmaps, shapes, and custom drawables. The later drawable is drawn over earlier items when they overlap.

A text label is positioned text; a text area has a bounded width and height and can adapt text by selecting a font, wrapping, or truncating. Coordinates can be absolute or relative. Device dimensions and screen shapes vary, so avoid assuming one watch's pixel geometry applies everywhere.

```xml
<layout id="MainLayout">
    <label text="Practice" x="center" y="20" font="Gfx.FONT_MEDIUM" />
    <text-area id="Status" text="Ready" x="10%" y="40%" width="80%" height="30%" />
</layout>
```

Load a resource layout in `View.onLayout(dc)` with `setLayout(Rez.Layouts.MainLayout(dc))`. For dynamic state, update the relevant drawable or draw custom content in the view, following the API's supported methods.

## Custom drawables

A layout's `<drawable>` can name a custom class that extends `WatchUi.Drawable`. Override `draw(dc)` for custom rendering. XML `<param>` values are passed to the drawable initializer as a dictionary; call the base initializer with the parameters so the framework can process size/location fields.

## Layers

A view can add layers for independently drawn content or animation. Layers render in insertion order and have a memory cost similar to buffered graphics. Use them when separation/animation is valuable, not as a free overlay mechanism.

## Input and navigation

Use delegates and the native controls appropriate to the app type, product, and input hardware. Button, touch, and gesture availability are device dependent. Check `Toybox.WatchUi` docs and test on the target form factor. Keep interactions short and legible for a wrist-mounted screen.

## Official sources

- [User interface](https://developer.garmin.com/connect-iq/core-topics/user-interface/)
- [Layouts](https://developer.garmin.com/connect-iq/core-topics/layouts/)
- [Graphics](https://developer.garmin.com/connect-iq/core-topics/graphics/)
- [Input handling](https://developer.garmin.com/connect-iq/core-topics/input-handling/)
- [Native controls](https://developer.garmin.com/connect-iq/core-topics/native-controls/)
- [WatchUi API reference](https://developer.garmin.com/connect-iq/api-docs/Toybox/WatchUi.html)
