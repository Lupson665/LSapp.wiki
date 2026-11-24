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

On the first start without any boards, LSapp opens the **Getting started** guide. It walks you through the simulator, connecting a board, flashing the firmware, the board configurator and the assignments, and shows live whether the simulator and your boards are found. You can open it again any time: main window → **Help ▾** → **Getting started…**

## Install folder and your data

- The installer puts LSapp into **`C:\Program Files\LSapp`** (for all users; Windows asks for administrator permission). The installer also offers *"Install for me only"* – LSapp then goes into your user folder.
- Your own data – boards, assignments, settings, the log and the Arduino tools – is kept in **`%LOCALAPPDATA%\Lupson Simulation\LSapp`**, not in the program folder. Updates and uninstalling never touch it.
- Updating from an older version: on the first start LSapp **copies** your files from the old program folder into the new data folder. Nothing is overwritten, and the old files stay where they were.
- Tray menu → **Open data folder** (also in **Help ▾**) opens this folder, e.g. to make a backup.

## The tray icon

Right-click the LSapp icon in the tray:

| Menu item | What it does |
|---|---|
| Open window | Main window with all boards and their assignments |
| Board configurator... | Set up what is connected to a board's pins |
| Flash LSboard firmware... | Put the LSboard firmware on a board |
| Reload configuration | Read the configuration files again |
| Check for updates... | Look for a newer approved version |
| Open data folder | Your boards, assignments, settings and log |
| Start with Windows | Start LSapp automatically |
| About LSapp... | Version information |
| Exit | Close LSapp |

The menu also shows the status: connected boards, whether the WASM module was found, and the current aircraft.

## Help and tips

The main window has a **Help ▾** button:

| Item | What it does |
|---|---|
| Getting started… | The step-by-step guide for a new cockpit |
| LSapp Wiki (online) | Opens this wiki |
| Show tips again | Shows the short tips in the windows again |
| Tips on | Turns the tips on or off |
| What's new | The release notes |
| Open data folder | Your data (see above) |
| About | Version information |

Tips are small yellow boxes that point at a button and say what it does. They stay until you click **Next** or **Skip tips**.

## Updates

LSapp checks for updates when it starts and from **Check for updates...**. Your boards and assignments are kept. When an update also changes the WASM module, close MSFS before updating.

## Uninstalling

Use **Uninstall LSapp** in the Start menu (or Windows Settings → Apps). To remove the WASM module too, delete the folder `lupsonsimulation-lsapp-wasm-module` from your Community folder.
