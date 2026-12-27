# Relay Contact Truth Table — Revision C

## 1. Revised allocation

The previous K601–K612 allocation is replaced by the following functional allocation. Relay part numbers for the high-impedance and precision signal paths are intentionally not frozen until insulation resistance, leakage, thermal EMF and contact behavior are verified.

| Relay | Function | Contact form | Active state |
|---|---|---|---|
| K601 | DCV divider tap 0.4 (±200 mV / ±2 V) | SPDT; COM/NO used, NC unconnected | Selected range |
| K602 | DCV divider tap 0.08 (±20 V) | SPDT; COM/NO used, NC unconnected | Selected range |
| K603 | DCV divider tap 0.016 (±100 V) | SPDT; COM/NO used, NC unconnected | Selected range |
| K604 | DCV divider tap 0.008 (±200 V) | SPDT; COM/NO used, NC unconnected | Selected range |
| K605 | VZERO = 1.50 V (selected DCV ranges) | SPDT; COM/NO used, NC unconnected | Selected range |
| K606 | VZERO = 2.30 V (selected DCV ranges) | SPDT; COM/NO used, NC unconnected | Selected range |
| K607 | VZERO = 2.46 V (selected DCV ranges) | SPDT; COM/NO used, NC unconnected | Selected range |
| K608 | VZERO = 2.48 V (selected DCV ranges) | SPDT; COM/NO used, NC unconnected | Selected range |
| K609 | Gain G=25 (Rf=R4=250 kΩ) | DPST / DPDT, two poles used | Selected range |
| K610 | Gain G=2.5 (Rf=R4=25 kΩ) | DPST / DPDT, two poles used | Selected range |
| K611 | Gain G=1.25 (Rf=R4=12.5 kΩ) | DPST / DPDT, two poles used | Selected range |
| K612 | ADC mode selector: DCV_OUT or CURRENT_AMP_OUT to ADC_IN_P | SPDT break-before-make | One mode only |
| K613 | DCI shunt 400 Ω | DPST-NO; current path + Kelvin sense | Selected range |
| K614 | DCI shunt 40 Ω | DPST-NO; current path + Kelvin sense | Selected range |
| K615 | DCI shunt 4 Ω | DPST-NO; current path + Kelvin sense | Selected range |
| K616 | DCI shunt 0.4 Ω | DPST-NO; current path + Kelvin sense | Selected range |
| K617 | DCI shunt 0.04 Ω | DPST-NO; current path + Kelvin sense | Selected range |

## 2. DCV divider tap ladder

The fixed 1 GΩ string is described in `docs/dcv-resistor-network-design.md`. K601–K604 connect exactly one tap to U401 ADA4530-1 pin 1 (+IN). The unselected tap contacts remain open. The ±200 mV and ±2 V ranges share K601.

The tap source impedance is high (hundreds of MΩ at the 0.4 tap), so the relay requires very high insulation resistance and extremely low leakage. A sealed reed relay is a candidate technology; exact MPN must be selected from verified data and bench characterization. Do not assume a general-purpose signal relay is suitable.

## 3. VZERO generation and selection

Use four precision resistor dividers from VMID_2V5 to AGND, one per distinct zero point:
- 40 kΩ / 60 kΩ -> 1.50 V
- 8 kΩ / 92 kΩ -> 2.30 V
- 1.6 kΩ / 98.4 kΩ -> 2.46 V
- 800 Ω / 99.2 kΩ -> 2.48 V

The ratio convention is Rtop from VMID_2V5 to VZERO and Rbottom from VZERO to AGND. Each divider total is 100 kΩ. K605–K608 select one divider output to the U403 high-impedance buffer input. U403 buffers the selected VZERO before it drives U402's 10 kΩ input resistor. The source impedance of the selected divider must not be allowed to load the gain network directly.

Use ratio-matched precision resistor networks or calibrate each VZERO level. Confirm U403 input common-mode, offset and settling.

## 4. Gain switching

Each gain relay uses two poles:
- Pole A connects the selected Rf resistor between U402 OUT and U402 −IN.
- Pole B connects the matching R4 resistor between VMID_2V5 and U402 +IN.

R1=R3=10 kΩ fixed. Select only one gain relay at a time:
- K609: Rf=R4=250 kΩ, G=25
- K610: Rf=R4=25 kΩ, G=2.5
- K611: Rf=R4=12.5 kΩ, G=1.25

Never close two gain relays simultaneously. During transition, stop ADC conversion and open the ADC mux. The op amp may temporarily lose its feedback path during break-before-make switching; keep the ADC disconnected until the new gain path is stable.

## 5. ADC mode selector

K612 is one physical SPDT break-before-make relay:
- Common -> ADC_IN_P / ADS1262 AIN6 pin 27
- Throw V -> DCV_OUT
- Throw I -> CURRENT_AMP_OUT
- ADC_IN_N -> VMID_2V5 / ADS1262 AIN7 pin 28 through the defined input network

One physical SPDT contact mechanism prevents both analog sources from being connected simultaneously. Firmware mode bits remain supplemental. K612 NC is CURRENT_OUT_FILT and NO is DCV_OUT; therefore the de-energized state selects DCI, not an open circuit. The SPDT provides a momentary break during transfer but has no stable all-open state. If a stable ADC-isolated state is required during range changes or power-down, add a separate normally-open series isolation relay or revise the selector topology. Verify break-before-make timing and contact bounce for the selected MPN.

## 6. DCI shunt selection

K613–K617 are DPST-NO relays: one pole selects the DCI current path and the second pole selects the matching Kelvin-sense high node. Both NO contacts for a range use one branch-high net. The current path must never parallel two shunts. The relay contacts for K616/K617 must be selected for continuous current and fault current with adequate margin, not merely a headline resistive switching rating.

Important: the previously considered Panasonic TX2SA-LT contact rating of 2 A is not accepted as the final 2 A range relay without thermal, continuous-current and fault-current derating analysis. Select a part with meaningful current margin and low contact resistance.

The current shunt Kelvin sense points must connect directly to the shunt terminals. Keep relay/contact/connector drops out of the Kelvin measurement where possible.

## 7. One-hot truth table

The table uses logical range codes. Exactly one row is active in each mode.

| Mode | Range | Tap relay | VZERO relay | Gain relay | DCI shunt relay | K612 |
|---|---|---|---|---|---|---|
| DCV | ±200 mV | K601 | K605 | K609 | None | V |
| DCV | ±2 V | K601 | K605 | K610 | None | V |
| DCV | ±20 V | K602 | K606 | K611 | None | V |
| DCV | ±100 V | K603 | K607 | K611 | None | V |
| DCV | ±200 V | K604 | K608 | K611 | None | V |
| DCI | ±200 µA | None | None | None | K613 | I |
| DCI | ±2 mA | None | None | None | K614 | I |
| DCI | ±20 mA | None | None | None | K615 | I |
| DCI | ±200 mA | None | None | None | K616 | I |
| DCI | ±2 A | None | None | None | K617 | I |

## 8. Hardware interlock requirements

- Hardware one-hot decode for K601–K604, K605–K608, K609–K611 and K613–K617.
- K612 must be a physical break-before-make selector; its unpowered state selects DCI through NC, so it is not an all-open disconnect.
- A global relay enable must default inactive with a hardware pull-down.
- All relay coils are single-coil, non-latching in the current baseline; obsolete SET/RESET pulse control is not used.
- MCU reset, brownout or watchdog reset must force relay enable inactive. K601–K608 NC throws are unconnected and the DPST-NO range relays open when de-energized; K612 is the exception and defaults to its DCI NC throw.
- During any range/mode transition: stop conversions, command the selector transfer and wait for K612 break-before-make plus contact settling, switch the range elements, wait for analog settling, then restart ADC and discard filter-settling samples. K612 cannot provide a sustained all-open state; add a separate isolation relay if that is required.
- DCI range changes require current removal or an upstream current-interrupt element.

## 9. Unresolved physical implementation

The contact truth table is now defined at the functional level, but the actual relay part numbers, footprints, pin numbers, coil driver circuits and exact one-hot decoder have not been released. These must be chosen after checking:
- insulation resistance and leakage for K601–K604;
- thermal EMF and low-level contact reliability for precision signal paths;
- contact resistance and current/temperature derating for K613–K617;
- coil current, pickup/dropout timing, polarity and suppression method;
- break-before-make behavior and contact bounce;
- fail-safe state after power loss and MCU reset.


## Rev C driver architecture notice (2026-12-24)

The contact allocation in this Rev B truth table remains the functional range mapping. Driver implementation is superseded by docs/range-switch-sheet06-connectivity-revC.md: normally-open, single-coil, non-latching relay baseline; 74HC595 serial expansion; ULN2803A sink drivers; hardware master disable and one-hot validation. Earlier latching relay/SET-RESET assumptions are no longer current. Exact relay MPNs and contact/coil pin numbers remain TBD.


## Rev C reconciliation

The current baseline for all K601–K617 is normally-open, single-coil, non-latching. The K612 conditional latching note and all SET/RESET coil requirements in earlier drafts are retired. The final selected relay datasheets must confirm the unpowered contact state, DC breaking behavior, coil suppression and contact timing.


## KiCad schematic contact-form reconciliation (2026-12-24)

- K601–K608 are represented as SPDT contacts; COM/NO are wired and NC is left unconnected, yielding an effectively open measurement path when de-energized.
- K609–K611 and K613–K617 are represented as DPST-NO; the DCI relays switch current and Kelvin-sense poles together.
- K612 is SPDT BBM with NC=DCI and NO=DCV. Its unpowered state is DCI-selected, not all-open. A separate series isolation relay is a release decision if a sustained disconnect state is required.
