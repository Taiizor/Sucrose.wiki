# Discord Rich Presence

Sucrose can show a **Discord Rich Presence** status while it runs, telling your Discord friends that you are using the Sucrose Wallpaper Engine — complete with status text, images, and two buttons that link to the project. This page explains what the presence shows, how to enable or disable it, the refresh delay, and the requirement that the Discord desktop client be running. Rich Presence is managed by the **Launcher** process and configured on the [Settings Other](Settings-Other) page.

## Contents

- [What it shows](#what-it-shows)
- [Requirements](#requirements)
- [Enabling and disabling](#enabling-and-disabling)
- [Refresh and delay](#refresh-and-delay)
- [How it works](#how-it-works)
- [Privacy](#privacy)
- [See also](#see-also)

## What it shows

When active, the Rich Presence appears on your Discord profile as "Playing Sucrose Wallpaper Engine" with:

- **Status / state text** and **large/small images**, chosen at random from localized resource strings so the presence looks lively rather than static.
- **Two buttons:**
  - **Browse** — opens the Sucrose GitHub repository.
  - **Download** — opens the Sucrose listing on the Microsoft Store.

![A Discord profile card showing the Sucrose Rich Presence with its state text, images, and the Browse / Download buttons](.images/Discord-Rich-Presence-1.png)

## Requirements

Discord Rich Presence only activates when **all** of the following are true:

1. The **Discord Hook** setting is enabled (it is on by default).
2. The **Discord desktop client is actually running** — either `Discord.exe` or `DiscordPTB.exe` (Discord PTB). The web version does not count.

If the Discord client is closed or the setting is turned off, Sucrose clears the presence and stops refreshing it. The presence is re-established automatically the next time Discord is detected running.

## Enabling and disabling

The controls live on the **Settings → Other** page (area: *Hook*):

| Setting | Control | Key (file) | Default | Range / options |
|---------|---------|-----------|---------|-----------------|
| **Discord Hook** (Rich Presence) | ToggleSwitch | `DiscordConnect` (Hook) | `true` | on / off |
| **Discord refresh** | ToggleSwitch | `DiscordRefreshConnect` (Hook) | `true` | on / off |
| **Discord delay** | NumberBox | `DiscordRefreshDelay` (Hook) | `60` | 60–3600 (seconds) |

To turn Rich Presence off entirely, disable **Discord Hook**. The settings are stored in `Hook.json`.

![Portal Settings Other page showing the Discord Hook, Discord refresh, and Discord delay controls](.images/Discord-Rich-Presence-2.png)

## Refresh and delay

When **Discord refresh** (`DiscordRefreshConnect`) is enabled, Sucrose periodically re-randomizes the presence state text and images so they rotate over time. The **Discord delay** (`DiscordRefreshDelay`) sets that refresh interval:

- **Default:** `60` seconds.
- **Range:** `60`–`3600` seconds (1 minute to 1 hour).

If you find the rotating text distracting, raise the delay (or disable **Discord refresh** to keep a single state for the session).

## How it works

Rich Presence is owned by the **Launcher** process and started during Launcher startup (`Discord.Initialize()`):

- It uses the **DiscordRPC** library (`DiscordRpcClient`) with the Sucrose Discord application id **`1126294965950103612`**.
- A timer ticks **every 5 seconds**. On each tick it checks whether you enabled Discord (`DiscordConnect`) **and** whether `Discord.exe` or `DiscordPTB.exe` is running.
  - If both are true and the client is not yet initialized, it connects and sets the presence.
  - If Discord is gone or the setting is off, it clears the presence and stops the refresh timer.
- A separate optional refresh timer (interval = `DiscordRefreshDelay` seconds) re-randomizes the presence when **Discord refresh** is enabled.

When the Launcher exits, the Discord connection is disposed cleanly.

## Privacy

Discord Rich Presence is **local to your machine and your Discord client** — it does not send data to the Sucrose servers. It is independent of Sucrose's opt-in crash reporting and analytics, which are controlled separately by the **Report Data** and **Statistics Data** switches (see [Privacy and Telemetry](Privacy-Telemetry)). If you do not want any "Playing Sucrose…" status on your Discord profile, simply turn off **Discord Hook**.

## See also

- [Settings Other](Settings-Other)
- [Theme, Tray and Startup](Theme-Tray-Startup)
- [Architecture Overview](Architecture-Overview)
- [Privacy and Telemetry](Privacy-Telemetry)
- [Lifecycle](Lifecycle)
