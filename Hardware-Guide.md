# Computer

# Chassis

# Keyboard

The keyboard is the sole input device for the player to interact with the MspArcade. It is powered by a Pro Micro microcontroller running QMK (Quantum Mechanical Keyboard) firmware, which allows for customizable key mappings and advanced functionality.

## Hardware Layout

All buttons (including the digital joysticks) are wired in a row-and-column matrix configuration. This matrix approach reduces the number of microcontroller pins required while allowing for multiple simultaneous button presses.

<img src="images/Arcade-keyboard-button-matrix.png" width="500" />

## Circuit Schematic

The keyboard circuit is designed with the Pro Micro as the main controller, managing all input signals through the row-column matrix. The schematic below shows the complete wiring configuration:

<img src="images/Arcade-keyboard-schematic.png" width="500" />

## QMK Key Mapping

The QMK firmware implements the following key matrix mapping (row/column):

| Function | Matrix Position | Function | Matrix Position |
|----------|-----------------|----------|-----------------|
| W | 10/6 | Reset | 14/4 |
| A | 16/6 | Quit | 15/4 |
| S | 15/6 | Q | 14/5 |
| D | 14/6 | E | 10/5 |
| I | 10/3 | G | 16/5 |
| J | 16/3 | F | 15/5 |
| K | 15/3 | U | 14/2 |
| L | 14/3 | O | 10/2 |
|  |  | R | 16/2 |
|  |  | P | 15/2 |

<img src="images/Arcade-keyboard-button-matrix-qmk.png" width="500" />

