# Installation

## Requirements

- Windows 10 or 11 (64-bit)
- Microsoft Flight Simulator 2020 or 2024
- A board with a USB cable – see [[Supported boards]]

## Installing

1. Download `LSapp_Setup_<version>.exe` from [Releases](https://github.com/Lupson665/LSapp/releases).
2. Run it. On the **Select tasks** page keep **"Install the LSapp WASM module into the MSFS Community folder"** ticked.
3. The installer looks for your Community folder (MSFS 2024 / 2020, Microsoft Store or Steam). Check the path it shows – it is usually `...\Packages\Community` or `...\LocalCache\Packages\Community`. Change it if your Community folder is somewhere else.
4. Finish the installer and start LSapp. It appears as an icon in the Windows tray.
5. Restart MSFS if it was running – the simulator only loads new Community packages when it starts.

> **Install folder:** the default is your user folder (`%LOCALAPPDATA%\Programs\LSapp`). Installing into `C:\Program Files` is planned for a later version; until then use the default folder, or LSapp may not be able to save its settings and firmware files.

## The tray icon

Right-click the LSapp icon in the tray:

| Menu item | What it does |
|---|---|
| Open window | Main window with all boards and their assignments |
| Board configurator... | Set up what is connected to a board's pins |
| Flash LSboard firmware... | Put the LSboard firmware on a board |
| Reload configuration | Read the configuration files again |
| Check for updates... | Look for a newer approved version |
| Start with Windows | Start LSapp automatically |
| About LSapp... | Version information |
| Exit | Close LSapp |

The menu also shows the status: connected boards, whether the WASM module was found, and the current aircraft.

## Updates

LSapp checks for updates when it starts and from **Check for updates...**. Your boards and assignments are kept. When an update also changes the WASM module, close MSFS before updating.

## Uninstalling

Use **Uninstall LSapp** in the Start menu (or Windows Settings → Apps). To remove the WASM module too, delete the folder `lupsonsimulation-lsapp-wasm-module` from your Community folder.
