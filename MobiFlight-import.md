# MobiFlight import

Already have panels in MobiFlight? LSapp can take over the boards and the names.

## 1. Board layout (.mfmc)

1. Flash the board with LSboard – see [[Flashing the firmware]].
2. In the [[Board configurator]] click **Read board**, then **Import MobiFlight board (.mfmc)…**
3. Choose the `.mfmc` file exported from MobiFlight.
4. LSapp translates shift registers, multiplexers, buttons, encoders, analog inputs, LED modules, servos and steppers into LSboard elements. For each MobiFlight *Output* you choose its role: lamp, backlight, or brightness (OE) of a 74HC595 chain.
5. Click **Write to board**.

Your wiring stays the same.

## 2. Names and expressions (.mfproj)

In the main window use **Import MobiFlight profile (.mfproj)…**. LSapp fills the row names and expressions of the current aircraft rule from your MobiFlight profile. Create the aircraft rule first (**New**).

Preconditions and modifiers from MobiFlight are not carried over.
