# Cross-Sheet Integration Audit — Revision A

Date: 2026-12-24  
Project: Precision_DMM_6_5

## 1. Purpose and status

This audit reconciles connector references and identifies blockers that must be resolved before converting the ten functional sheet drafts into symbol-level KiCad schematics. It is an integration control document, not an ERC report. No claim is made that the schematic is electrically complete.

## 2. Canonical project-wide connector references

| Reference | Function | Required page ownership |
|---|---|---|
| J1001 | DCV HI / DCV LO input | CONNECTORS; referenced by DCV_INPUT and PROTECTION |
| J1002 | DCI HI / DCI LO input | CONNECTORS; referenced by DCI_INPUT and PROTECTION |
| J1003 | +12V DC input | CONNECTORS; referenced by POWER |
| J1004 | Optional USB-C USB2.0 device/service | CONNECTORS |
| J1005 | Cortex-M 10-pin SWD | CONNECTORS; referenced by MCU |
| J801 | TFT module interface | DISPLAY |

A physical connector must have one unique reference designator in the project. Other sheets must use hierarchical labels, global labels, or cross-sheet references; they must not instantiate duplicate connector references.

## 3. Conflicts found and disposition

| ID | Existing conflict | Required correction | Status |
|---|---|---|---|
| INT-01 | DCV sheet 04 called the voltage input J1002, while sheet 10 assigns J1002 to DCI | DCV input is J1001 | Corrected in DCV connectivity document |
| INT-02 | DCI sheet 05 called the current input J1003, while sheet 10 assigns J1003 to +12V | DCI input is J1002 | Corrected in DCI connectivity document |
| INT-03 | Protection sheet 09 used J901–J904 as external terminal references, duplicating the connector-page ownership | DCV uses J1001 pins 1/2; DCI uses J1002 pins 1/2. Retire J901–J904 | Corrected in protection connectivity document |
| INT-04 | MCU sheet 07 called SWD header J701, while sheet 10 defines J1005 | Use J1005 as the sole SWD connector reference | Corrected in MCU connectivity document |
| INT-05 | Earlier POWER architecture used J101 for the +12V inlet; connector sheet 10 defines J1003 | If J101 exists as a physical connector in the KiCad draft, migrate it to J1003; do not create a second +12V inlet | Must verify against actual sheet symbol instances |
| INT-06 | SWD pin 6/SWO conflicts with PB3=RELAY_SHIFT_CLK | Keep SWO unconnected in Rev A, or reassign PB3 before enabling SWO | Open design choice; default is SWO NC |
| INT-07 | USB-C pin mapping and VBUS sense not frozen against exact STM32G474RET6 package/peripheral pins | Keep J1004 optional; verify PA11/PA12 or chosen USB FS mapping, VBUS divider/limit, CC resistors and ESD before wiring | Open |
| INT-08 | J1001/J1002 connector voltage/current rating and mechanical footprints not selected | Select DCV working-voltage spacing and DCI 2A continuous/fault-rated connectors before PCB | Open |

## 4. Signal-level consistency checks

### 4.1 DCV path
J1001.1=DCV_HI and J1001.2=DCV_LO. The path proceeds through the protection network and 1GΩ selectable divider to U401. DCV_LO is currently referenced to AGND_DCV; DCV is not isolated or floating. Protection series resistance must be included in the 10MΩ input-impedance calculation.

### 4.2 DCI path
J1002.1=DCI_HI and J1002.2=DCI_LO. The selected shunt branch K613–K617 is in series with the current path; Kelvin sense is taken directly at the shunt terminals. The DCI return arrangement is not galvanically isolated. INA190 common-mode must remain within its specified range relative to AGND.

### 4.3 Power path
J1003.1=+12V_IN and J1003.2=PGND. The POWER page must own the single physical connector and route the protected input to the regulator tree. Confirm whether the existing J101 was only an annotation or a real symbol instance before renumbering the KiCad draft.

### 4.4 MCU/debug
J1005 pinout follows the Cortex 10-pin SWD convention. PA13=SWDIO and PA14=SWCLK. PB3 is used by the relay serial clock; therefore J1005 pin 6 is NC in this revision unless the GPIO allocation is changed.

## 5. High-priority electrical blockers before schematic symbol release

1. **DCV input impedance:** recalculate the complete terminal-to-ground impedance including the 1GΩ divider, 10.101MΩ branch, protection series resistance, relay leakage and protection leakage. Confirm the resulting 10MΩ target at all ranges.
2. **DCV transfer topology:** the existing 1GΩ tap ratios and 10MΩ parallel branch need a complete loaded-divider calculation. The nominal unloaded tap fractions alone do not prove the intended scale factors.
3. **DCI amplifier gain:** INA190A1 gain error/offset must be reconciled with the 100ppm system target. A1 is not a 100ppm gain element; calibration cannot remove drift, noise or all temperature effects.
4. **DCI low-current burden:** 400Ω at 200µA gives 80mV shunt drop, but connector/fuse/relay/contact resistance and thermoelectric offsets must be included. Range-specific fuse selection is required.
5. **Relay architecture:** K601–K617 exact contact topology, coil voltage/current, contact resistance, insulation/leakage and thermal EMF are unselected. K617 must qualify for 2A continuous and fault current.
6. **Relay interlock:** 74HC595 outputs and ULN2803 drivers do not create one-hot safety by themselves. Hardware invalid-state and mode/range gating must disable relay drive independently of firmware.
7. **ADC input/reference:** validate ADS1262 REFOUT loading and unused AIN handling, reference mux setup, ADC_IN_N bias, input common-mode and filter settling. The measured 250ms DRDY cadence is 4Hz interrupt cadence, not proof of internal conversion rate.
8. **MCU pinout:** verify all STM32G474RET6 LQFP64 physical pad numbers, AF mapping, USB pins, SPI instances and I2C pins against the exact package datasheet/CubeMX before symbol wiring.
9. **Power tree:** verify +12V_AFE generation and transient limits; validate TPS54302/LDO thermal dissipation and rail load budget. Ensure +5V_RELAY/PGND_RELAY return currents do not contaminate analog reference/guard paths.
10. **Safety boundary:** ±200V is low-energy laboratory DC only. No mains use or CAT rating. Creepage/clearance, fuse interrupt capability, enclosure and transient energy require separate review.

## 6. Required KiCad conversion order

1. Freeze this global reference-designator and net-label dictionary.
2. Confirm exact manufacturer part numbers and symbol pin maps for MCU, ADC, reference, amplifiers, relays, regulators, connectors and protection parts.
3. Build a project-wide symbol/footprint assignment table; no placeholder symbol may imply a verified footprint.
4. Convert POWER and REFERENCE first, then ADC, DCV, DCI, RANGE_SWITCH, MCU, DISPLAY, PROTECTION and CONNECTORS.
5. Generate the KiCad netlist and run ERC after each electrical page is wired.
6. Review ERC exceptions individually; do not silence power, no-connect, unconnected-pin or multiple-driver errors wholesale.
7. Export PDF only from the same validated KiCad project revision. Then perform PCB DRC and independent netlist-to-board checks.

## 7. Release statement

The connector references in the four connectivity documents have been normalized. The top-level KiCad sheets remain functional draft pages, not completed symbol-and-wire schematics. The project is not yet ready for fabrication, and no ERC/DRC pass or schematic-derived PDF is claimed.
