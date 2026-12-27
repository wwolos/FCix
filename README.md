# FCix

**Flight Controller ix** — a personal/experimental STM32F405-based flight controller designed for Betaflight.

30 × 30 mm form factor · 4-layer PCB

> This is a personal learning / experimental project.  
> It is **not** intended for commercial production or sale.

## Status

| Item              | State                                      |
|-------------------|--------------------------------------------|
| Schematic + PCB   | Complete                                   |
| Gerbers           | Available                                  |
| Boards            | Manufactured, waiting for parts            |
| First power-up    | Pending                                    |
| Betaflight target | Planned                                    |
| Firmware          | Stock Betaflight only                      |

## Features

| Feature              | Details                                      |
|----------------------|----------------------------------------------|
| MCU                  | STM32F405                                    |
| IMU                  | ICM-40609-D                                  |
| OSD                  | AT7456                                       |
| Blackbox             | GD25Q16ESIG - 2 MB                           |
| Input voltage        | 4–6S                                         |
| Motor outputs        | 4                                            |
| ESC connector        | Standard Betaflight 8-pin FC–ESC             |
| Power outputs        | 5 V + 12 V                                   |
| Current sensing      | From ESC (via connector)                     |
| Voltage sensing      | Resistive divider                            |
| Form factor          | 30 × 30 mm                                   |
| PCB                  | 4-layer (3 signal/power + internal GND plane)|

## Connectors

- **ESC** — Standard Betaflight 8-pin FC–ESC connector  
  (VBAT, GND, Current, Telemetry, M1–M4)
- Camera pads
- VTX pads
- Receiver pads
- GPS pads
- USB
- Debug

## Hardware Files

Everything lives under `/hardware`:

- KiCad project (`.kicad_pro`, `.kicad_sch`, `.kicad_pcb`)
- Hierarchical schematic sheets
- Gerbers (ready for manufacture)
- STM32CubeMX `.ioc` file

### Coming soon
- Full BOM
- 3D renders
- Photos (once assembled)

## License / Usage

Personal experimental design.

**You may** look at the design and build one for yourself.  
**You may not** sell boards, kits, or use the design commercially.

All rights reserved.

## Notes

- This was never meant to be a production flight controller.
- When the first board is powered up there may still be small fixes.

---

*Built for fun and learning.*
