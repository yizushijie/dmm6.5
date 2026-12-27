# DISPLAY Sheet 08 — Pin-Level Connectivity Rev C

Date: 2026-12-24

## 1. Scope and module assumption

U801 is a 2.4-inch, 240×320 SPI TFT module using an ILI9341-compatible controller. The actual module/vendor is not frozen. This document defines the controller-side signal architecture and a provisional 2×5 connector; it is not a released module footprint or verified module pinout.

**Before PCB release:** obtain the exact module datasheet and verify logic supply, module input supply, SPI voltage tolerance, backlight circuit, connector pin order, and LED current. Some modules include a regulator and/or LED resistor; others expose bare panel rails. Do not infer these from the ILI9341 controller name.

## 2. MCU logical interface

| MCU logical GPIO | Net | Function |
|---|---|---|
| PB12 | TFT_CS_N | SPI chip select, active low |
| PB13 | TFT_SCLK | SPI clock |
| PB14 | TFT_MISO | SPI data out from display; optional if readback unused |
| PB15 | TFT_MOSI | SPI data into display |
| PB10 | TFT_DC | 0=command, 1=data |
| PB11 | TFT_RESET_N | Hardware reset, active low |
| PC6 | TFT_BL_EN | Backlight enable control |

STM32G474RET6 LQFP64 pad/AF mapping is verified against ST DS12288 Rev 6: PB12 pad34 (GPIO CS), PB13 pad35 (SPI2_SCK AF5), PB14 pad36 (SPI2_MISO AF5), PB15 pad37 (SPI2_MOSI AF5), PB10 pad30 (GPIO D/C), PB11 pad33 (GPIO RESET), PC6 pad38 (GPIO backlight enable).

## 3. Provisional connector J801

Proposed 2×5 connector only; pin numbering must be reconciled with the chosen module.

| Pin | Signal | Connection |
|---:|---|---|
| 1 | +3V3_D | Module logic supply only if module datasheet permits 3.3V input |
| 2 | DGND | Logic ground |
| 3 | TFT_SCLK | PB13 |
| 4 | TFT_MOSI | PB15 |
| 5 | TFT_MISO | PB14, optional |
| 6 | TFT_CS_N | PB12 |
| 7 | TFT_DC | PB10 |
| 8 | TFT_RESET_N | PB11 |
| 9 | TFT_LED_SUPPLY | Backlight supply, exact voltage TBD |
| 10 | TFT_BL_EN | PC6 / backlight switch control |

If the module has a separate LED anode/cathode pair rather than a logic-level enable input, J801 pins 9/10 must be redefined to match the module. Never connect a bare LED string directly to a GPIO.

## 4. Backlight switch option

For a module whose LED cathode is exposed and whose LED current-limiting arrangement is known, Q801 may be an AO3400A N-channel low-side switch:

- Q801 source -> DGND.
- Q801 drain -> TFT_LED_K.
- Q801 gate -> TFT_BL_EN through R801=100Ω.
- R802=100kΩ from gate to DGND, ensuring off during reset.
- LED anode/supply -> the module-specified backlight supply through the module's specified current limiter/driver.

This is conditional, not a universal connection. If the module already includes a backlight driver with an enable pin, drive that enable according to its datasheet and omit the low-side MOSFET. If it has a resistor but no driver, verify current and thermal dissipation. If it is a bare LED, design a constant-current driver rather than assuming a resistor value.

## 5. Decoupling and signal integrity

- C801=100nF and C802=1uF near J801/module supply pins; add bulk capacitance if required by the module.
- Optional SPI series footprints R803–R805=22Ω on SCLK/MOSI/CS, placed near the MCU; initially DNP and fit only if edge ringing/EMI requires them.
- Keep SPI traces short and reference them to a continuous ground plane.
- Route backlight supply and return so their pulsed current does not pass through the reference, ADC input, or high-impedance DCV region.
- Do not split the ground plane into isolated islands; control current return paths by placement and routing.

## 6. Firmware and scheduling

- TFT reset remains asserted until the 3.3V logic rail is stable; release reset and run the controller initialization sequence from the exact module/controller datasheet.
- Keep TFT_BL_EN low at boot; enable backlight only after successful display initialization.
- Use a display update queue and DMA where supported. Display refresh is lower priority than ADS1262 DRDY servicing and conversion data capture.
- Avoid long blocking SPI transfers in the ADC sampling critical section. If ADC and TFT share a hardware SPI peripheral, use a bus lock and bounded transfer chunks; preferably confirm independent peripheral routing.
- MISO may be omitted from the connector if the firmware never reads display registers or GRAM.

## 7. BOM additions

| Reference | Value / MPN | Qty | Description | Status |
|---|---|---:|---|---|
| U801 | ILI9341-compatible 2.4in TFT module | 1 | 240×320 SPI display | Exact module TBD |
| J801 | 2×5, 2.54mm or module-matched connector | 1 | Provisional display interface | Footprint/pitch TBD |
| Q801 | AO3400A | 1 | Conditional low-side backlight switch | Use only for exposed LED cathode |
| R801 | 100Ω | 1 | MOSFET gate series resistor | Preliminary |
| R802 | 100kΩ | 1 | MOSFET gate pull-down | Preliminary |
| R803–R805 | 22Ω | 3 | Optional SPI damping footprints | DNP initial |
| C801 | 100nF | 1 | Display logic local bypass | Required |
| C802 | 1uF | 1 | Display logic local bulk | Preliminary |

## 8. Open items / release gate

1. Select the exact TFT module and obtain its datasheet.
2. Confirm module supply input voltage and whether it contains a regulator/level shifters.
3. Confirm backlight topology, current, and built-in current limiting; select or omit Q801 accordingly.
4. Verify connector pitch, pin numbering, and physical orientation against the module.
5. The MCU package pads and SPI2 alternate functions are verified in Rev C; still verify the selected TFT module connector pinout and electrical levels.
6. Confirm TFT and ADC bus scheduling under worst-case display refresh.
7. Add actual symbols and wires in KiCad, then run ERC and inspect the exported netlist.

This document is a pin-level design specification, not a symbol-wired KiCad schematic or ERC-approved release.


## Rev C MCU package reconciliation (2026-12-24)

| Net | STM32G474RET6 LQFP64 pad | Function |
|---|---:|---|
| TFT_CS_N | PB12 / 34 | GPIO output |
| TFT_SCLK | PB13 / 35 | SPI2_SCK AF5 |
| TFT_MISO | PB14 / 36 | SPI2_MISO AF5, optional |
| TFT_MOSI | PB15 / 37 | SPI2_MOSI AF5 |
| TFT_DC | PB10 / 30 | GPIO output |
| TFT_RESET_N | PB11 / 33 | GPIO output |
| TFT_BL_EN | PC6 / 38 | GPIO output |

The MCU-side mapping is now checked against ST DS12288 Rev 6. The exact TFT module is still not selected; connector pin order, supply voltage, backlight current and any on-module level shifter/driver remain release gates.


## Schematic conversion Rev A reconciliation

- Optional DNP series damping resistors R803–R805 connect MCU-side TFT SPI nets to the module-side `TFT_SCLK`, `TFT_MOSI`, and `TFT_MISO` nets.
- Display supply return uses common `GND`; Q801 remains DNP until the selected TFT module backlight topology is confirmed.
