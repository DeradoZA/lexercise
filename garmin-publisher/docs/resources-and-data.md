# Resources and Data

## Resource compiler and `Rez`

Files beneath `resources/` are inputs to Garmin's resource compiler. It generates a `Rez` module containing IDs for layouts, strings, bitmaps, fonts, menus, and other supported resources. Reference those generated IDs from code rather than hard-coding compiled resource details.

Load resources on demand when needed and retain reusable resources appropriately. Loading can be expensive; don't load an image or other resource from a frequently executed screen-update path.

## Resource types

- **Strings:** localizable user-facing text. Provide a base language and translations where appropriate.
- **Bitmaps:** compiled for intended products; display capabilities and palettes vary.
- **Fonts:** custom fonts can increase runtime memory use; include only required glyphs when feasible.
- **Layouts and drawable lists:** structured UI and basic graphics declared in XML.
- **Menus:** menu definitions that can be paired with the platform's menu controls.
- **JSON data:** useful for relatively large, static data loaded only when needed; it is not a mutable persistence store.

## Scoping resources

For supported resource types, `scope` can limit which execution context receives a resource. Background-scoped resources are available to background, glance, and foreground contexts; glance-scoped resources are available to glances and foreground; foreground-scoped resources are only available to the foreground app. This helps control memory overhead in constrained contexts. Check API-level support for the exact resource tag.

## Persistence is different

A resource is bundled, compiled app content. It is not the right place for user-edited or changing data. Use the platform's storage/persistence APIs for state that must survive a process exit, and define how the app handles missing, stale, or incompatible saved data.

## Practical checks

- Ensure every referenced ID exists and matches its generated `Rez` namespace.
- Test resource variants against each intended product/language qualifier.
- Keep images and custom fonts small; executable size and runtime memory both matter.
- Do not assume a bitmap compiles identically for monochrome and color devices.
- Keep static datasets out of frequently allocated in-memory structures when a load-on-demand resource fits.

## Official sources

- [Resources](https://developer.garmin.com/connect-iq/core-topics/resources/)
- [Layouts](https://developer.garmin.com/connect-iq/core-topics/layouts/)
- [Persisting data](https://developer.garmin.com/connect-iq/core-topics/persisting-data/)
- [Properties and app settings](https://developer.garmin.com/connect-iq/core-topics/properties-and-app-settings/)
