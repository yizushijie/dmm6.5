# MCU Sheet 07 — STM32G474RET6 Pin-Level Connectivity, Revision C

## 1. Scope and design status

This document defines the MCU signal allocation and supporting circuits for U701 STM32G474RET6 in LQFP64. GPIO names below are logical port/pin assignments. **Do not treat previously circulated package pin numbers as released**: final LQFP64 pad numbers and alternate-function mapping must be checked against the exact STM32G474xE datasheet/package and the selected KiCad symbol before wiring. This avoids carrying forward an unverified physical-pin map.

This is a pin-level connectivity specification, not yet a symbol-wired KiCad schematic or ERC-approved netlist.

## 2. U701 power, reset and boot

- All VDD pins -> +3V3_D. Place one 100 nF ceramic directly at each VDD/VSS pair; add 4.7 µF local bulk near U701.
- All VSS pins -> DGND. Keep the MCU return current away from the ADC/reference analog return routing.
- VDDA -> +3V3_D through a local ferrite bead or 10 Ω link (choose after noise review); add 100 nF + 1 µF from VDDA to VSSA.
- VSSA -> quiet ground plane connection adjacent to the MCU/analog supply entry; do not create a narrow return bottleneck.
- VREF+ -> VDDA for the internal MCU ADC reference domain unless a separately designed reference is introduced; place local bypass as required by the datasheet. VREF−/VSSA connection per package pinout.
- VBAT -> +3V3_D if no backup battery is used; add a local 100 nF bypass if recommended by the selected datasheet configuration.
- NRST: 10 kΩ pull-up to +3V3_D, 100 nF to DGND, and a momentary reset switch to DGND. Check ST reset timing and debugger requirements before finalizing capacitor value.
- BOOT0: 10 kΩ pull-down to DGND; provide an accessible test pad or jumper option to force system bootloader mode. Do not leave BOOT0 floating.
- Keep SWD accessible even if SWO is not routed.

## 3. ADC interface — ADS1262 U301

| STM32 GPIO | Net | Direction | Connection |
|---|---|---|---|
| PA4 | ADC_CS_N | Output | U301 pin 10 CS |
| PA5 | ADC_SCLK | SPI clock output | U301 pin 11 SCLK |
| PA6 | ADC_MISO | Input | U301 pin 13 DOUT/DRDY |
| PA7 | ADC_MOSI | Output | U301 pin 12 DIN |
| PB0 | ADC_DRDY_N | Input/EXTI | U301 pin 14 DRDY |
| PB1 | ADC_START | Output | U301 pin 9 START |
| PA8 | ADC_RESET_N | Output | U301 pin 20 RESET/PWDN |

Use SPI1: PA5/PA6/PA7 = SPI1_SCK/MISO/MOSI on AF5; PA4 remains GPIO-controlled CS (do not enable hardware NSS). Add defined external reset/start default states so the ADC remains stopped/reset during MCU reset. PB0 must be configured for the observed DRDY active edge and timestamped using a hardware timer. Do not infer ADC output data rate from the 250 ms DRDY cadence alone.

## 4. Relay matrix serial control — Rev C

| STM32 GPIO | Net | Direction | Connection |
|---|---|---|---|
| PB2 | RELAY_DATA | Output | U601 74HC595 SER |
| PB3 | RELAY_SHIFT_CLK | Output | U601–U603 SRCLK |
| PB4 | RELAY_LATCH_CLK | Output | U601–U603 RCLK |
| PC3 | RELAY_MASTER_EN | Output request | Hardware-gated relay output enable |
| PB6 | CURRENT_AMP_EN | Output | U501 INA190 ENABLE |

The three 74HC595 devices are cascaded: U601 Q7S -> U602 SER; U602 Q7S -> U603 SER. Their /OE is held high by hardware pull-up during reset. PC3 is only an enable request; a hardware power-good and invalid-state/one-hot gate must be able to override it and force /OE high.

PB3 may conflict with SWO. If SWO is required, move RELAY_SHIFT_CLK to another verified free GPIO before freezing the MCU symbol and update this table, firmware and schematic together.

Firmware must shift a complete 24-bit command image while outputs are blanked, latch it, check the intended one-hot/mode image, and only then request enable. The 74HC595 does not provide safety interlocking by itself.

## 5. Mode and display control

| STM32 GPIO | Net | Direction | Connection |
|---|---|---|---|
| PC7 | MODE_V | Output/status | DCV mode request/status to interlock logic |
| PB7 | MODE_I | Output/status | DCI mode request/status to interlock logic |
| PB12 | TFT_CS_N | Output | ILI9341 module CS |
| PB13 | TFT_SCLK | SPI clock | ILI9341 SCK |
| PB14 | TFT_MISO | Input | ILI9341 SDO, optional |
| PB15 | TFT_MOSI | Output | ILI9341 SDI |
| PB10 | TFT_DC | Output | ILI9341 D/C |
| PB11 | TFT_RESET_N | Output | ILI9341 RESET |
| PC6 | TFT_BL_EN | Output | Q801 backlight MOSFET gate control |

Use a separate SPI peripheral for TFT if practical, so display transfers do not block ADC SPI timing. If the module does not provide MISO, leave PB14 unconnected and disable readback. Confirm actual TFT module pinout and backlight current before final connector/driver release.

## 6. Calibration EEPROM — U702 24LC256-I/SN

Use 24LC256-I/SN, SOIC-8, on I2C3:

| U702 pin | Signal | Net / connection |
|---:|---|---|
| 1 | A0 | DGND |
| 2 | A1 | DGND |
| 3 | A2 | DGND |
| 4 | VSS | DGND |
| 5 | SDA | I2C3_SDA |
| 6 | SCL | I2C3_SCL |
| 7 | WP | DGND (write enabled); firmware controls write policy |
| 8 | VCC | +3V3_D |

- PC8 (pin 40) -> I2C3_SCL (AF8); PC9 (pin 41) -> I2C3_SDA (AF8).
- R702/R703 = 4.7 kΩ pull-ups from I2C3_SCL/I2C3_SDA to +3V3_D; calculate final values for bus capacitance and selected I2C speed.
- C702 = 100 nF from U702 VCC to DGND.
- With A0=A1=A2=0, 7-bit address is 0x50.
- Use page-aware writes and ACK polling; avoid writing calibration data on every sample.
- Store schema version, serial-independent calibration record ID, per-range gain/offset, CRC and calibration metadata. Keep a safe default/invalid-CRC state and do not silently apply corrupt coefficients.

## 7. Clock network

- HSE: optional 8 MHz crystal between OSC_IN/OSC_OUT (PF0/PF1 on the selected package only after pinout verification). Load capacitors must be calculated from crystal CL and PCB stray capacitance; do not blindly freeze 18 pF.
- LSE: optional 32.768 kHz crystal on PC14/PC15; calculate load capacitors from the chosen crystal CL and parasitics. If RTC accuracy is not required, leave the LSE footprint DNP.
- If using internal HSI/PLL only, leave external oscillator pins per ST recommendations and configure clock tree accordingly.
- Keep crystal traces short, symmetric, guard against fast digital signals, and avoid routing under/near them.

## 8. SWD programming connector J1005

Use a 2×5, 1.27 mm Cortex-style SWD header with the standard keyed pinout:

| J1005 pin | Signal |
|---:|---|
| 1 | +3V3_D (VTref) |
| 2 | SWDIO |
| 3 | DGND |
| 4 | SWCLK |
| 5 | DGND |
| 6 | SWO (optional; conflicts with PB3 relay clock) |
| 7 | Key / NC |
| 8 | NC |
| 9 | DGND |
| 10 | NRST |

PA13 -> SWDIO; PA14 -> SWCLK. If SWO is not needed, leave J1005 pin 6 unconnected; PB3 may be used for relay clock as GPIO. PB3's default debug function is JTDO/TRACESWO. Confirm connector numbering/orientation from the actual footprint.

## 9. Firmware safety and startup state

1. Hardware pull states must keep relay outputs disabled, ADC reset/stopped and current amplifier disabled while MCU pins are high impedance.
2. Configure PC3 low, PB6 low, ADC_RESET_N asserted and ADC_START inactive before enabling peripheral alternate functions.
3. Set 74HC595 /OE disabled; shift and latch an all-zero command image; wait the relay release time.
4. Configure clocks, GPIO, I2C EEPROM, display and ADC SPI.
5. Read calibration EEPROM; verify version, CRC, range count and coefficient sanity. If invalid, enter uncalibrated mode and clearly flag readings.
6. Initialize ADC registers and read back critical configuration. Keep conversion stopped until reference and analog paths settle.
7. Select one valid mode and one range through the relay image; verify hardware interlock status if available.
8. Enable analog front end, close K612 only after the selected path settles, start conversion and discard filter-settling samples.
9. On watchdog, brownout, invalid range or firmware fault, force RELAY_MASTER_EN low and CURRENT_AMP_EN low; hardware must independently disable /OE.

## 10. GPIO allocation summary and unresolved conflicts

| GPIO | Assignment |
|---|---|
| PA4–PA8 | ADS1262 SPI/CS/RESET |
| PB0–PB1 | ADS1262 DRDY/START |
| PB2–PB4 | Relay serial DATA/CLOCK/LATCH |
| PC8–PC9 | EEPROM I2C3 |
| PB10–PB15 | TFT SPI/control |
| PC3 | Relay master enable request |
| PC6 | TFT backlight enable |
| PC7 | MODE_V request/status |
| PB6 | INA190 enable |
| PA13–PA14 | SWD |

The peripheral mappings below use SPI1 (PA5/6/7 AF5), SPI2 (PB13/14/15 AF5), and I2C3 (PC8/PC9 AF8). GPIO CS/control signals are software controlled. PB8-BOOT0 is kept separate from I2C pull-ups.

## 11. Release blockers

1. Physical pad mapping is documented in the Rev C pin map below; verify the selected KiCad symbol's pin numbers against the same ST datasheet before wiring.
2. Confirm the CubeMX-generated SPI1/SPI2/I2C3 AF configuration and DMA mapping.
3. Confirm PB8-BOOT0 option-byte configuration and 10kΩ hardware pulldown; do not place I2C pull-ups on PB8.
4. Confirm PB3/SWO debug conflict and decide whether SWO is required.
5. Add the actual STM32 symbol/footprint, complete power pins, BOOT0, NRST, clock components and connector wiring in KiCad.
6. Confirm EEPROM write-protect policy, address, bus speed and data retention format.
7. Run ERC, inspect generated netlist and verify boot/reset behavior on hardware.



## 12. LQFP64 physical pad map and verified alternate functions (Rev C)

Package: STM32G474RET6, LQFP64, 10 mm × 10 mm. Pin numbers below are package pad numbers from ST DS12288 Rev 6, Figure 7 / Table 12.

| Signal | LQFP64 pad | Assigned net | AF / mode |
|---|---:|---|---|
| PA4 | 18 | ADC_CS_N | GPIO output; SPI1_NSS AF5 intentionally not used |
| PA5 | 19 | ADC_SCLK | SPI1_SCK AF5 |
| PA6 | 20 | ADC_MISO | SPI1_MISO AF5 |
| PA7 | 21 | ADC_MOSI | SPI1_MOSI AF5 |
| PB0 | 24 | ADC_DRDY_N | GPIO input / EXTI0 |
| PB1 | 25 | ADC_START | GPIO output |
| PB2 | 26 | RELAY_DATA | GPIO output |
| PC3 | 11 | RELAY_MASTER_EN | GPIO output request |
| PB3 | 56 | RELAY_SHIFT_CLK | GPIO output; default debug function JTDO/TRACESWO, SWO unavailable |
| PB4 | 57 | RELAY_LATCH_CLK | GPIO output; default debug function JTRST, JTAG disabled when used |
| PB6 | 59 | CURRENT_AMP_EN | GPIO output |
| PB7 | 60 | MODE_I | GPIO output/status |
| PC7 | 39 | MODE_V | GPIO output/status |
| PC8 | 40 | I2C3_SCL | I2C3 AF8 |
| PC9 | 41 | I2C3_SDA | I2C3 AF8 |
| PA8 | 42 | ADC_RESET_N | GPIO output |
| PB10 | 30 | TFT_DC | GPIO output |
| PB11 | 33 | TFT_RESET_N | GPIO output |
| PB12 | 34 | TFT_CS_N | GPIO output; SPI2_NSS AF5 not used |
| PB13 | 35 | TFT_SCLK | SPI2_SCK AF5 |
| PB14 | 36 | TFT_MISO | SPI2_MISO AF5, optional |
| PB15 | 37 | TFT_MOSI | SPI2_MOSI AF5 |
| PC6 | 38 | TFT_BL_EN | GPIO output |
| PA13 | 49 | SWDIO | SWD |
| PA14 | 50 | SWCLK | SWD |
| PB8-BOOT0 | 61 | BOOT0 | 10kΩ pulldown; reserve strap pin; no I2C pull-up |
| PB9 | 62 | Spare | Unassigned / test pad |

### Power, reset and clock pad map

| U701 pad | Pin name | Net |
|---:|---|---|
| 1 | VBAT | +3V3_D if no backup battery |
| 3 | PC14 / OSC32_IN | LSE input, optional |
| 4 | PC15 / OSC32_OUT | LSE output, optional |
| 5 | PF0 / OSC_IN | HSE input, optional |
| 6 | PF1 / OSC_OUT | HSE output, optional |
| 7 | PG10 / NRST | NRST |
| 15, 31, 47, 63 | VSS | DGND |
| 16, 32, 48, 64 | VDD | +3V3_D |
| 27 | VSSA | Quiet analog ground |
| 28 | VREF+ | +3V3_D/VREF+ network per ST reference scheme; local bypass |
| 29 | VDDA | Filtered +3V3_D analog supply |

### I2C/BOOT0 correction

PB8 is physically pad 61 and is named PB8-BOOT0 in the datasheet. The old I2C1 allocation PB8=SCL plus a 4.7kΩ pull-up is withdrawn. The current EEPROM bus is I2C3 on PC8/PC9:
- PC8 pad 40 = I2C3_SCL, AF8.
- PC9 pad 41 = I2C3_SDA, AF8.
- R702/R703 remain 4.7kΩ pull-ups to +3V3_D, now connected to I2C3_SCL/I2C3_SDA.
- PB8 pad 61 has a 10kΩ pulldown and is reserved for BOOT0 strap behavior. Confirm BOOT0 option bytes and startup sampling in firmware.
- PB6 pad 59 and PB7 pad 60 are GPIOs for CURRENT_AMP_EN and MODE_I.

### Peripheral allocation summary

- ADS1262: SPI1, PA5/PA6/PA7 AF5; PA4 GPIO CS.
- TFT: SPI2, PB13/PB14/PB15 AF5; PB12 GPIO CS.
- EEPROM: I2C3, PC8/PC9 AF8.
- Relay shift chain: PB2/PB3/PB4 GPIO.
- PB3/SWO and PB4/JTRST debug functions are sacrificed when those pins are GPIO; SWDIO/SWCLK remain available on PA13/PA14.


## Schematic conversion Rev A reconciliation

- MCU and EEPROM/clock decoupling returns share `GND`; the former `DGND`/`VSSA` names are retained only as functional layout descriptions, not separate electrical nets.
- TFT SPI MCU-side nets are `TFT_SCLK_MCU`, `TFT_MOSI_MCU`, and `TFT_MISO_MCU`, feeding optional R803–R805 series damping resistors.
- SWD connector J1005 is placed only on Sheet 10; the MCU page contains the STM32 pin map without a duplicate connector reference.
