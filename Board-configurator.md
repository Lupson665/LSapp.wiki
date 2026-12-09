# Board configurator

Here you tell LSapp what is connected to each pin. The setup is saved **on the board itself**, so the board keeps it when you move it to another computer.

Open it from the tray icon → **Board configurator...**, or click the *"New board"* message after flashing.

## Basic workflow

1. Choose the board's **Port** and click **Read board**. LSapp shows the board type, the firmware version and the elements already on the board.
2. **ID:** a short name for the board (A–Z, 0–9, `_`), e.g. `OVERHEAD_LEFT`. LSapp shows each board as its own tab with this name.
3. Add elements with **+ New element** at the end of the list, and choose their pins. Pins that are already used are not offered again.
4. Click **Write to board**.

The order of the elements matters: buttons and lamps are numbered in this order (the first 74HC595 chain = lamps 1–8 per chip, the next chain continues after it).

**Read more…** next to the element list explains each element with wiring tips and pictures.

## Board drawing

On the right, LSapp draws the board as you see it from the top (the side with the chip). Pins are named like on the board.

| Colour | Meaning |
|---|---|
| Green | Pin of the element you are editing |
| Blue | Used by another element (hover for which one) |
| Grey | Free |
| Red | Not available (e.g. D0/D1 on Nano and Mega – USB) |
| Dark square | Power, GND and similar |

**Click a pin** on the drawing to put it into the pin field you used last; the next click fills the next field (Pin A → Pin B).

## Elements

| Element | What it is | Pins / settings |
|---|---|---|
| Button(s) | Push buttons and on/off switches (contact to GND) | One or more pins, e.g. `2 3 4` or `2-10` |
| Rotary switch (resistor ladder) | Multi-position switch on one analog pin | Analog pin, positions (2–12) |
| Rotary encoder | Turn left/right | Pin A, Pin B, steps per click |
| Potentiometer | Knobs, levers, axes | Analog pin |
| 74HC165 chain | 8 inputs per chip | Data (QH / Q7 / SER_OUT), Clock (CP / CLK), Load (PL / SH/LD), chips (1–8; up to 32 on Mega, WeAct RA4M1, UNO R4, Pico) |
| 74HC4067 – 16 buttons | Multiplexer for buttons | S0–S3 (can be shared by several multiplexers), SIG |
| 74HC4067 – 16 potentiometers | Multiplexer for potentiometers | S0–S3, SIG (analog) |
| 74HC4067 – mixed buttons / potentiometers | Buttons and potentiometers on one multiplexer | S0–S3 (can be shared), SIG (analog), roles of C0–C15: B button, P potentiometer, - none (e.g. `BBBBBBBBPPPP----`) |
| 74HC595 chain | 8 lamps per chip | Data (DS / SER / SER_IN), Clock (SHCP / SRCLK / Clock), Latch (STCP / RCLK / L_Clock), OE (/OE: PWM pin for brightness, or –), chips (1–8; up to 32 on Mega, WeAct RA4M1, UNO R4, Pico) |
| DM13A / MBI5026 chain | LS DM13A boards, 16 lamps each | DI, CK, LA, EN (PWM pin or -), boards (1–4; up to 16 on Mega, WeAct RA4M1, UNO R4, Pico) |
| LED on a pin | One lamp | Pin |
| Backlight (PWM) | Panel backlight with dimming | PWM pin |
| OLED display 128x64 (I2C) | Small display for values | Address 0x3C/0x3D, driver SSD1306 (also SSD1315) or SH1106, rotation, unit, TCA9548A channel |
| 7-segment MAX7219 | 8-digit displays (radios, numbers) | DIN, CLK, CS, modules in the chain, digits per module |
| 7-segment TM1637 | 4-digit display | CLK, DIO |
| Servo | Needles and flags (SG90, MG996R…) | Signal pin |
| Stepper 28BYJ-48 + ULN2003 | Small stepper motor | IN1–IN4, optional home sensor |
| Stepper driver STEP/DIR | A4988, DRV8825, TB6600 | STEP, DIR, optional ENABLE and home sensor |
| PCF8575 expander (I2C) | 16 extra pins | Address, role of each pin: button, encoder pin, lamp or none |

**74HC4067 mixed:** no resistors on the button channels – LSboard turns on the pull-up on SIG only while it reads a button channel. Exception: SIG on Nano A6 / A7 (no internal pull-up) – every button channel needs 10–20 kΩ to 5V. Never a resistor on a potentiometer channel. Needs firmware v9.

**DM13A / MBI5026:** LED long leg (anode) to the outer row "+", short leg to the output hole. One LED per output needs no resistor – REXT sets the current, and it is different for the two chips: DM13A ≈ 56 / R[kΩ] mA (3.3 kΩ ≈ 17 mA), MBI5026 ≈ 18.9 / R[kΩ] mA (1.2 kΩ ≈ 16 mA). Power the LEDs from a separate 5 V supply, not from the Arduino 5V, with GND connected. Needs firmware v10.

**Two OLEDs with the same address** (both 0x3C): connect them through a **TCA9548A** I2C multiplexer and give each one its own TCA channel.

**ON-OFF-ON switches and rotary switches with one pin per position** are added as normal buttons. In the main window, Ctrl+click the buttons, then right-click → **Pair as ON-OFF-ON switch** or **Group as rotary switch**.

## Files

- **Save board to file… / Load board from file…** – keep a copy of the board setup (`.lsboard`), or copy it to another board of the same type.
- **Import MobiFlight board (.mfmc)…** – see [[MobiFlight import]].
