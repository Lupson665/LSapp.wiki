# LSapp Wiki

**LSapp** is free home cockpit software for Microsoft Flight Simulator, made by **Lupson Simulation™**.

It connects your own cockpit boards (Arduino and similar) to the simulator: buttons, switches, rotary switches, encoders, potentiometers, lamps, backlight, OLED and 7-segment displays, servos and stepper motors. Every board runs the same firmware, **LSboard**, and you set up what is connected to which pin in LSapp – no programming needed.

## How it works

```
Your board (LSboard firmware) ──USB── LSapp (Windows) ──── LSapp WASM module ──── MSFS
```

1. **LSapp** runs in the Windows tray. It finds your boards on USB and talks to the simulator.
2. The **LSapp WASM module** sits in the MSFS Community folder and reads/writes the aircraft's variables (LVars, events).
3. Each board gets the **LSboard** firmware, flashed from LSapp with one click.
4. In the **Board configurator** you tell LSapp what is connected to each pin.
5. In the main window you give every button and lamp an action or an expression – separately for every aircraft.

## Start here

New to LSapp? After installing, the **Getting started** guide in LSapp (Help ▾ → Getting started…) leads you through the first board step by step.

1. [[Installation]]
2. [[Supported boards]]
3. [[Flashing the firmware]]
4. [[Board configurator]]
5. [[Assignments and aircraft rules]]

Something not working? See [[Troubleshooting]].

## Download

Installers: [Releases](https://github.com/Lupson665/LSapp/releases). LSapp updates itself from this repository – only versions approved by the author are offered.

LSapp is free to use, but it is not open source.
