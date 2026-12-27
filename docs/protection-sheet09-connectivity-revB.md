# PROTECTION Sheet 09 — Input Protection Connectivity Rev B

Date: 2026-12-24

## 1. Design boundary

This page defines a conservative protection architecture and provisional net names. It is not a safety-certified input design. The ±200V DC range is for low-energy laboratory measurements only: no mains measurement, no CAT rating, and no claim of compliance with IEC 61010. The actual maximum transient, source impedance, measurement category and fault-energy envelope must be specified before selecting final protection parts.

Protection parts must not silently compromise the 10MΩ DCV input impedance, high-impedance leakage budget, 100ppm accuracy target, DCI burden voltage, or 2A continuous-current capability.

## 2. DCV input path and protection zones

Proposed signal path:

J1001 pin 1 DCV_HI -> F901 (optional, voltage-rated low-current fuse; only if its resistance/leakage is acceptable) -> R901A…R901J series pulse/voltage-rated resistor string -> DCV_HI_PROT -> existing selectable 1GΩ divider/tap network -> U401 ADA4530-1.

J1001 pin 2 DCV_LO -> DCV_LO_PROT / AGND_DCV according to the existing DCV architecture.

### 2.1 Series resistor string

- Reserve R901A…R901J as ten series positions. A preliminary total of 10kΩ (10×1kΩ) is an engineering starting point only, not a frozen value.
- Each resistor must meet working-voltage, pulse-overload, creepage and power requirements individually. Do not use a single small resistor to absorb the full 200V or an unspecified surge.
- The total series resistance is part of the DCV divider ratio and input impedance. Recalculate the full transfer function and calibrate after the final value is selected.
- The DCV Rev C nominal network now assumes this 10kΩ protection string and R410A–R410J/R411=10.0909MΩ, yielding approximately 10.000091MΩ at J1001 when F901 is DNP. Any fuse resistance or change to R901 requires recalculation; see docs/dcv-sheet04-connectivity-revC.md.
- Place the resistor chain with adequate spacing and clean high-impedance layout. Avoid flux residue, solder mask contamination and sharp copper features.

### 2.2 High-impedance clamp policy

- Do not place an ordinary TVS or generic Schottky diode directly across the ADA4530-1 input/high-impedance divider node without leakage characterization. Leakage can create a large DC measurement error.
- Reserve D901/D902 footprints only for a characterized low-leakage clamp at a deliberately chosen protected node. Candidate device selection is TBD; leakage must be measured at maximum operating temperature and relevant reverse voltage.
- A clamp at the buffered low-impedance node is generally less damaging to DCV input leakage than a clamp directly on the electrometer input, but it must still protect U401/U402 under all fault polarities and must not exceed amplifier absolute maximum ratings.
- If external surge protection to chassis/earth is required, define the chassis bonding and isolation architecture first. Do not arbitrarily connect a gas-discharge tube or TVS to AGND.

### 2.3 ADC-side clamp

- Reserve D903/D904 for low-leakage, low-capacitance protection at ADC_IN_P / ADC_IN_N only after the normal signal common-mode and fault envelope are defined.
- The normal signal is centered around VMID_2V5. Clamp thresholds must not conduct during valid full-scale measurement and must remain within ADS1262 absolute maximum ratings under fault.
- Add series current-limiting resistors R903/R904 only after calculating ADC input current, filter settling, source impedance and gain/offset error. Do not insert arbitrary resistance into the precision path.
- ADC input protection is secondary protection; it does not replace input-side energy limitation.

## 3. DCI input protection

Proposed path:

J1002 pin 1 DCI_HI -> F903 current-range fuse / current-rated protection -> K613…K617 selected shunt path -> DCI_LO / floating-return terminal.

- F903 is a provisional fuse location, not a selected fuse. Its DC voltage rating, interrupt rating, time-current curve, cold resistance, temperature rise and burden voltage must be checked for every range.
- The 200µA and 2mA ranges are especially sensitive to fuse resistance, thermal EMF and leakage. A single fuse shared across all ranges may make the low-current accuracy target impractical; evaluate separate range-specific protection or a qualified low-burden fuse arrangement.
- The 2A path requires a fuse, connector, PCB copper, relay contact and shunt all rated for continuous current and prospective fault current. Do not route 2A through small signal connectors or ordinary signal relays.
- Do not place a TVS directly across a precision shunt without checking its leakage and clamping behavior; it can bypass the shunt and corrupt readings.
- Use Kelvin sense connections directly at the selected shunt terminals. Route high-current conductors separately from Kelvin traces.
- DCI floating return is not galvanic isolation. INA190 input common-mode remains limited to its specified range relative to AGND; the current input must not be used as an isolated floating ammeter until a true isolation architecture is designed.

## 4. Provisional reference designators and nets

| Ref | Proposed connection / function | Status |
|---|---|---|
| J1001 pin 1 | DCV_HI input | Connector rating TBD |
| J1001 pin 2 | DCV_LO input | Connector rating TBD |
| F901 | Optional DCV series fuse | DNP until resistance/leakage and DC rating qualified |
| R901A–R901J | Series voltage-rated resistor string | 10×1kΩ nominal 10kΩ assumed by DCV Rev C; pulse/voltage rating still TBD |
| D901/D902 | Low-leakage input clamp option | Footprints only; part TBD |
| R903/R904 | ADC input current-limit/filter resistors | Value TBD by settling/error analysis |
| D903/D904 | ADC input clamp option | Part/threshold TBD |
| J1002 pin 1 | DCI_HI input | High-current terminal TBD |
| J1002 pin 2 | DCI_LO input | High-current terminal TBD |
| F903 | DCI fuse/protection | Range-specific rating and burden TBD |

## 5. Layout and validation requirements

1. Maintain adequate creepage/clearance for the maximum working voltage and foreseeable transient. Final distances depend on pollution degree, material group, altitude and applicable safety standard; no generic spacing value is certified here.
2. Keep the DCV high-impedance node compact, guarded and clean. Guarding must follow the ADA4530-1 guard topology; guard is not ground.
3. Keep DCI high-current loops away from ADC, reference and high-impedance DCV nodes. Use Kelvin routing and thermal symmetry.
4. Place clamps close to the protected device/connector as appropriate, with short return paths that do not inject surge current into AGND_REF.
5. Verify protection behavior for both polarities, hot-plug, overload, open/short faults and recovery.
6. Measure DCV input resistance and leakage across temperature/humidity after cleaning and coating decisions.
7. Measure DCI burden voltage and fuse/contact heating on all ranges, especially 200µA and 2A.
8. Run SPICE/transient analysis and bench fault tests with a current-limited source before connecting expensive ADC/AFE devices.

## 6. Release blockers

- Define transient waveform/energy, source impedance, overvoltage duration and fault model.
- Select actual connectors, fuse families, resistor series and clamp parts from datasheets.
- Recalculate 10MΩ input impedance and DCV gain/offset including protection components.
- Verify ADA4530-1 and ADS1262 absolute maximum and injection-current limits.
- Verify DCI fuse burden, current interrupt rating, shunt and relay thermal capability.
- Convert this document to actual KiCad symbols/wires and inspect ERC/netlist.
- Complete safety review before any mains or CAT claim; current project has neither.

This is a protection architecture and pin-level planning document, not a released safety design or ERC-approved KiCad schematic.


## Rev B cross-sheet update (2026-12-24)

- DCV terminal input impedance is now calculated in `docs/dcv-sheet04-connectivity-revC.md` with the 10kΩ R901 series chain and 10.0909MΩ R410 branch. The nominal result is approximately 10.000091MΩ when F901 is DNP.
- This is a nominal network calculation, not a safety validation. F901, R901 pulse capability, clamp MPNs, transient energy and leakage remain unqualified.


## Schematic conversion Rev A reconciliation

- R903/R904 are now shown as DNP series positions between the range selector and ADS1262 differential inputs; values are pending settling/noise and fault-current analysis.
- DCV low terminal is common `GND`; DCI low remains `DCI_LO` and is not directly grounded.
