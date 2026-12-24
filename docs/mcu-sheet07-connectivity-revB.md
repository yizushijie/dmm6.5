# MCU Sheet 07 — STM32G474RET6 Pin-Level Connectivity, Revision B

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

Use one SPI peripheral with hardware NSS disabled if PA4 is GPIO-controlled CS. Confirm the selected SPI instance and alternate-function table for PA5/PA6/PA7 in the exact datasheet. Add defined external reset/start default states so the ADC remains stopped/reset during MCU reset. PB0 must be configured for the observed DRDY active edge and timestamped using a hardware timer. Do not infer ADC output data rate from the 250 ms DRDY cadence alone.

## 4. Relay matrix serial control — Rev C

| STM32 GPIO | Net | Direction | Connection |
|---|---|---|---|
| PB2 | RELAY_DATA | Output | U601 74HC595 SER |
| PB3 | RELAY_SHIFT_CLK | Output | U601–U603 SRCLK |
| PB4 | RELAY_LATCH_CLK | Output | U601–U603 RCLK |
| PC3 | RELAY_MASTER_EN | Output request | Hardware-gated relay output enable |
| PC9 | CURRENT_AMP_EN | Output | U501 INA190 ENABLE |

The three 74HC595 devices are cascaded: U601 Q7S -> U602 SER; U602 Q7S -> U603 SER. Their /OE is held high by hardware pull-up during reset. PC3 is only an enable request; a hardware power-good and invalid-state/one-hot gate must be able to override it and force /OE high.

PB3 may conflict with SWO. If SWO is required, move RELAY_SHIFT_CLK to another verified free GPIO before freezing the MCU symbol and update this table, firmware and schematic together.

Firmware must shift a complete 24-bit command image while outputs are blanked, latch it, check the intended one-hot/mode image, and only then request enable. The 74HC595 does not provide safety interlocking by itself.

## 5. Mode and display control

| STM32 GPIO | Net | Direction | Connection |
|---|---|---|---|
| PC7 | MODE_V | Output/status | DCV mode request/status to interlock logic |
| PC8 | MODE_I | Output/status | DCI mode request/status to interlock logic |
| PB12 | TFT_CS_N | Output | ILI9341 module CS |
| PB13 | TFT_SCLK | SPI clock | ILI9341 SCK |
| PB14 | TFT_MISO | Input | ILI9341 SDO, optional |
| PB15 | TFT_MOSI | Output | ILI9341 SDI |
| PB10 | TFT_DC | Output | ILI9341 D/C |
| PB11 | TFT_RESET_N | Output | ILI9341 RESET |
| PC6 | TFT_BL_EN | Output | Q801 backlight MOSFET gate control |

Use a separate SPI peripheral for TFT if practical, so display transfers do not block ADC SPI timing. If the module does not provide MISO, leave PB14 unconnected and disable readback. Confirm actual TFT module pinout and backlight current before final connector/driver release.

## 6. Calibration EEPROM — U702 24LC256-I/SN

Use 24LC256-I/SN, SOIC-8, on I2C1:

| U702 pin | Signal | Net / connection |
|---:|---|---|
| 1 | A0 | DGND |
| 2 | A1 | DGND |
| 3 | A2 | DGND |
| 4 | VSS | DGND |
| 5 | SDA | I2C_SDA |
| 6 | SCL | I2C_SCL |
| 7 | WP | DGND (write enabled); firmware controls write policy |
| 8 | VCC | +3V3_D |

- PB8 -> I2C_SCL; PB9 -> I2C_SDA, subject to exact AF verification.
- R702/R703 = 4.7 kΩ pull-ups from SCL/SDA to +3V3_D; calculate final values for bus capacitance and selected I2C speed.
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

PA13 -> SWDIO; PA14 -> SWCLK. If SWO is not needed, leave J1005 pin 6 unconnected and PB3 may be used for relay clock subject to alternate-function and debug configuration checks. Confirm connector numbering/orientation from the actual footprint.

## 9. Firmware safety and startup state

1. Hardware pull states must keep relay outputs disabled, ADC reset/stopped and current amplifier disabled while MCU pins are high impedance.
2. Configure PC3 low, PC9 low, ADC_RESET_N asserted and ADC_START inactive before enabling peripheral alternate functions.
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
| PB8–PB9 | EEPROM I2C |
| PB10–PB15 | TFT SPI/control |
| PC3 | Relay master enable request |
| PC6 | TFT backlight enable |
| PC7–PC8 | Mode request/status |
| PC9 | INA190 enable |
| PA13–PA14 | SWD |

This is a logical allocation, not a guarantee that every chosen SPI/I2C signal maps to a single convenient peripheral instance. Before schematic symbol release, check the STM32G474RET6 datasheet pin table and alternate-function matrix, boot/debug pin behavior, package pin count, and CubeMX configuration. Resolve any peripheral-instance conflicts before PCB routing.

## 11. Release blockers

1. Verify every U701 supply/ground/VDDA/VSSA/VREF+/VBAT pin number and all GPIO package pad numbers against the exact STM32G474RET6 LQFP64 datasheet.
2. Confirm PA4–PA8 SPI1 and PB12–PB15 SPI2 mapping/AF in the selected silicon and package; change allocation if required.
3. Confirm PB8/PB9 I2C1 AF mapping and PB0 EXTI capability.
4. Confirm PB3/SWO debug conflict and decide whether SWO is required.
5. Add the actual STM32 symbol/footprint, complete power pins, BOOT0, NRST, clock components and connector wiring in KiCad.
6. Confirm EEPROM write-protect policy, address, bus speed and data retention format.
7. Run ERC, inspect generated netlist and verify boot/reset behavior on hardware.

