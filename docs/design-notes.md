# Precision DMM 6.5 — System Design Notes

## Confirmed requirements

| Item | Target |
|---|---|
| DC voltage ranges | ±200 mV, ±2 V, ±20 V, ±100 V, ±200 V |
| DCV input impedance | 10 MΩ |
| DCV accuracy | 100 ppm target; not yet demonstrated |
| DC current ranges | ±200 µA, ±2 mA, ±20 mA, ±200 mA, ±2 A |
| DCI return | Floating input arrangement; not galvanically isolated |
| Input supply | +12 V DC |
| MCU | STM32G474RET6 |
| ADC | ADS1262IPWR |
| Reference | ADR4525BRZ, 2.5 V |
| Display | 2.4-inch ILI9341 SPI TFT, module pinout to be verified |

## Planned hierarchy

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

## Architecture decisions

- Use a single ADS1262 measurement ADC and a mutually exclusive analog input selector.
- ADC differential input is ADC_IN_P / ADC_IN_N. The selected DCV_OUT or CURRENT_AMP_OUT feeds ADC_IN_P; ADC_IN_N is referenced to VMID_2V5 for bipolar signal encoding.
- AIN0/AIN1 are reserved for the external 2.5 V reference pair.
- The 2.5 V precision reference and 2.5 V signal midpoint are separately buffered nets. Do not short VREF_2V5 and VMID_2V5 together.
- DCV front end uses a high-impedance divider and guarded electrometer buffer. The 1 GΩ network requires careful PCB cleanliness, guarding, humidity control, and leakage validation.
- DCV_LO is referenced to AGND in the current architecture; DCV is therefore not an isolated/floating measurement input.
- DCI uses Kelvin-connected shunts and a current-sense amplifier. The floating return arrangement is not galvanic isolation.
- Relay changes must occur with ADC conversions stopped and, for current ranges, with the measured current removed or safely interrupted.

## DCV divider starting values

The following are theoretical starting values for the divider ratio, not a released precision resistor BOM:

| Range | Kp | RT | RB |
|---|---:|---:|---:|
| ±200 mV | 0.4 | 600 MΩ | 400 MΩ |
| ±2 V | 0.4 | 600 MΩ | 400 MΩ |
| ±20 V | 0.08 | 920 MΩ | 80 MΩ |
| ±100 V | 0.016 | 984 MΩ | 16 MΩ |
| ±200 V | 0.008 | 992 MΩ | 8 MΩ |

The parallel 10.101 MΩ input resistor and the divider's effective input resistance must be included in the final impedance calculation. The resistor chain must be implemented with voltage-rated series elements and verified for voltage coefficient, leakage, temperature coefficient, and power.

## DCI shunt starting values

For 80 mV full-scale shunt drop:

| Range | Nominal shunt | Dissipation at full scale |
|---|---:|---:|
| 200 µA | 400 Ω | 16 µW |
| 2 mA | 40 Ω | 160 µW |
| 20 mA | 4 Ω | 1.6 mW |
| 200 mA | 0.4 Ω | 16 mW |
| 2 A | 0.04 Ω | 160 mW |

Use four-terminal/Kelvin shunts. The 2 A shunt should have substantial power and thermal margin; 1–2 W is the initial mechanical target, subject to thermal and burden-voltage verification.

## Accuracy and calibration

100 ppm is a system target, not a guaranteed result of the present component selection. The ADR4525B initial tolerance, resistor ratio errors, thermal EMFs, relay contact behavior, amplifier offset/drift, ADC noise/linearity, leakage, and calibration uncertainty must all be included. A multi-point calibration procedure and uncertainty budget are mandatory.

## Safety limitations

The ±200 V range is for appropriately protected, low-energy laboratory DC measurements only. It is not a mains input. No CAT rating or compliance claim is made. Protection spacing, creepage/clearance, fuse interrupt rating, resistor voltage ratings, enclosure, and transient behavior require a separate safety review before connection to hazardous circuits.

## Release status

This repository currently contains architecture and planning documentation. The actual KiCad symbol-level schematic, footprints, PCB, and generated PDF are not yet released. Do not fabricate from this document alone.


## System connector reference map (integration audit Rev A)

| Ref | Function |
|---|---|
| J1001 | DCV HI/LO input |
| J1002 | DCI HI/LO input |
| J1003 | +12V DC power input |
| J1004 | Optional USB-C service/data |
| J1005 | Cortex-M SWD programming/debug |
| J801 | TFT display module interface |

These references are global across the project. Do not create duplicate connector symbols on the protection or power pages; those pages must use the same connector reference or hierarchical net labels. Protection-page former J901–J904 interface labels are retired; use J1001 pins 1/2 and J1002 pins 1/2. Any existing power-sheet J101 connector reference, if present in the KiCad draft, must be migrated to J1003 before symbol-level wiring.


## POWER architecture update — Rev B

The power-sheet specification is `docs/power-sheet01-connectivity-revB.md`. The earlier TPS7A20 LDO assignments for +3V3_D and +5V_RELAY are superseded: Rev B uses U103 TPS62162DSGR for +3V3_D and U104 TPS62163DSGR for +5V_RELAY to avoid unnecessary linear-regulator dissipation. U101 TPS54302DDCR generates +6V4_AUX; U102 TPS7A4700RGWT generates low-noise +5V_A. +12V_AFE is derived from +12V_PROT. TPS54302 DDC pin map is GND=1, SW=2, VIN=3, FB=4, EN=5, BOOT=6; EN is internally pulled up and may be left floating for always-on use, but must never be tied directly to +12V. This is a pin-level specification only; the KiCad sheet still requires symbol-level drawing and ERC.


## REFERENCE sheet electrical review (Rev B, 2026-12-24)

- Added `docs/reference-sheet02-connectivity-revB.md` after checking ADR4525BRZ SOIC-8 and OPA388IDR SOIC-8 pin maps against current ADI/TI datasheets. The ADR4525 pin assignment in Rev A was already correct; no pin swap is required.
- ADR4525 input range is 3V–15V; Rev B adds C205=1µF alongside C201=100nF at VIN and retains C202=1µF at VOUT, meeting the datasheet minimum output capacitance.
- U202/U203 remain independent OPA388 followers generating VREF_2V5 and VMID_2V5. ADS1262 external reference uses AIN0/REFP1 and AIN1/REFN1, with C308=100nF across the pair and R203=100kΩ across the reference pins as a fail-safe/low-reference-monitor bias.
- OPA388 stability into the ADC reference bypass network and reference transient loading must be verified on hardware. R202 is an optional output isolation tuning position, not a frozen series value.
- ADR4525B initial error can be ±200ppm; the 100ppm instrument target therefore requires calibration and a complete uncertainty budget. This is still a pin-level specification, not a symbol-wired KiCad sheet or ERC pass.


## Ten-sheet integration audit — Rev B (2026-12-24)

- Cross-page connector, power, reference, ADC, measurement, relay, MCU and display nets are consolidated in `docs/cross-sheet-integration-audit-revB.md`.
- REFERENCE Rev B confirms the ADR4525BRZ SOIC-8 pin map and adds VIN 1µF bypass; ADC Rev C corrects unused analog input biasing and adds the 100kΩ external reference fail-safe resistor.
- The BOM has been reconciled for the ADC/reference passives and K612 relay contact/function description.
- Remaining release blockers include DCV loaded-divider/input-impedance calculation, DCI 100ppm gain architecture, relay part qualification, 2A thermal/fault-current verification, MCU physical pad/AF mapping, TFT module selection, ADC reference/input stability and full protection coordination.
- The KiCad pages are still functional drafts, not symbol-wired schematics. No ERC/DRC, fabrication readiness, or measured 100ppm performance is claimed.


## DCV / DCI and relay sheet revision reconciliation (2026-12-24)

- DCV sheet Rev C explicitly includes the 10kΩ protection string in the terminal input impedance calculation and adjusts the internal 10MΩ branch to 10.0909MΩ nominal. This assumes the protection chain remains 10kΩ and F901 is DNP; final protection changes require recalculation.
- DCI sheet Rev C supersedes Rev B and aligns safe switching behavior with normally-open, single-coil, non-latching relay contacts.
- Relay contact truth table Rev C supersedes the earlier latching relay notes. K612 is a physical SPDT break-before-make relay.


## DISPLAY / PROTECTION / CONNECTORS revision reconciliation (2026-12-24)

- DISPLAY Rev C includes the verified STM32G474RET6 LQFP64 SPI2/control pad map; exact TFT module remains TBD.
- PROTECTION Rev B references the corrected DCV terminal input impedance network, but final fuse/clamp/energy qualification is still open.
- CONNECTORS Rev B includes SWD, optional USB data and TFT MCU pad mapping; mechanical connector selection and USB VBUS sensing remain open.


## Schematic conversion Rev A ground/power naming

The converted KiCad pages use a single electrical `GND` net for analog, digital and power returns, with controlled return-current routing in PCB placement. DCI_LO remains separate/floating relative to GND. The protected +12V rail is named `+12V_AFE`; U103 PG is unused/NC and U104 PG is the relay power-good monitor.
