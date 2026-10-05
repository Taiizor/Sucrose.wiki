# Wallpaper Cycling

**Wallpaper Cycling** turns your [library](Managing-Library) into a slideshow: Sucrose automatically switches to a different installed wallpaper on a timer, either in order or at random. You configure it in the **Wallpaper Cycling** dialog from the top toolbar, and you can exclude individual wallpapers from the rotation. This page documents the cycling settings (active flag, transition time, transition type), how to build the exclusion list, and where the configuration is stored.

## Contents

- [Opening Wallpaper Cycling](#opening-wallpaper-cycling)
- [Cycling settings](#cycling-settings)
- [Transition types](#transition-types)
- [The exclusion list](#the-exclusion-list)
- [Resetting the exclusion list](#resetting-the-exclusion-list)
- [Where cycling is stored](#where-cycling-is-stored)
- [Related per-wallpaper playback settings](#related-per-wallpaper-playback-settings)
- [See also](#see-also)

---

## Opening Wallpaper Cycling

Open the **Wallpaper Cycling** dialog from the Portal top toolbar (icon `PlayCircle48`, command `WallpaperCyclingCommand`). Its settings are stored in `Cycling.json`. See [Portal Interface Tour](Portal-Interface-Tour) for the toolbar layout.

> 📷 **Screenshot needed:** The Wallpaper Cycling dialog showing the active toggle, transition-time number box, transition-type dropdown, and the reset-exclusion button.

## Cycling settings

| Setting | Control | Key | Default | Range / options |
|---|---|---|---|---|
| **Cycling active** | ToggleSwitch | `Active` | `false` | on / off |
| **Transition time** | NumberBox | `TransitionTime` | `1800` | 10–99999 seconds |
| **Transition type** | ComboBox | `TransitionType` | (default from `SSDMMC.TransitionType`) | `Random`, `Sequential` |
| **Reset exclusion list** | Button | `Exclusion` | `[]` | clears all per-wallpaper exclusions |

Turn **Cycling active** on, set how many seconds each wallpaper stays up via **Transition time**, and choose how the next wallpaper is picked with **Transition type**.

## Transition types

| Type | Behavior |
|---|---|
| **Sequential** | Walks through the eligible library wallpapers in order. |
| **Random** | Picks the next wallpaper at random from the eligible set. |

Only wallpapers that are **not** on the exclusion list participate in either mode.

## The exclusion list

By default every installed wallpaper is eligible for cycling. To keep a specific wallpaper out of the rotation, open its [library card](Managing-Library) context menu and use the **Add to Cycle / Remove from Cycle** command — *Remove from Cycle* puts the wallpaper on the **Exclusion** list in `Cycling.json` (taking it out of rotation), and *Add to Cycle* removes it from the Exclusion list, bringing it back into rotation. This is the per-wallpaper control; the cycling dialog itself holds the global active flag, timing, and order.

## Resetting the exclusion list

The **Reset exclusion list** button in the Wallpaper Cycling dialog clears every entry from the `Exclusion` list (`[]`), making all library wallpapers eligible again in one step. Use it if you have excluded several wallpapers and want to start the rotation over with everything included.

## Where cycling is stored

All cycling configuration lives in `%AppData%\Sucrose\Setting\Cycling.json` (the active flag, transition time, transition type, and the exclusion list). See [Data Locations](Data-Locations) and [Settings Persistence](Settings-Persistence) for how Sucrose stores and reloads these JSON settings.

## Related per-wallpaper playback settings

Cycling chooses *which* wallpaper plays; two separate **Settings → Wallpaper** toggles govern *how* the currently playing media behaves and should not be confused with cycling:

| Setting | Key | Default | Effect |
|---|---|---|---|
| **Loop Mode** | `WallpaperLoop` | `true` | Loop the current video/GIF when it reaches the end. |
| **Shuffle Mode** | `WallpaperShuffle` | `true` | Shuffle within a multi-item wallpaper. |

These apply to the active wallpaper regardless of whether cycling is on. See [Settings: Wallpaper](Settings-Wallpaper) and [Choosing Engines](Choosing-Engines).

## See also

- [Managing the Library](Managing-Library)
- [Portal Interface Tour](Portal-Interface-Tour)
- [Settings: Wallpaper](Settings-Wallpaper)
- [Multi-Monitor Setup](Multi-Monitor)
- [Data Locations](Data-Locations)
- [Performance Rules](Performance-Rules)
