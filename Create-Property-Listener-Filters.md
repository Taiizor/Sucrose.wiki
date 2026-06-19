# Create: Property Listener & Built-in Filters

When a user adjusts a control in the Portal's **Customize** panel, Sucrose pushes the new value into your running wallpaper by calling a JavaScript function — the **property listener**. This page documents the listener contract (`SucrosePropertyListener(name, val)`), the **built-in visual filter keys** that the generated GIF/Video/YouTube wrappers already understand (so you can reuse the same key names in your own Web wallpapers), and the **playback/engine-state wrapper functions** (`SucrosePlay`, `SucroseStretchMode`, and friends). Together these let your wallpaper respond to user settings and engine state live, with no restart.

## Contents

- [The property listener contract](#the-property-listener-contract)
- [Where the template comes from](#where-the-template-comes-from)
- [The val object by control type](#the-val-object-by-control-type)
- [Built-in visual filter keys](#built-in-visual-filter-keys)
- [Playback and engine-state wrappers](#playback-and-engine-state-wrappers)
- [StretchMode → object-fit mapping](#stretchmode--object-fit-mapping)
- [Live re-application](#live-re-application)
- [Worked example](#worked-example)
- [Tips and gotchas](#tips-and-gotchas)
- [See also](#see-also)

## The property listener contract

Your wallpaper implements one function that receives every customization change:

```js
function SucrosePropertyListener(name, val) {
  switch (name) {
    case "ui_font_size":
      setFontSize(val.value);            // val is the full control object; val.value is the chosen value
      break;
    case "ui_color_matrixcolor":
      setColor(val.value);               // colorpicker → "#AARRGGBB"
      break;
    // ...one case per PropertyList key
  }
}
```

- **`name`** is the key from your `SucroseProperties.json` `PropertyList` (for example `ui_font_size`, `folder_rain`).
- **`val`** is the **full serialized control model**, not just the raw value. The user's chosen value is in `val.value`. Other control fields are also present (a slider carries `val.min`, `val.max`, `val.step`; a dropdown carries `val.valuetext`; and so on), so you can use them for clamping or display.

This function is called once per property on initial load (Sucrose applies all current values when the wallpaper starts) and again whenever the user changes a control.

## Where the template comes from

The exact JavaScript call is not hard-coded by Sucrose — it comes from the `PropertyListener` field of your `SucroseProperties.json`. That field is a `string.Format` template where `{0}` is the property key and `{1}` is the value's JSON. The conventional (and recommended) template is:

```json
{
  "PropertyListener": "SucrosePropertyListener('{0}', {1});",
  "PropertyList": { "...": { } }
}
```

At runtime the engine iterates `PropertyList`, serializes each control to JSON, and runs `string.Format(PropertyListener, key, valueJson)`, producing calls like:

```js
SucrosePropertyListener('ui_font_size', { "max":30, "min":5, "step":1, "type":"slider", "value":15 });
```

So in your handler, `name === "ui_font_size"` and `val.value === 15`. See [Create Customization Controls](Create-Customization-Controls) for the full control-type catalog and the `SucroseProperties.json` schema.

## The val object by control type

Because `val` is the whole control model, the useful fields depend on the control `type`:

| Control `type` | Read from `val` | Value type |
|----------------|-----------------|-----------|
| `slider` | `val.value` (plus `val.min`, `val.max`, `val.step`) | number (double) |
| `numberbox` | `val.value` (plus `val.min`, `val.max`, `val.places`) | number (double) |
| `checkbox` | `val.value` | boolean |
| `dropdown` | `val.value` (selected index) and `val.valuetext` (selected item) | number index |
| `textbox` | `val.value` | string |
| `passwordbox` | `val.value` | string |
| `colorpicker` | `val.value` | string, 8-digit ARGB hex `#AARRGGBB` |
| `filedropdown` | `val.value` | string (file path) |
| `button` | `val.value` | string |
| `label` | (section/header divider) | string |

`colorpicker` values are ARGB hex such as `#FF00FF00`; wallpapers often convert this to CSS (`rgb`/`hsl`) themselves. The exact serialization can vary, so verify against a running instance.

## Built-in visual filter keys

Sucrose ships generated HTML wrappers for Gif, Video, and YouTube wallpapers (`GifContent.html`, `VideoContent.html`, `YouTubeContent.html`). Their built-in `SucrosePropertyListener` already recognizes a standard set of visual filter keys. If you author your own Web wallpaper, you can **reuse these same key names** so your customization controls feel consistent with the built-in types — and so the values map cleanly onto CSS filters.

Recognized built-in filter keys:

| Key | Effect | Typical value |
|-----|--------|---------------|
| `scale` | Zoom / scale factor | number |
| `saturate` | Saturation | number (CSS `saturate()`) |
| `hue-rotate` | Hue rotation | number (degrees) |
| `brightness` | Brightness | number (CSS `brightness()`) |
| `contrast` | Contrast | number (CSS `contrast()`) |
| `blur` | Blur | number (px) |
| `grayscale` | Grayscale | number (CSS `grayscale()`) |
| `sepia` | Sepia | number (CSS `sepia()`) |
| `invert` | Invert colors | number (CSS `invert()`) |
| `mirror` | Flip the image | `Flat` / `Vertical` / `Horizontal` / `VerticalHorizontal` |
| `animation` | Entry/idle animation | `Flat` / `Flip` / `Pulse` / `Shake` / `Bounce` / `Wiggle` |
| `playbackRate` | Playback speed | number |
| `muted` | Mute audio | boolean |
| `caption` | Captions (YouTube only) | boolean |

These are the same keys the built-in wrappers translate into CSS filters and transforms. For `mirror` and `animation`, the wrappers receive `val.value` as a 0-based index into the member list (the strings above are the dropdown item names, also available as `val.valuetext`); the wrappers map the index back to the member name via an array lookup.

## Playback and engine-state wrappers

Beyond per-property changes, Sucrose can push **engine-state** callbacks — playback control, loop/shuffle/stretch state, speed, and volume. The built-in HTML wrappers implement these; in your own Web wallpaper you implement the ones whose template you declare in `SucroseCompatible.json` (see [Create JS Bridge](Create-JS-Bridge)). The conventional function names:

| Function | Purpose | `SucroseCompatible.json` key |
|----------|---------|------------------------------|
| `SucrosePlay()` | Resume playback | (engine-state) |
| `SucrosePause()` | Pause playback | (engine-state) |
| `SucrosePlayPause()` | Toggle play/pause | (engine-state) |
| `SucroseLoopMode(state)` | Set loop on/off | `LoopMode` |
| `SucroseShuffleMode(state)` | Set shuffle on/off | `ShuffleMode` |
| `SucroseStretchMode(mode)` | Set fit mode (see mapping below) | `StretchMode` |
| `SucroseSpeedRate(rate)` | Set playback speed (`playbackRate`) | (engine-state) |
| `SucroseVolumeLevel(level)` | Set volume | `VolumeLevel` |
| `SucroseThemeType(theme)` | Light/dark theme change | `ThemeType` / `SystemTheme` |

```js
window.SucroseStretchMode = function (mode) {
  document.querySelector("video").style.objectFit = stretchToObjectFit(mode);
};
window.SucroseSpeedRate = function (rate) {
  document.querySelector("video").playbackRate = rate;
};
```

## StretchMode → object-fit mapping

`SucroseStretchMode(mode)` receives one of four mode strings, which the built-in wrappers map to the CSS `object-fit` property:

| `mode` | CSS `object-fit` |
|--------|------------------|
| `None` | `none` |
| `Fill` | `fill` |
| `Uniform` | `contain` |
| `UniformToFill` | `cover` |

Match this mapping in your own wallpapers so the Portal's stretch setting behaves consistently. (`UniformToFill` is the default stretch mode used across Sucrose — see [Settings Wallpaper](Settings-Wallpaper).)

## Live re-application

You do not need to handle restarts. When the user changes a control in the Portal, the engine watches the wallpaper's properties file with a `FileSystemWatcher` and re-pushes the changed values to the running page via the same `SucrosePropertyListener` call — the wallpaper updates live. The trigger file is removed after roughly three seconds. This is why your handler should be idempotent and cheap: it can be called repeatedly. See [Customizing Wallpaper](Customizing-Wallpaper).

## Worked example

A `colorpicker` and a `slider` from `SucroseProperties.json`:

```json
{
  "PropertyListener": "SucrosePropertyListener('{0}', {1});",
  "PropertyList": {
    "ui_rain_matrixspeed": { "type":"slider", "text":"loc_rain_matrixspeed", "min":10, "max":60, "step":1, "value":24 },
    "ui_color_matrixcolor": { "type":"colorpicker", "text":"loc_color_matrixcolor", "value":"#FF00FF00" }
  }
}
```

The matching handler in the wallpaper's JavaScript:

```js
function SucrosePropertyListener(name, val) {
  switch (name) {
    case "ui_rain_matrixspeed":
      rainSpeed = val.value;                  // 10..60
      break;
    case "ui_color_matrixcolor":
      rainColor = argbHexToCss(val.value);    // "#FF00FF00" -> "rgb(0,255,0)"
      break;
  }
}
```

## Tips and gotchas

- **`val` is the whole control, not the bare value** — read `val.value` (and for dropdowns `val.valuetext`).
- **The function name is set by your `PropertyListener` template**, not by Sucrose. Use the standard `SucrosePropertyListener('{0}', {1});` so values arrive as `(name, valueObject)`.
- **Reuse the built-in filter keys** (`scale`, `blur`, `mirror`, `animation`, …) where they fit; they have well-defined semantics and value sets.
- **`mirror` and `animation` are dropdowns whose `val.value` is a numeric 0-based index** into the member list, not a string — index into the same member arrays the built-in wrappers use (mirror: `Flat`/`Vertical`/`Horizontal`/`VerticalHorizontal`; animation: `Flat`/`Flip`/`Pulse`/`Shake`/`Bounce`/`Wiggle`). The member name is also available as `val.valuetext`.
- **Match the StretchMode mapping** so the Portal's stretch control works as users expect.
- **Your handler is called repeatedly** (on load and on every change, including live re-application) — keep it fast and side-effect-safe.
- **Properties are delivered by browser engines only.** Gif/Video/YouTube get them through the built-in wrappers; native Application wallpapers do not receive the JS bridge. See [Choosing Engines](Choosing-Engines).

## See also

- [Create Customization Controls](Create-Customization-Controls) — the `SucroseProperties.json` schema and every control type
- [Create JS Bridge](Create-JS-Bridge) — detection, `SucroseCompatible.json`, and the template/hook model
- [Create Audio API](Create-Audio-API) and [Create System API](Create-System-API) — the live-data callbacks
- [Customizing Wallpaper](Customizing-Wallpaper) — the Portal Customize panel and live re-apply
- [Create Compatibility](Create-Compatibility) — Wallpaper Engine / Lively property fallbacks
- [Settings Wallpaper](Settings-Wallpaper) — the stretch and playback settings these wrappers react to
