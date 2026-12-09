# Troubleshooting

## The board is not found

- Check the cable – some USB cables only charge and carry no data.
- Close other programs that may hold the port (Arduino IDE, MobiFlight).
- Nano / Mega clones: install the **CH340** driver if Windows shows an unknown device.

## The board has a COM port but sends nothing

If the board worked before: unplug its USB cable **and** its power supply, wait a few seconds and connect it again. LSapp shows this hint in the board configurator too.

## WeAct RA4M1: no COM port at all

A new WeAct RA4M1 has no Arduino bootloader yet. Install it once from LSapp – see [[Flashing the firmware]] → *New WeAct RA4M1 board*.

"The board does not answer" during **Install bootloader…**: put the board into BOOT mode again (hold BOOT, press RESET, release BOOT) and close other programs that use the port (e.g. Renesas Flash Programmer).

## "UNO R4 Minima DFU" with a yellow warning sign in Device Manager

The USB driver for the upload mode is missing. Flash the board from LSapp and allow the driver installation when Windows asks.

## "No answer to @INFO" / "@CLEAR -> no answer" (Mega 2560 clones)

Fixed in 0.000.7 – update LSapp. LSapp now waits until the clone has really started before sending commands.

## Flashing fails

- Wrong board type: for Nano clones try the other bootloader entry ("old" ↔ "new").
- Pro Micro: press RESET twice quickly, then flash again.
- Keep "Use LSapp's own Arduino tools" ticked.

## "LSapp WASM module not found"

The module is missing from the Community folder, or MSFS was running when it was installed. Install it again (re-run the installer with the WASM task ticked) and restart MSFS. Every LSapp version needs its module version (LSapp 0.000.9: module v7) – the installer of that version brings it. Close MSFS before updating.

## A lamp or button reacts in the wrong aircraft

Check which **aircraft rule** is active (tray menu: *Aircraft*). The rule text must be part of the aircraft's title. See [[Assignments and aircraft rules]].

## Random lamps flash at power-on (74HC595 / DM13A)

Put a 10 kΩ resistor from the OE (EN) line to +5 V, and connect OE to a PWM pin in the 74HC595 element. The lamps then stay dark until LSapp sends the first data.

## Still stuck?

Note the LSapp version and what the board configurator shows ("The board sent: …"), and contact Lupson Simulation.
