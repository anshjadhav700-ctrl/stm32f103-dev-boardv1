# STM32F103C8T6 Development Board

A development board based on the STM32F103C8T6 (ARM Cortex-M3), designed in KiCad on a two-layer PCB.

## Features

- STM32F103C8T6 microcontroller
- 16 MHz crystal oscillator
- Micro-USB connector
- Onboard 3.3 V regulator
- Boot mode switch
- SWD programming and debugging header
- UART and I2C interfaces

## Project files

| File | Description |
|---|---|
| `stmdevboard.kicad_pro` | KiCad project file |
| `stmdevboard.kicad_sch` | Schematic |
| `stmdevboard.kicad_pcb` | PCB layout |

## Opening the project

1. Install [KiCad](https://www.kicad.org/).
2. Clone the repository:

   ```bash
   git clone https://github.com/anshjadhav700-ctrl/stm32f103-dev-boardv1.git
   ```

3. Open `stmdevboard.kicad_pro` in KiCad.

## Firmware note

The board uses a 16 MHz crystal, while many STM32F103 examples assume 8 MHz. For a 72 MHz system clock, divide HSE by 2 and set the PLL multiplier to 9. Set the HSE value in your firmware to 16 MHz.

## Status

Version 1 design.
