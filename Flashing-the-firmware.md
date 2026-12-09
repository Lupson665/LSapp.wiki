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

- **LSapp 0.000.9 comes with LSboard firmware v10.** Boards with older firmware keep working. Flash them again to get 256 buttons / lamps (Mega, WeAct RA4M1, UNO R4, Pico), encoders read in the background, the mixed 74HC4067 (v9+) and the DM13A / MBI5026 element (v10).
- **Close other programs using the port** (Arduino IDE serial monitor, MobiFlight) before flashing.
- **Joystick axes and the portless mode are chosen when flashing.** Changing them later means flashing again.
- **Pro Micro:** if flashing fails because the port disappears, press RESET twice quickly and click Compile & flash again.

## WeAct RA4M1 and UNO R4 Minima

- **Port:** not needed. LSapp finds a running RA4M1 board by itself and flashes it over USB.
- **Driver:** the first time, LSapp installs the Arduino USB driver for the upload mode. Windows asks for permission – click **Yes**.
- If the board is not found: press **RESET twice quickly** (the board waits for the upload) and click **Compile & flash** again.

### New WeAct RA4M1 board: install the bootloader first (once)

A new WeAct RA4M1 comes **without the Arduino bootloader** – when you plug it in, Windows shows no COM port. LSapp installs the bootloader itself; no other program is needed.

1. Connect the board with a USB cable.
2. **Board:** *WeAct RA4M1 (all pins, P100...)*. Click **Install bootloader…** (next to Compile & flash).
3. On the board: **hold BOOT, press and release RESET, release BOOT.** Click **OK**.
4. LSapp waits up to 60 seconds for the board, then erases, writes and checks the bootloader (a few seconds).
5. When it says *"Bootloader installed"*, press **RESET** on the board. Windows now shows it as *"UNO R4 Minima DFU"*.
6. Click **Compile & flash** to put LSboard on it.

Do this only once per board – or again if a board stops accepting firmware. It erases the program on the board; the board setup has to be written again in the [[Board configurator]].
