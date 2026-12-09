# Supported boards

All boards run the same **LSboard** firmware. Pick the board in **Flash LSboard firmware...**:

| Board in LSapp | Chip | Notes |
|---|---|---|
| Arduino Nano (old bootloader – most Chinese clones) | ATmega328P | Try this first for a cheap Nano |
| Arduino Nano (new bootloader) | ATmega328P | Original Nano and newer clones |
| Arduino Uno | ATmega328P | |
| Pro Micro / Leonardo (ATmega32U4, 5V 16 MHz) | ATmega32U4 | Can also be a USB joystick (axes), and supports the portless USB (HID) mode |
| Mega 2560 / Mega 2560 Pro Mini | ATmega2560 | Most pins; clones with a CH340 USB chip are supported |
| Raspberry Pi Pico (RP2040) | RP2040 | |
| Raspberry Pi Pico 2 (RP2350) | RP2350 | |
| WeAct RA4M1 (all pins, P100...) | Renesas RA4M1 | All pins usable, names like on the board (P100, P101…). A new board needs the bootloader once – see [[Flashing the firmware]] |
| Arduino UNO R4 Minima (RA4M1) | Renesas RA4M1 | |

## Limits per board

| Board | Inputs (buttons, switch positions) | Lamps | Chips in one 74HC165 / 74HC595 chain | Encoders |
|---|---|---|---|---|
| Nano, Uno | 64 | 64 | 8 | 8 |
| Pro Micro / Leonardo | 64 | 64 | 8 | 12 |
| Mega 2560, WeAct RA4M1, UNO R4 Minima, Pico, Pico 2 | 256 | 256 | 32 | 16 |

LSapp uses up to 8 potentiometers per board. The larger limits need LSapp 0.000.9 and LSboard firmware v9 or newer (0.000.9 brings v10) – flash the board again after updating.

## Which board should I use?

- **A small panel** (a few buttons and lamps): Nano or Pro Micro.
- **Axes for the simulator's controls** (tiller, throttle, trim wheel): Pro Micro – it can appear in Windows as a joystick.
- **A big panel**: Mega 2560, or a smaller board with shift registers (74HC165 for inputs, 74HC595 for lamps) or multiplexers.

## Drivers

- Nano / Mega clones with a **CH340** USB chip need the CH340 driver (Windows 10/11 usually installs it automatically).
- Pro Micro, Leonardo and Pico need no extra driver.
- **WeAct RA4M1 / UNO R4 Minima:** the first time you flash one, LSapp installs the Arduino USB driver for the upload mode. Windows asks for permission once – click **Yes**.
