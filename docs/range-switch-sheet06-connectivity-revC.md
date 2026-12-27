# RANGE_SWITCH Sheet 06 — Relay Matrix and Driver Connectivity, Revision C

## 1. Driver architecture decision

This revision establishes a driver architecture without inventing relay physical pin numbers. The baseline changes to single-coil, non-latching relays. K601–K608 use SPDT contacts with COM/NO used and NC left unconnected, so the measurement path opens when de-energized. This supersedes earlier latching-relay assumptions and must be reflected in final relay selection. K601–K604 still require very-low-leakage SPDT reed relays; K605–K612 require low-thermal-EMF signal relays; K613–K617 require current-rated contacts, especially K617.

## 2. Relay command allocation

| Relay | Command net | Function | Default |
|---|---|---|---|
| K601 | REL_K601_EN | DCV tap 0.4 | Open |
| K602 | REL_K602_EN | DCV tap 0.08 | Open |
| K603 | REL_K603_EN | DCV tap 0.016 | Open |
| K604 | REL_K604_EN | DCV tap 0.008 | Open |
| K605 | REL_K605_EN | VZERO 1.50 V | Open |
| K606 | REL_K606_EN | VZERO 2.30 V | Open |
| K607 | REL_K607_EN | VZERO 2.46 V | Open |
| K608 | REL_K608_EN | VZERO 2.48 V | Open |
| K609 | REL_K609_EN | Gain 25 | Open |
| K610 | REL_K610_EN | Gain 2.5 | Open |
| K611 | REL_K611_EN | Gain 1.25 | Open |
| K612 | REL_K612_EN | Physical SPDT DCV/DCI ADC selector | Open |
| K613 | REL_K613_EN | DCI shunt 400 Ω | Open |
| K614 | REL_K614_EN | DCI shunt 40 Ω | Open |
| K615 | REL_K615_EN | DCI shunt 4 Ω | Open |
| K616 | REL_K616_EN | DCI shunt 0.4 Ω | Open |
| K617 | REL_K617_EN | DCI shunt 0.04 Ω | Open |

K612 must be one physical SPDT break-before-make relay. Its coil is a single command; the two throws are selected by its contact mechanism, not by two independent coils.

## 3. Serial output expansion

The MCU does not have enough dedicated GPIOs for the complete matrix. Use three cascaded 8-bit serial-in/parallel-out registers U601–U603 (74HC595D, preliminary), powered from +3V3_D:

- PB2 = RELAY_DATA; PB3 = RELAY_SHIFT_CLK; PB4 = RELAY_LATCH_CLK.
- U601 SER <- RELAY_DATA; U602 SER <- U601 Q7S; U603 SER <- U602 Q7S.
- SRCLK and RCLK are common to all three.
- /SRCLR pulled high to +3V3_D with 10 kΩ.
- /OE common, active low, pulled high by R601=10 kΩ during reset.
- C601–C603=100 nF from each VCC to DGND at the IC pins.
- Proposed Q mapping: U601 Q0..Q7 -> K601..K608; U602 Q0..Q7 -> K609..K616; U603 Q0 -> K617; remaining outputs spare.

The 74HC595 outputs must not drive relay coils directly. They are command storage only, not a safety interlock.

## 4. Coil sink drivers

Use U604–U606 = ULN2803A octal sink arrays as preliminary drivers:

- U604 channels 1–8 -> K601–K608.
- U605 channels 1–8 -> K609–K616.
- U606 channel 1 -> K617; other channels spare.
- Each relay coil high side -> +5V_RELAY.
- Each coil low side -> its assigned ULN2803A output.
- ULN2803A GND -> PGND_RELAY.
- ULN2803A COM -> +5V_RELAY to use the internal inductive clamp diodes.
- Each 74HC595 Q output -> corresponding ULN input.

Check coil current, Darlington saturation drop and package thermal dissipation against the final relay datasheets. If pickup voltage/current or thermal dissipation is unsuitable, replace the affected channels with appropriately rated logic-level MOSFET drivers and correctly placed clamp devices. C604=100–470 µF bulk near the relay bank is a footprint/value reservation only; calculate the final capacitance after coil selection.

## 5. Hardware master disable and interlock

- U601–U603 /OE is held high by R601=10 kΩ, disabling all outputs by default.
- RELAY_MASTER_EN may pull /OE low only after power-good and MCU initialization. Use a hardware supervisor/power-good gate; exact MPN TBD.
- MCU reset, brownout, invalid range code or watchdog timeout must force /OE high.
- +5V_RELAY and PGND_RELAY are separate from the analog supply/return. Coil current must not flow through AGND or the reference/ADC region.
- Add hardware one-hot validation for K601–K604, K605–K608, K609–K611 and K613–K617. Multi-hot or invalid mode/range must force /OE high. Firmware checks alone are insufficient.
- DCV mode must force K613–K617 off; DCI mode must force K601–K611 off.
- K612 physical SPDT must remain break-before-make.
- During every output update, set /OE high, shift all 24 bits, latch, validate the image, then re-enable. This prevents intermediate shift-register states from appearing at the relay coils.

The actual one-hot validation gates/CPLD and power-good circuit are release items; they must be drawn and verified before fabrication.

## 6. MCU interface update

| MCU pin | Net | Function |
|---|---|---|
| PB2 | RELAY_DATA | Serial relay data |
| PB3 | RELAY_SHIFT_CLK | Shift clock; conflicts with SWO if SWO is enabled |
| PB4 | RELAY_LATCH_CLK | Output latch |
| PC3 | RELAY_MASTER_EN | Hardware-gated output enable request |
| PC9 | CURRENT_AMP_EN | INA190 enable |
| PC7 / PC8 | MODE_V / MODE_I | Mode request/status, not the sole interlock |

The earlier RANGE_A0/A1/A2 direct-control proposal is superseded. Firmware builds a 24-bit image and enforces one-hot constraints. If SWO debug is required, move RELAY_SHIFT_CLK from PB3 before MCU sheet freeze. Verify LQFP64 pin and AF mapping.

## 7. Switching sequence

### DCV range change
1. Stop ADS1262 conversions and reject samples.
2. Set /OE high; K612 and all matrix contacts open.
3. Wait for release/contact bounce per selected relay datasheets.
4. Shift/latch the new one-hot tap, VZERO and gain image while outputs remain disabled.
5. Hardware validates the image; enable /OE.
6. Wait for contact and analog settling.
7. Select DCV through K612; restart ADC and discard filter-settling samples.

### DCI range change
1. Stop ADC and open K612.
2. Remove external current or interrupt it using a suitably rated upstream current switch. Never change shunts under load.
3. Disable relay outputs and open the old shunt branch.
4. Latch exactly one new shunt selection.
5. Validate and re-enable; wait for contact and amplifier settling.
6. Enable U501 using CURRENT_AMP_EN.
7. Select DCI through K612; restart ADC and discard settling samples.

On reset, assume contact state unknown until the safe all-off command is applied and release time has elapsed. The non-latching normally-open baseline makes coil-power loss open contacts. A later latching-relay substitution invalidates this safety behavior and requires redesign.

## 8. Layout and release notes

- Place U604–U606 near relay coils; keep coil loops away from ADA4530 guard and high-impedance divider nodes.
- Route +5V_RELAY/PGND_RELAY as a dedicated supply/return pair. ULN COM clamp current returns to +5V_RELAY.
- K617 contact, connector, fuse and PCB copper must be sized for continuous current and fault current. Contact resistance contributes to burden voltage.
- K601–K604 require verified insulation resistance/leakage; K605–K612 require low thermal EMF/contact reliability; K613–K617 require current/temperature/fault qualification.
- Exact relay MPNs, contact/coil pin numbers, footprints, one-hot logic and power-good supervisor remain TBD.

## 9. Preliminary BOM additions

| Ref | Part | Qty | Status |
|---|---|---:|---|
| U601–U603 | 74HC595D | 3 | Preliminary |
| U604–U606 | ULN2803A | 3 | Preliminary; verify coil current and dissipation |
| R601 | 10 kΩ /OE pull-up | 1 | Preliminary |
| C601–C603 | 100 nF local bypass | 3 | Required |
| C604 | 100–470 µF relay rail bulk | 1 | Value TBD after relay selection |
| K601–K617 | Relay matrix | 17 | Exact MPN and pinout TBD |

## 10. Critical change notice

Earlier documents mentioned latching relays and SET/RESET commands. This Rev C driver baseline instead specifies non-latching, normally-open, single-coil relays and removes the need for SET/RESET coil commands. The relay MPNs have not been selected, so this is an architecture decision pending component feasibility review. All related schematic/BOM/firmware details must be reconciled before release.


## Schematic conversion Rev A reconciliation

- K613–K617 DPST contacts now use a single branch-high net per shunt for both current and Kelvin-sense NO poles; the common current pole is `DCI_HI_PROT`, and the common sense pole is `SHUNT_KELVIN_HI`.
- Relay return pins use the common `GND` net; route coil current directly to the power return region and away from precision analog paths.
- U603 has been moved clear of the relay bank to avoid symbol/pin overlap.


## KiCad schematic conversion Rev A relay symbol update

- K601–K608 are drawn as SPDT relay symbols; COM/NO are used and NC is explicitly left unconnected. This preserves an open measurement path when de-energized.
- K609–K611 and K613–K617 are DPST-NO symbols. K612 remains SPDT break-before-make with NC=DCI and NO=DCV.
- U601–U603, U604–U606 and U607 have been re-laid out to avoid overlap between driver pins and relay contacts.


## K612 power-off state clarification

K612 NC is connected to CURRENT_OUT_FILT (DCI), NO is connected to DCV_OUT, and COM goes to ADC_IN_P_PRE. With coil power removed, the NC/ DCI path is selected. The BBM action creates only a brief transfer gap, not a sustained open state. Add a separate normally-open series isolation relay if the ADC input must be disconnected during startup or range changes.
