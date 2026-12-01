<h1 align="center">
  <img src=".github/readme/banner.png" width="100%" alt="CeriFish">
</h1>

<p align="center">A Windows fishing macro for Blox Fruits, with a dashboard for setup, controls, and session logs.</p>

<p align="center">
  <a href="CHANGELOG.md"><img alt="Version 1.33.2" src="https://img.shields.io/badge/Version-1.33.2-23689E?style=for-the-badge"></a>
  <img alt="Windows" src="https://img.shields.io/badge/Platform-Windows-23689E?style=for-the-badge">
  <a href="https://www.autohotkey.com/"><img alt="AutoHotkey v2" src="https://img.shields.io/badge/AutoHotkey-v2-674BA0?style=for-the-badge"></a>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#preview">Preview</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#controls">Controls</a> ·
  <a href="#troubleshooting">Troubleshooting</a> ·
  <a href="#links">Links</a>
</p>


## Features

- Automates casting, bite detection, and reeling. Perfect Cast and the rod skill are optional.
- Handles Angler quests, bait purchases, fish sales, and treasure chests according to your settings.
- Tracks bait, money, and levels in the dashboard. An optional Discord webhook sends session reports and error alerts.
- Rechecks position after a missed bite and can stop when a session cannot safely continue.

## Preview

<p align="center">
  <img src="images/dashboard-preview.png" width="100%" alt="CeriFish dashboard showing session statistics and setup controls in the Obsidian theme">
</p>

## Quick start

1. Install [AutoHotkey v2](https://www.autohotkey.com/) on Windows and download this repository. Keep `BloxFishing.ahk`, `BloxFishing.html`, `modules/`, and `images/` together.
2. Open Blox Fruits in windowed or borderless fullscreen mode. Equip your rod and turn **Shift Lock** off.
3. Run `BloxFishing.ahk` and accept the Windows administrator prompt.
4. Select the NPC, bait, rod hotbar slot, and resolution profile. Use **Auto**, **1920 × 1080**, **2560 × 1440**, or **1366 × 768** to match the game area.
5. Stand directly in front of the NPC on the edge of the white circle, with **Interact** visible. Keep the camera still.
6. Click **Check setup**, then press **F2** with Roblox focused.

<p align="center">
  <img src="images/anchor-reference.png" width="460" alt="Player standing directly in front of the NPC at the edge of the interaction circle">
</p>

## Controls

| Key | Action |
| --- | --- |
| `F2` | Start or stop |
| `F3` | Pause or resume |
| `F4` | Quit |
| `F8` | Toggle the debug log file |

## Troubleshooting

- If the NPC dialogue reopens during casting, move slightly back. Move closer if position checks fail. Stay in line with the NPC.
- If the camera faces the dock after closing the dialogue, set Roblox **Camera Mode** to **Follow**.
- If CeriFish misses the bite marker or reel bar, check the resolution profile and rerun **Check setup**. Try toggling **Faster bite reaction**.
- If the macro stops, check the **Logs** page and any captures in `errors/`. Include the version, resolution profile, and relevant log lines when reporting a problem.

## Technology

[AutoHotkey v2](https://www.autohotkey.com/) runs the macro and manages Windows input. The dashboard uses HTML, CSS, and JavaScript.

## Links

- [Changelog](CHANGELOG.md)
- [Report an issue](https://github.com/Cerisierr/BloxFruit-FishingMacro/issues)
- [Interactive dashboard demo](https://ceribot.website/html/cerifish.html)

Created with assistance from Claude by Anthropic.
