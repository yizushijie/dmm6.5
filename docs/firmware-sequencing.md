# Firmware Sequencing Requirements

## Startup safe state

1. Configure RELAY_MASTER_EN, RELAY_SET_CMD, RELAY_RESET_CMD, CURRENT_AMP_EN and all mode outputs to safe inactive states before enabling peripheral functions.
2. Keep the analog measurement path open.
3. Hold ADS1262 RESET/PWDN in its defined reset state while supplies settle.
4. Initialize relay state to known all-open state; do not assume latching relays power up in a known contact state.
5. Configure reference and analog front-end, wait for settling, then initialize ADS1262 registers.
6. Select one mode and one range; enforce hardware mutual exclusion.
7. Start conversions and discard the specified digital-filter settling samples.

## Mode/range change

- Stop accepting measurement samples.
- Issue ADC STOP or otherwise stop conversions per ADS1262 operating mode.
- Open the ADC measurement selector.
- Wait for relay release and contact settling.
- For DCI, require current removed or safely interrupted before changing shunt.
- Set divider, VZERO and gain selection as one atomic range state.
- Pulse latching relay SET/RESET coils according to the exact relay datasheet; never energize both coils simultaneously.
- Verify state if auxiliary contact sensing is implemented.
- Close exactly one ADC mux path.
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
