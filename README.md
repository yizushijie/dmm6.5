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


## Current repository status (2026-12-23)

- Added a KiCad project file and a ten-sheet top-level hierarchy with per-sheet functional design-block notes.
- Added relay-matrix, accuracy/calibration, firmware sequencing, and hardware release-checklist documents.
- IMPORTANT: the ten KiCad schematic pages are annotated functional block drafts, not yet pin-level electrical schematics. They contain no released component-symbol wiring and have not passed KiCad ERC.
- A production PCB and schematic-derived PDF have not yet been generated. The PDF must be exported from the validated schematic using KiCad CLI.


## Additional engineering work committed

- `docs/pin-level-netlist-revA.md`: ADS1262 TSSOP-28 pin schedule, ADA4530-1 and INA190 package pin mapping, MCU logical nets.
- `docs/dcv-resistor-network-design.md`: 1 GΩ selectable-tap divider string and 10 MΩ input impedance calculation.
- `docs/dci-shunt-input-design.md`: five shunt values, INA190 connections, burden and common-mode limitations.
- `docs/relay-contact-truth-table-revB.md`: revised K601–K617 relay functional allocation and one-hot mode/range table.
- BOM updated for U403 VZERO buffer and relay functions.

## Reference sheet electrical review (Rev A)

- Added `docs/reference-sheet02-connectivity-revA.md` with ADR4525BRZ and both OPA388IDR SOIC-8 pin-by-pin connections, reference/midpoint net separation, decoupling and layout notes.
- U202 and U203 are separate unity-gain buffers driven from REF_RAW; VREF_2V5 and VMID_2V5 remain separate output nets despite equal nominal voltage.
- The design remains a pin-level connectivity specification, not a symbol-wired KiCad sheet or ERC-approved release.

## DCV sheet electrical review (Rev B)

- Added docs/dcv-sheet04-connectivity-revB.md with the fixed 1GΩ divider string, nominal 10MΩ input impedance network, K601–K608 tap/zero selection, U401 ADA4530-1, U402/U403 AD8628 pin maps, gain resistors and K612 ADC routing.
- Verified ADA4530-1 pin 3 IC handling and input common-mode range against ADI Rev D. The +12V_AFE design provides a 0–10.5V specified input range, covering the planned 0.70–4.08V tap nodes.
- Protection series impedance must be included in the final 10MΩ input-impedance calculation; final high-voltage protection parts and relay MPNs remain open.
- This remains a pin-level design specification; the KiCad sheet is not yet symbol-wired or ERC-approved.

## Critical design constraints

- DCI input is not galvanically isolated. INA190 common-mode must remain within its specified −0.2 V to +40 V range relative to AGND.
- K601–K604 require very high insulation resistance and very low leakage; exact reed relay MPNs remain open.
- K613–K617 current-path relay parts are not frozen. A 2 A nominal contact rating is not accepted without continuous-current and fault-current derating.
- The relay truth table is functionally allocated but has not yet been converted into verified pin-level coil/contact wiring.
- The KiCad schematic sheets remain annotated architecture drafts; no pin-level component symbols/wires, ERC-approved netlist, PCB or PDF are released yet.


## DCI sheet electrical review (Rev B, 2026-12-24)

- Added `docs/dci-sheet05-connectivity-revB.md` with INA190A1IDDFR pin-level wiring, five selectable shunt branches, Kelvin routing, output filtering, K613–K617 functional contact requirements and safe range-change sequence.
- The nominal shunts are 400Ω, 40Ω, 4Ω, 0.4Ω and 0.04Ω, each producing 80mV at its range full scale. The 2A shunt and relay require thermal, continuous-current and fault-current qualification.
- Corrected the BOM so K613–K617 are not incorrectly frozen to a 2A-rated relay part. Exact relay and shunt MPNs remain TBD.
- DCI floating-return is not galvanic isolation. INA190 common-mode must remain within −0.2V to +40V relative to AGND.
- This remains a pin-level connectivity specification; the KiCad DCI page is not yet symbol-wired or ERC-approved.


## RANGE_SWITCH sheet electrical review (Rev C, 2026-12-24)

- Added docs/range-switch-sheet06-connectivity-revC.md defining 17 relay command channels, three cascaded 74HC595 output registers, preliminary ULN2803A coil sink drivers, relay-rail return routing, hardware output disable, one-hot interlock requirements and switching sequences.
- The driver baseline changes to normally-open, single-coil, non-latching relays so loss of coil power opens contacts. This supersedes earlier latching-relay/SET-RESET assumptions; relay MPNs and coil details remain unselected.
- Hardware one-hot and invalid-state gating are required; firmware checks alone are not a safety interlock.
- This is a connectivity/architecture specification. The KiCad RANGE_SWITCH page is not yet symbol-wired or ERC-approved.


## MCU sheet electrical review (Rev B, 2026-12-24)

- Added docs/mcu-sheet07-connectivity-revB.md with STM32G474RET6 logical GPIO assignment, ADC and TFT interfaces, Rev C relay serial control, 24LC256 calibration EEPROM, SWD, reset/boot and clock requirements.
- Added U702 EEPROM and I2C pull-up/decoupling entries to the BOM.
- Previous direct range GPIO and latching relay SET/RESET assumptions are superseded by the Rev C serial relay architecture and MCU Rev B document.
- Exact STM32 LQFP64 physical pad numbers and alternate-function mapping remain to be verified against the selected datasheet/package before the KiCad symbol is wired. The KiCad MCU page is still a functional block draft, not ERC-approved.


## DISPLAY sheet electrical review (Rev B, 2026-12-24)

- Added `docs/display-sheet08-connectivity-revB.md` with the ILI9341-compatible SPI TFT logical GPIO mapping, provisional 2×5 connector, conditional AO3400A backlight switch, decoupling, optional SPI damping and firmware scheduling requirements.
- The exact 2.4-inch TFT module is not selected. Module supply voltage, connector pinout, onboard regulator/level shifting and backlight current-limiting topology must be verified from the chosen module datasheet before PCB release.
- Display refresh must not block ADS1262 DRDY servicing. The display sheet remains a pin-level specification; no symbol-wired KiCad page or ERC-approved netlist is claimed.


## PROTECTION sheet electrical review (Rev A, 2026-12-24)

- Added `docs/protection-sheet09-connectivity-revA.md` defining DCV input protection zones, conditional low-leakage clamp locations, ADC secondary protection, DCI fuse/shunt protection requirements, layout rules and validation gates.
- The proposed 10×1kΩ DCV series string is a preliminary placeholder only. Its effect on the complete divider transfer function and 10MΩ input impedance must be recalculated before release.
- Fuse and clamp MPNs remain unselected because leakage, burden voltage, DC interrupt rating, transient energy and thermal constraints are not yet specified.
- The ±200V range remains low-energy laboratory DC only. No mains measurement or CAT safety rating is claimed. This is not an ERC-approved symbol-wired KiCad page.


## CONNECTORS sheet electrical review (Rev A, 2026-12-24)

- Added docs/connectors-sheet10-connectivity-revA.md defining DCV/DCI input terminals, +12V power connector, optional USB-C USB2.0 device port, Cortex-M SWD header, test pads and connector release gates.
- DCV connector voltage rating/spacing and DCI connector 2A continuous-current/fault capability remain to be selected against the mechanical and electrical safety envelope.
- USB-C is optional service/data only; VBUS is not an instrument power input and must not back-power the analog/digital rails. USB pin mapping and ESD part remain TBD.
- SWD SWO is unavailable with current PB3=RELAY_SHIFT_CLK unless GPIO allocation is revised.
- This remains a connector planning specification; the KiCad CONNECTORS page is not yet symbol-wired or ERC-approved.


## Cross-sheet integration audit Rev A (2026-12-24)

- Added `docs/cross-sheet-integration-audit-revA.md` and established the global connector reference map: J1001=DCV, J1002=DCI, J1003=+12V input, J1004=optional USB-C, J1005=SWD, J801=TFT.
- Normalized the DCV, DCI, protection and MCU connectivity documents to those connector references. Protection-page J901–J904 and MCU-page J701 aliases are retired in the connectivity specifications.
- The POWER sheet remains a functional block draft; verify that no physical J101 connector symbol exists before converting it to J1003.
- Confirmed by inspecting the actual `.kicad_sch` files: the top-level and ten child sheets still contain only hierarchy and functional text blocks (`lib_symbols` empty); no component symbols, pin wires or electrical netlist are present. Formal KiCad symbol-level drawing, ERC, PCB and schematic-derived PDF remain outstanding.


## POWER sheet Rev B

Added `docs/power-sheet01-connectivity-revB.md` with pin-level regulator wiring and updated the BOM. Power architecture now uses +6V4_AUX from TPS54302, low-noise +5V_A from TPS7A4700, +3V3_D from TPS62162, and +5V_RELAY from TPS62163. The TPS54302 DDC pin map and EN behavior were checked against TI's current datasheet. The POWER `.kicad_sch` page remains a functional draft; this update does not claim symbol-level wiring or ERC completion.


## REFERENCE sheet electrical review (Rev B, 2026-12-24)

- Added `docs/reference-sheet02-connectivity-revB.md` with datasheet-checked ADR4525BRZ and OPA388IDR pin maps, input/output capacitor requirements, separate VREF_2V5/VMID_2V5 buffers, and ADS1262 external-reference bypass/fail-safe network.
- ADR4525BRZ pin map from Rev A was confirmed correct; Rev B adds the missing 1µF VIN bypass in parallel with 100nF. The output retains the required minimum 1µF capacitor.
- The reference sheet is still a pin-level design specification. The KiCad page remains a functional block draft without component-symbol wiring or ERC verification.


## Ten-sheet design package integration review (Rev B, 2026-12-24)

- Ten pin-level page specifications are indexed in `docs/cross-sheet-integration-audit-revB.md`.
- REFERENCE page Rev B verifies ADR4525BRZ and OPA388IDR pin maps, adds the missing ADR4525 input bypass capacitor and documents the ADS1262 reference monitor network.
- ADC page Rev C corrects unused ADS1262 input biasing: AIN2–AIN5, AIN8, AIN9 and AINCOM are biased to REFOUT_2V5_ADC; AIN0/AIN1 remain the external ADC reference pair.
- BOM now includes the reference/ADC support passives and the K612 relay type has been normalized to SPDT, normally-open, non-latching.
- All ten pages remain design specifications and functional KiCad page drafts. Full symbol-and-wire schematics, ERC, PCB, DRC and schematic-derived PDF are not complete.

- DCI sheet Rev C and relay truth table Rev C supersede earlier Rev B drafts and align all relay control with normally-open, non-latching contacts.

- DCV sheet Rev C (`docs/dcv-sheet04-connectivity-revC.md`) corrects the nominal 10MΩ terminal input-impedance network by including the 10kΩ protection series chain.

- Current DCI connectivity baseline is `docs/dci-sheet05-connectivity-revC.md`; current relay truth table is `docs/relay-contact-truth-table-revC.md`.

- DISPLAY Rev C, PROTECTION Rev B and CONNECTORS Rev B are now indexed in `docs/cross-sheet-integration-audit-revB.md`; MCU-side display/USB/SWD pad mappings are reconciled with the STM32G474RET6 LQFP64 package.
