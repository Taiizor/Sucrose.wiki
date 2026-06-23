# Welcome to the Sucrose Wiki

**Sucrose** is a versatile, fully open-source wallpaper engine for Windows. It brings a wide range of interactive wallpapers to life on your desktop — Gif, Video, Web, Url, YouTube, and Application types — with light and dark themes, multi-monitor and all-resolution support, and a built-in Store for discovering community creations.

Sucrose is completely free: no feature is paywalled. You can build media-responsive wallpapers with the **Sucrose Audio API**, surface live system status with the **Sucrose System API**, and turn any website into a wallpaper using the **CefSharp** and **WebView** engines. Create your own wallpapers simply or in detail, then share them with friends or publish them to the **Sucrose Store**. Under the hood, Sucrose optimizes CPU and GPU usage, auto-pauses wallpapers when fullscreen apps or games are running, and includes a power-saving mode for laptops on battery.

[![Sucrose Wallpaper Engine Preview](.images/Preview.png)](https://www.youtube.com/watch?v=skjSyV7cLEI)

## Quick Links

[Installation](Installation) · [Quick-Start](Quick-Start) · [Create-Overview](Create-Overview) · [Architecture-Overview](Architecture-Overview) · [FAQ](FAQ)

## Feature Highlights

- **Six wallpaper types** — Gif, Video, Web (HTML/JS), Url, YouTube, and Application, each backed by one or more render engines.
- **Eight render engines** — MpvPlayer, WebView, CefSharp, Nebula, Vexana, Xavier, Aurora, and VlcPlayer, selectable per wallpaper type.
- **Sucrose Audio API** — drive visuals from a live 128-band WASAPI loopback FFT spectrum plus now-playing metadata.
- **Sucrose System API** — read processor, graphics, memory, network, battery, storage, motherboard, BIOS, and date data inside web wallpapers.
- **Built-in Store** — browse, search, and install community wallpapers directly from the Portal.
- **Multi-monitor & all resolutions** — per-display, span, and per-screen layouts.
- **Performance rules** — auto close, pause, and resume based on fullscreen, lock, battery, sleep, and CPU/GPU/RAM/network conditions.
- **Theming, tray, and startup** — light/dark/system themes, Mica/Acrylic backdrops, and flexible startup modes.
- **Wallpaper cycling** — slideshow rotation by time, random or sequential, with an exclusion list.

## Documentation Directory

This wiki is organized into 11 sections. Start with the one that matches what you want to do.

1. **Getting Started** — Install Sucrose, set it up, and apply your first wallpaper.
   [Installation](Installation) · [Quick-Start](Quick-Start) · [Portal-Interface-Tour](Portal-Interface-Tour)
2. **Wallpaper Types** — The six types and which engine renders each.
   [Wallpaper-Types](Wallpaper-Types) · [Type-Video](Type-Video) · [Type-Web](Type-Web)
3. **Using Sucrose** — Manage your library, customize wallpapers, and tune day-to-day use.
   [Managing-Library](Managing-Library) · [Customizing-Wallpaper](Customizing-Wallpaper) · [Performance-Rules](Performance-Rules)
4. **Settings Reference** — Every Portal setting, page by page, with keys and defaults.
   [Settings-Overview](Settings-Overview) · [Settings-Wallpaper](Settings-Wallpaper) · [Settings-All-Keys](Settings-All-Keys)
5. **Creating Wallpapers** — Author wallpapers, the package format, and the JS APIs.
   [Create-Overview](Create-Overview) · [Create-Package-Format](Create-Package-Format) · [Create-Audio-API](Create-Audio-API)
6. **Engine Reference** — Deep dives on each render engine and a comparison matrix.
   [Engines-Overview](Engines-Overview) · [Engine-MpvPlayer](Engine-MpvPlayer) · [Engine-Comparison](Engine-Comparison)
7. **Automation & Command Line** — The advanced/internal command interface.
   [Command-Reference](Command-Reference) · [Automation-Examples](Automation-Examples)
8. **Architecture & Internals** — How the multi-process app is built.
   [Architecture-Overview](Architecture-Overview) · [IPC](IPC) · [Lifecycle](Lifecycle)
9. **Data, Files & Diagnostics** — Where files live and how to diagnose issues.
   [Data-Locations](Data-Locations) · [Backup-Restore-Reset](Backup-Restore-Reset) · [Logs-Diagnostics](Logs-Diagnostics)
10. **Building & Contributing** — Build from source, conventions, and contributing.
    [Building-From-Source](Building-From-Source) · [Code-Conventions](Code-Conventions) · [Contributing](Contributing)
11. **Help & Support** — FAQ, troubleshooting, and getting help.
    [FAQ](FAQ) · [Troubleshooting-Common](Troubleshooting-Common) · [Getting-Help](Getting-Help)

## Community & Links

- **Issues** — <https://github.com/Taiizor/Sucrose/issues>
- **Discussions** — <https://github.com/Taiizor/Sucrose/discussions>
- **Discord** — <https://discord.gg/nxG977byXb>
- **Store** — <https://github.com/Taiizor/Store>
- **Website** — <https://taiizor.github.io/Sucrose>
