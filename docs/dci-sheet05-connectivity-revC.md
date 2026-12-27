# DCI Sheet 05 — Pin-Level Connectivity, Revision C

## 1. Scope and signal definition

This sheet defines the five DC current ranges and the INA190 signal-conditioning stage. It is a pin-level connectivity specification for conversion into the KiCad sheet; it is not yet a symbol-wired schematic or an ERC-approved netlist.

- External terminals: J1002 pin 1 = DCI_HI, pin 2 = DCI_LO.
- Positive current convention: current enters DCI_HI and exits DCI_LO.
- Selected shunt sense polarity: SHUNT_KELVIN_HI is the DCI_HI-side shunt terminal; SHUNT_KELVIN_LO is the DCI_LO-side terminal.
- The selected shunt drop is nominally +80 mV at positive full scale and −80 mV at negative full scale.
- U501 INA190A1 gain = 25 V/V; REF = VMID_2V5. Nominal output is 0.5 V at negative full scale, 2.5 V at zero, and 4.5 V at positive full scale.

The DCI current path is floating with respect to a dedicated DCI_LO-to-AGND hard connection in the normal signal path, but it is **not galvanically isolated**. U501's input common-mode voltage must remain within −0.2 V to +40 V relative to U501 pin 4 (AGND) under normal and fault conditions. If the external current loop can exceed this window, this architecture is unsuitable and must be replaced by a properly rated isolated measurement front end.

## 2. U501 INA190A1IDDFR pin-level wiring

| Pin | Pin name | Net | Required connection |
|---:|---|---|---|
| 1 | VS | +5V_A | Analog +5 V supply |
| 2 | ENABLE | CURRENT_AMP_EN | MCU-controlled enable; R501 = 100 kΩ from pin 2 to AGND so amplifier defaults disabled |
| 3 | REF | VMID_2V5 | Buffered 2.5 V midpoint from U203; do not connect directly to VREF_2V5 |
| 4 | GND | AGND | Analog ground reference for supply and common-mode specification |
| 5 | OUT | CURRENT_AMP_OUT | Output signal; route through R502 = 100 Ω to CURRENT_OUT_FILT |
| 6 | NC | NC | No connect; do not use as a test or routing pin |
| 7 | IN+ | SHUNT_KELVIN_HI | Kelvin sense at the high-potential terminal of the selected shunt for positive DCI_HI-to-DCI_LO current |
| 8 | IN− | SHUNT_KELVIN_LO | Kelvin sense at the low-potential terminal of the selected shunt |

Local passives:
- C501 = 100 nF ceramic directly between U501 pin 1 (VS) and pin 4 (GND), shortest practical loop.
- C502 = 1 µF from +5V_A to AGND near U501 as local bulk bypass.
- R501 = 100 kΩ from ENABLE to AGND.
- R502 = 100 Ω series from U501 OUT to CURRENT_OUT_FILT.
- C503 = 1 nF C0G/DNP option from CURRENT_OUT_FILT to VMID_2V5. Fit only after checking ADC input settling and noise; it forms a single-ended filter around the 2.5 V signal midpoint.
- TP501 = CURRENT_AMP_OUT; TP502 = SHUNT_KELVIN_HI; TP503 = SHUNT_KELVIN_LO.

Keep the two Kelvin traces short, paired, symmetric and away from the high-current copper and relay coil paths. Sense directly at the resistor's Kelvin terminals. Do not sense at the connector side of the relay, fuse or current-carrying PCB trace.

## 3. Five shunt branches

Each branch is connected between DCI_HI and DCI_LO as a separate selectable series path:

- DCI_HI -> branch relay normally-open contact -> shunt high terminal -> precision shunt -> shunt low terminal -> DCI_LO.
- The five branches are electrically in parallel at the external terminals, but only one relay contact may be closed at a time.
- K613 selects RSHUNT_200UA = 400 Ω.
- K614 selects RSHUNT_2MA = 40 Ω.
- K615 selects RSHUNT_20MA = 4 Ω.
- K616 selects RSHUNT_200MA = 0.4 Ω.
- K617 selects RSHUNT_2A = 0.04 Ω.
- The Kelvin nets SHUNT_KELVIN_HI/LO are connected to the two terminals of the **selected** shunt using a dedicated sense connection. Do not route the measurement through the relay contact or high-current connector copper.

| Range | Shunt value | Drop at FS | Shunt dissipation at FS | Initial component guidance |
|---|---:|---:|---:|---|
| ±200 µA | 400 Ω | 80 mV | 16 µW | 0.1% or better, low TCR, low voltage coefficient |
| ±2 mA | 40 Ω | 80 mV | 160 µW | 0.1% or better, low TCR |
| ±20 mA | 4 Ω | 80 mV | 1.6 mW | Kelvin-capable precision resistor |
| ±200 mA | 0.4 Ω | 80 mV | 16 mW | Four-terminal, low-TCR part |
| ±2 A | 0.04 Ω | 80 mV | 160 mW | Four-terminal, 1–2 W initial package target; thermal qualification required |

Calculation:
\[
R_{SHUNT}=\frac{80\text{ mV}}{I_{FS}},\qquad
P_{SHUNT}=I_{FS}^2R_{SHUNT}=I_{FS}\times80\text{ mV}
\]

The 1–2 W guidance for the 2 A shunt is only a starting point. Final selection must account for ambient temperature, PCB copper, enclosure, pulse/continuous duty, overload current and allowable temperature rise. The nominal 80 mV is only the resistor drop; total burden also includes relay contacts, fuse, connectors, wiring and copper.

## 4. K613–K617 contact requirements

| Relay | Selected branch | Contact requirement |
|---|---|---|
| K613 | 400 Ω / ±200 µA | Low thermal EMF, reliable low-level contact |
| K614 | 40 Ω / ±2 mA | Low thermal EMF, reliable low-level contact |
| K615 | 4 Ω / ±20 mA | Low thermal EMF and stable contact resistance |
| K616 | 0.4 Ω / ±200 mA | Contact rating and resistance verified at continuous current |
| K617 | 0.04 Ω / ±2 A | High-current contact with substantial continuous and fault-current margin |

Use one normally-open current-path contact per branch as the functional abstraction. Exact relay MPN, contact pin numbers, coil type and footprint remain TBD; do not infer physical pins from this functional naming. The earlier TX2SA-LT 2 A relay is not approved as the K617 final part. K617 must be selected against continuous current, inrush/fault current, DC breaking capacity, contact resistance, temperature rise and lifetime.

Add an upstream non-polarized DC-rated fuse/protection element sized to protect the connector, PCB and shunt network. Fuse selection must preserve bidirectional measurement operation and be checked for DC interrupt rating. Do not place a high-leakage protection device directly across the high-impedance 400 Ω range without checking its effect.

## 5. ADC interface and mode isolation

- U501 pin 5 OUT -> CURRENT_AMP_OUT -> R502 100 Ω -> CURRENT_OUT_FILT.
- CURRENT_OUT_FILT -> K612 current-mode throw.
- K612 common -> ADC_IN_P -> ADS1262 U301 pin 27 (AIN6).
- K612 voltage-mode throw <- DCV_OUT.
- K612 must be a physical break-before-make selector. It must never connect DCV_OUT and CURRENT_OUT_FILT simultaneously.
- ADC_IN_N -> VMID_2V5 through the defined ADC input network -> ADS1262 U301 pin 28 (AIN7).
- The differential filter and any clamp devices at the ADC must be checked for leakage, input common-mode, settling and overload recovery. Keep C503 as a DNP tuning option until the complete K612/ADC network is analyzed.

Do not enable U501 or start ADC conversion until the selected DCI shunt relay and K612 are in the commanded state and have settled.

## 6. Safe range-change sequence

1. Stop ADC conversions and wait for the current conversion/filter cycle to finish.
2. Open K612 so the ADC input is disconnected from both measurement sources.
3. Require external current to be removed or safely interrupted by an upstream current-path switch. Do not change the shunt while load current is flowing.
4. Open the currently selected K613–K617 branch.
5. Close exactly one target shunt branch; hardware one-hot interlock must prevent overlap.
6. Wait for relay contact bounce and amplifier settling.
7. Enable U501 using CURRENT_AMP_EN.
8. Close K612 to the current path.
9. Restart ADC conversions, wait for digital filter settling and discard initial samples.

On MCU reset/brownout, relay control outputs must default inactive. The current relay baseline is normally-open, single-coil, non-latching; loss of coil power is intended to open the selected contact. Firmware must still command and verify the all-off state after reset before enabling the measurement path. Any future latching-relay substitution invalidates this behavior and requires a revised safety design.

## 7. Accuracy and calibration

The shunt values above establish nominal range scaling only. Overall DCI error includes:
- shunt initial tolerance, TCR, power coefficient and thermal gradients;
- INA190 gain error, input offset and temperature drift;
- relay thermal EMF/contact resistance and connector/copper resistance;
- ADC gain/offset/linearity, reference drift and noise;
- calibration source uncertainty and residual fit error.

The INA190A1 initial gain/offset specifications are not sufficient by themselves to guarantee 100 ppm overall accuracy. Calibrate each range independently at multiple positive and negative points, then verify residual error over temperature and after relay cycling. Do not claim 100 ppm until the complete assembled instrument passes a traceable test.

## 8. Release blockers

1. Confirm the allowed DCI common-mode range relative to AGND; current design limit is −0.2 V to +40 V.
2. Confirm whether the requested floating input means only no intentional DCI_LO-to-AGND bond, or requires galvanic isolation. The present circuit does not provide isolation.
3. Select exact shunt MPNs, tolerance, TCR, power rating and Kelvin footprint.
4. Select K613–K617 MPNs and verify contact current, DC interrupt, thermal EMF, contact resistance and coil details.
5. Design the upstream fuse/current interrupt and fault-energy protection.
6. Confirm exact ADC filter values and settling with ADS1262 data rate/filter configuration.
7. Validate each range's calibration and temperature residual.
8. Convert this specification into symbol-wired KiCad circuitry and run ERC/DRC before fabrication.


## Rev C relay architecture reconciliation (2026-12-24)

The relay-control architecture in `docs/range-switch-sheet06-connectivity-revC.md` supersedes the earlier latching-relay assumption. K613–K617 are now specified as normally-open, single-coil, non-latching relays. Loss of coil power is intended to open the current path. Exact MPNs and contact ratings remain TBD. The firmware and KiCad design must not implement SET/RESET latching-coil control unless the entire relay architecture is deliberately revised.


## Schematic conversion Rev A reconciliation

- Each selected shunt high node uses one net name (`SHUNT_200UA_HI`, `SHUNT_2MA_HI`, `SHUNT_20MA_HI`, `SHUNT_200MA_HI`, `SHUNT_2A_HI`) shared by the current and Kelvin-sense relay NO contacts.
- Shunt low terminals and INA190 IN− use `DCI_LO`; this remains a floating measurement loop relative to common `GND`, not galvanically isolated.
