# Flashing the firmware

Every board needs the **LSboard** firmware once. After that you change what is connected only in the [[Board configurator]] – no new flashing.

## Steps

1. Connect the board with a USB cable.
2. Tray icon → **Flash LSboard firmware...**
3. **Board:** choose your board type – see [[Supported boards]]. For a cheap Nano clone start with *"old bootloader"*.
4. **Port:** choose the board's COM port. USB ports are listed first; click **Refresh** after plugging the board in.
5. **LSboard.ino:** leave empty – LSapp uses the firmware built into it.
6. Keep **"Use LSapp's own Arduino tools"** ticked. The first time, LSapp downloads them (about 20 MB plus the board package). Arduino IDE is not needed.
7. **Options:** tick only what this board really uses – this keeps the firmware small:
   - OLED displays
   - 7-segment (MAX7219 / TM1637)
   - Motors (servo / stepper)
   - PCF8575 (I2C expander)
8. Pro Micro / Leonardo only:
   - **USB joystick:** number of axes (0–8). Axis 1 = potentiometer 1, axis 2 = potentiometer 2… Optionally **Joystick buttons (1–32)**. With no axes and no buttons the board is not a joystick at all.
   - **Portless USB (HID)** (test version): LSapp talks to the board without a COM port, like many commercial panels.
9. Click **Compile & flash** and wait for *"Done – the firmware is on the board."*

When a new board appears, LSapp announces it (*"New board ... on COMx"*). Click the message to open the [[Board configurator]].

## Good to know

- **Close other programs using the port** (Arduino IDE serial monitor, MobiFlight) before flashing.
- **Joystick axes and the portless mode are chosen when flashing.** Changing them later means flashing again.
- **Pro Micro:** if flashing fails because the port disappears, press RESET twice quickly and click Compile & flash again.
