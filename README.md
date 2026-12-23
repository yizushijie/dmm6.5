# Precision DMM 6.5

KiCad hardware design project for a six-and-a-half-digit DC voltage and DC current meter.

## Target specifications

- DC voltage ranges: ±200 mV, ±2 V, ±20 V, ±100 V, ±200 V
- DC voltage input impedance target: 10 MΩ
- DC voltage accuracy target: 100 ppm (requires calibration and verification)
- DC current ranges: ±200 µA, ±2 mA, ±20 mA, ±200 mA, ±2 A
- DC current input arrangement: floating return; not galvanically isolated in the current design
- Supply: single +12 V DC input
- MCU: STM32G474RET6
- ADC: ADS1262
- Voltage reference: ADR4525BRZ, 2.5 V

## Planned schematic sheets

1. POWER
2. REFERENCE
3. ADC
4. DCV_INPUT
5. DCI_INPUT
6. RANGE_SWITCH
7. MCU
8. DISPLAY
9. PROTECTION
10. CONNECTORS

## Validation status and safety

The 100 ppm accuracy target is not yet verified. The ±200 V range is intended only for suitably protected, low-energy laboratory DC measurements. It is not intended for mains measurement, and no CAT safety rating is claimed.

The relay matrix, ADC channel selection, high-impedance leakage behavior, protection coordination, and complete ERC/DRC checks must be validated before fabrication.
