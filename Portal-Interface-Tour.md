# Portal Interface Tour

The **Portal** (`Sucrose.Portal`) is the main settings and management window of Sucrose — the window you see when you open the app. It is built with **WPF-UI** (a Fluent design system) using MVVM and dependency injection. This page is a guided tour of the window's regions: the top navigation bar (Library / Store), the top toolbar (theme toggle, Create Wallpaper, Wallpaper Cycling, Display Preferences, Help, About), the search box, the seven Settings pages, and the bottom status bar. A key thing to know: the Portal is a window you can close at will — the **system-tray icon is owned by the Launcher process**, not the Portal.

## Table of contents

- [Window basics](#window-basics)
- [Top navigation: General mode vs Settings mode](#top-navigation-general-mode-vs-settings-mode)
- [The top toolbar](#the-top-toolbar)
- [The search box](#the-search-box)
- [The Settings pages](#the-settings-pages)
- [The status bar](#the-status-bar)
- [The tray icon is the Launcher's](#the-tray-icon-is-the-launchers)
- [See also](#see-also)

---

## Window basics

The main window (`MainWindow`) is a Fluent window, **900 × 600** (also its minimum size), centered on screen, with the title bar content extended into the window chrome. Light/dark theming follows your Windows system theme by default and is toggleable from the top toolbar (see below).

> 📷 **Screenshot needed:** The Portal main window with the top navigation bar and toolbar, a populated Library, and the bottom status bar visible.

---

## Top navigation: General mode vs Settings mode

The Portal uses a top navigation bar with two logical modes:

- **General mode** — shows the two main pages and the top toolbar:

  | Menu item | Page | Description |
  |-----------|------|-------------|
  | **Library** | `LibraryPage` | Your installed wallpapers. See [Managing Library](Managing-Library). |
  | **Store** | `StorePage` | Browse and install community wallpapers. See [Using Store](Using-Store). |

- **Settings mode** — entered with the **Settings** button in the top toolbar; the toolbar hides and a back arrow returns you to General mode. The settings pages are listed in [The Settings pages](#the-settings-pages) below.

---

## The top toolbar

The toolbar sits on the **right of the top navigation bar** and is shown only in **General mode** (it hides while you are in Settings). From left to right it contains:

| Control | Action |
|---------|--------|
| **Search box** | Filters Library/Store cards by word match (see below). |
| **Theme toggle** | Two buttons, **Dark** / **Light** (only the relevant one shows). Switches the app between light and dark. See [Theme, Tray & Startup](Theme-Tray-Startup). |
| **Create Wallpaper** (`+`) | Opens the **Create Wallpaper** dialog to make a new wallpaper. See [Create Step By Step](Create-Step-By-Step). |
| **Wallpaper Cycling** | Opens the **Wallpaper Cycling** dialog (slideshow settings). See [Wallpaper Cycling](Wallpaper-Cycling). |
| **Display Preferences** | Opens the multi-monitor layout dialog. See [Multi-Monitor](Multi-Monitor). |
| **Other Options** (`⋮`) | A context menu with **Help** and **About**. |
| **Settings** | Switches the window into Settings mode. |

**About** shows the version and last-update time and links to the release notes for the current version on GitHub.

---

## The search box

The top toolbar's search box accepts up to **20 characters** and is debounced by 500 ms. As you type, it filters the cards on the Library or Store page by word match (and, on the Store, sorts results by how many words match). When statistics/telemetry is enabled, search queries may be sent to the Soferity telemetry endpoint along with the active page and app version; you can disable telemetry under [Settings Other](Settings-Other) / [Privacy & Telemetry](Privacy-Telemetry).

---

## The Settings pages

Entered via the **Settings** button in the top toolbar. Each page groups related options into Fluent "expander" cards. The pages are:

| Page | Covers | Wiki page |
|------|--------|-----------|
| **General** | Language, startup, notify icon & exit-on-close, backdrop & opacity, engine volume, library location | [Settings General](Settings-General) |
| **Personal** | Store server & cache, adult content, delete confirm/corrupt, previews, adaptive layout, sort, pagination | [Settings Personal](Settings-Personal) |
| **Performance** | Auto Close/Pause/Resume rules per condition, thresholds, communication type | [Settings Performance](Settings-Performance) |
| **Wallpaper** | Input mode, screen layout, stretch, loop/shuffle, hardware acceleration, per-type engine selectors | [Settings Wallpaper](Settings-Wallpaper) |
| **System** | Maintenance actions: clear cache/store/library, backup/restore, factory reset | [Settings System](Settings-System) |
| **Other** | Report/statistics data (privacy), Discord, user agent, personal token, update settings, developer mode | [Settings Other](Settings-Other) |

> A **Donate** page exists in code but is disabled and not reachable in current builds, so it is intentionally omitted from this wiki.

For an at-a-glance index of every setting, see [Settings Overview](Settings-Overview) and [Settings All Keys](Settings-All-Keys).

---

## The status bar

Along the bottom, the Portal shows: the app icon, the release name, framework, architecture, version, the current process memory (refreshed every second), a random rotating quote (click to copy to the clipboard), and the copyright line.

---

## The tray icon is the Launcher's

The Portal is just the management window — closing it does not stop your wallpaper or your services. The **system-tray icon and its context menu are owned by the Launcher process** (`Sucrose.Launcher`), which is the true entry point and stays resident. The Portal merely sends Show/Hide signals to the Launcher's tray icon (controlled by the **Notify Icon visibility** setting, `AppVisible`). Whether closing the window minimizes to tray or fully exits is controlled by the **exit-on-close** setting (`AppExit`, default `false`). See [Theme, Tray & Startup](Theme-Tray-Startup) and [Architecture Overview](Architecture-Overview).

---

## See also

- [Quick Start](Quick-Start) — apply your first wallpaper.
- [Managing Library](Managing-Library) — the Library page in depth.
- [Using Store](Using-Store) — the Store page in depth.
- [Settings Overview](Settings-Overview) — how the seven settings pages work.
- [Theme, Tray & Startup](Theme-Tray-Startup) — theming, the tray icon, and startup modes.
- [Architecture Overview](Architecture-Overview) — how the Portal, Launcher, and engines relate.
