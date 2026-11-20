# Assignments and aircraft rules

The main window (tray icon → **Open window**) has one tab per board. Each row is one button, lamp, potentiometer, display…

## Aircraft rules

Assignments are kept per aircraft in **aircraft rules**. A rule is a piece of text: when the title of the loaded aircraft **contains** this text (upper/lower case does not matter), the rule is used. The rule `*` matches every aircraft.

- **Aircraft rule:** choose the rule you are editing.
- **New:** create a rule, e.g. `Fenix` or `A320`. LSapp can copy the row names from another rule; the expressions are not copied, because every aircraft uses different variables.
- The tray menu shows the aircraft that is loaded right now.

## The columns

| Column | Meaning |
|---|---|
| Element | The button / lamp / display on the board |
| Name (for me) | Your own description, e.g. "APU MASTER" |
| LVAR / expression | What the row does (for inputs) or shows (for lamps and displays) |
| Value | Live value from the board or the simulator |
| Test | Light a lamp or move an output to check the wiring |
| Sync (click) | For switches: send the switch position to the simulator |
| 🔍 | Find a ready-made preset in HubHop |

## Expressions

LSapp uses the simulator's RPN calculator code – the same kind of expressions as MobiFlight and HubHop. For example a lamp that lights when an LVar equals 1:

```
(L:YOUR_LVAR_NAME) 1 ==
```

The easiest way is the search button, which looks the action up in **HubHop** (the community preset database).

## Tips

- **Find:** filter rows by name or expression.
- **Undo** undoes the last change.
- **Follow presses:** the table scrolls to the button you press on the panel.
- **Potentiometer calibration:** set min/max, invert and dead zone for each axis.
- Right-click a board tab → **Remove board** to delete a board you no longer use.
