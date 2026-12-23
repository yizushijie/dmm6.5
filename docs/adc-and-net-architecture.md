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
