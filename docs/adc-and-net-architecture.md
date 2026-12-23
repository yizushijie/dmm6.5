# ADC and Cross-Sheet Net Architecture

## ADS1262 allocation

- AIN0: VREF_2V5
- AIN1: AGND_REF
- AIN6: ADC_IN_P
- AIN7: ADC_IN_N
- AVDD: +5V_A
- AVSS: AGND
- DVDD: +3V3_D
- DGND: DGND
- BYPASS: 1 µF local capacitor to DGND, per datasheet guidance
- CAPP/CAPN: local charge-pump capacitor per datasheet reference design
- START, RESET/PWDN, CS, SCLK, DIN, DOUT/DRDY and DRDY connect to MCU GPIO/SPI

## Required mutually-exclusive measurement mux

The DCV and DCI amplifier outputs must never be tied directly together.

Recommended logical topology:

- DCV_OUT -> K_ADC_V (normally-open measurement path) -> ADC_IN_P
- CURRENT_AMP_OUT -> K_ADC_I (normally-open measurement path) -> ADC_IN_P
- ADC_IN_N <- VMID_2V5
- Hardware interlock ensures K_ADC_V and K_ADC_I cannot be closed simultaneously.
- Firmware also enforces MODE_V and MODE_I mutual exclusion, but firmware alone is not the safety interlock.

The physical relay/pole implementation must be selected after checking contact resistance, thermal EMF, leakage, signal range, and break-before-make behavior. A low-leakage signal relay or suitable analog switch may be evaluated; the final choice is not yet frozen.

## Reference separation

- ADR4525BRZ generates REF_RAW / VREF_2V5.
- A dedicated precision buffer drives VREF_2V5 to ADS1262 AIN0.
- A separate buffer drives VMID_2V5 for bipolar signal biasing.
- VREF_2V5 and VMID_2V5 are distinct buffered nets; they must not be shorted.

## Timing validation

A measured DRDY falling-edge interval of 250 ms corresponds to 4 ready events per second at the observed pin. This observation alone does not establish the ADC internal data-rate configuration. Capture START, DRDY, CS, SCLK and RESET/PWDN together and verify register configuration before finalizing firmware timing.

## Required checks before release

1. Confirm ADS1262 package pin numbers against the exact current datasheet revision.
2. Confirm analog input common-mode range and PGA configuration for every mode.
3. Confirm reference input routing and reference buffer stability.
4. Verify no simultaneous DCV/DCI mux closure in hardware.
5. Generate and inspect the KiCad netlist to ensure the selected channel topology is correct.


## Verified package pin assignment addendum (TI ADS1262 SBAS661C)

The TSSOP-28 package pins are verified as follows:

| Pin | Signal | Pin | Signal |
|---:|---|---:|---|
| 1 | AIN8 | 28 | AIN7 |
| 2 | AIN9 | 27 | AIN6 |
| 3 | AINCOM | 26 | AIN5 |
| 4 | CAPP | 25 | AIN4 |
| 5 | CAPN | 24 | AIN3 |
| 6 | AVDD | 23 | AIN2 |
| 7 | AVSS | 22 | AIN1 |
| 8 | REFOUT | 21 | AIN0 |
| 9 | START | 20 | RESET/PWDN |
| 10 | CS | 19 | DVDD |
| 11 | SCLK | 18 | DGND |
| 12 | DIN | 17 | BYPASS |
| 13 | DOUT/DRDY | 16 | XTAL2 |
| 14 | DRDY | 15 | XTAL1/CLKIN |

Important clarification: REFOUT (pin 8) is the buffered output of the ADC's internal 2.5 V reference. It is not the external reference input. The external reference pair in this design is AIN0 (pin 21, REFP1) and AIN1 (pin 22, REFN1). Select REFP1/REFN1 in REFMUX. Place 100 nF across AIN0/AIN1. If the internal reference is disabled and unused, REFOUT does not need the internal-reference 1 µF bypass capacitor. CAPP-CAPN requires 4.7 nF C0G; BYPASS requires 1 µF to DGND.

For the internal oscillator configuration, connect XTAL1/CLKIN (pin 15) to DGND and leave XTAL2 (pin 16) unconnected. If a crystal or external clock is selected, change both hardware and firmware configuration per the datasheet.

MCU SPI/control assignment currently proposed: PA4=CS, PA5=SCLK, PA6=MISO from DOUT/DRDY pin 13, PA7=MOSI to DIN pin 12, PB0=DRDY pin 14, PB1=START pin 9, PA8=RESET/PWDN pin 20.

The complete pin-to-net schedule is tracked in `docs/pin-level-netlist-revA.md`. Do not route AIN0/AIN1 as ordinary signal inputs while they are selected as the ADC reference.
