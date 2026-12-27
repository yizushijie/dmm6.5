# Firmware Sequencing Requirements

## Startup safe state

1. Configure RELAY_MASTER_EN, RELAY_DATA, RELAY_SHIFT_CLK, RELAY_LATCH_CLK, CURRENT_AMP_EN and all mode outputs to safe inactive states before enabling peripheral functions.
2. Keep ADS1262 in reset and conversions disabled. Note that K612 is SPDT with NC=DCI and NO=DCV; when de-energized it selects DCI rather than providing an all-open path. Add a separate normally-open series isolation relay if startup/power-down must disconnect both sources.
3. Hold ADS1262 RESET/PWDN in its defined reset state while supplies settle.
4. Hold /OE disabled, latch an all-zero image, and wait the relay release time.
5. Configure reference and analog front-end, wait for settling, then initialize ADS1262 registers.
6. Select one mode and one range; enforce hardware mutual exclusion.
7. Start conversions and discard the specified digital-filter settling samples.

## Mode/range change

- Stop accepting measurement samples.
- Issue ADC STOP or otherwise stop conversions per ADS1262 operating mode.
- Command K612 to transfer to the intended mode. Its SPDT mechanism is break-before-make, so there is a brief open interval, but no sustained all-open state.
- Wait for K612 contact transfer/bounce and all range-relay settling.
- For DCI, require current removed or safely interrupted before changing shunt.
- Set divider, VZERO and gain selection as one atomic range state.
- For the Rev C normally-open non-latching baseline, keep outputs blanked, shift/latch the complete one-hot image, validate it, then enable /OE. Do not apply obsolete SET/RESET pulse logic.
- Verify state if auxiliary contact sensing is implemented.
- Confirm exactly one mode path is selected: K612 NC=DCI when de-energized, NO=DCV when energized. A separate isolation relay is required if firmware needs a sustained open state.
- Reconfigure ADC gain/data rate/filter as required.
- Wait for analog and digital-filter settling; discard initial samples.
- Resume measurement.

## DRDY timing

A measured 250 ms interval between DRDY falling edges means the observed ready-event cadence was 4 Hz. It does not alone identify the ADS1262 programmed output data rate. Record START, DRDY, CS, SCLK, RESET/PWDN and supply/reference rails simultaneously. Read back ADC registers over SPI and log them with each test.

## Data integrity

- Use a monotonically increasing sample sequence number.
- Timestamp DRDY events using a hardware timer.
- Detect missed DRDY events and SPI transfer errors.
- Reject samples during relay switching, overload recovery and ADC filter settling.
- Keep raw ADC codes, selected range, mode, calibration version and status flags with each measurement record.


## Relay driver Rev C update (2026-12-24)

- Relay outputs use three cascaded 74HC595 registers and three preliminary ULN2803A sink arrays; PB2/PB3/PB4 carry DATA/SHIFT_CLK/LATCH_CLK and PC3 requests hardware-gated master enable.
- Firmware blanks outputs (/OE high), shifts/latches the complete 24-bit image, checks one-hot/mode constraints, then requests output enable.
- K601–K608 use SPDT contacts with NC unconnected; K609–K611 and K613–K617 use DPST-NO. K612 is the exception: SPDT BBM with NC=DCI and NO=DCV, so its de-energized state selects DCI. This is not an all-open isolation state. Verify relay MPN coil current, pickup/dropout timing and driver thermal limits.
- DCI range changes require current removal or a rated upstream interrupt element. The present K612 topology has no stable open position; add a series NO isolation relay if an open ADC path is required during transitions.


## MCU / EEPROM / relay-control Rev B update (2026-12-24)

- U701 logical GPIO allocation and startup/reset/clock/SWD requirements are documented in docs/mcu-sheet07-connectivity-revB.md.
- U702 24LC256-I/SN is added for calibration data: A0/A1/A2=DGND, WP=DGND, SDA/SCL=PC9/PC8 (I2C3 AF8) with 4.7k pull-ups, VCC=+3V3_D.
- Startup assumes normally-open non-latching relay baseline: hardware /OE pull-up disables outputs; firmware shifts/latches all-zero and waits for release before enabling any range. Old SET/RESET coil pulse instructions are superseded.
- Verify exact STM32 LQFP64 pad numbers and alternate functions before symbol release; logical GPIO mapping alone is not a verified physical pinout.


## MCU pinout Rev C correction (2026-12-24)

- U701 is STM32G474RET6 LQFP64. Physical pad numbers and AF mappings are recorded in `docs/mcu-sheet07-connectivity-revC.md`.
- PB8 is PB8-BOOT0 (pad 61), so the EEPROM I2C bus is moved to PC8/PC9 using I2C3 AF8. Keep PB8 at its 10kΩ BOOT0 pulldown and do not attach I2C pull-ups.
- PB6 (pad 59)=CURRENT_AMP_EN; PB7 (pad 60)=MODE_I. PC8 (pad 40)=I2C3_SCL; PC9 (pad 41)=I2C3_SDA. Update CubeMX, firmware and KiCad together.
