# Precision DMM 6.5 — Electrical Design Refinement Rev B

Date: 2026-12-27  
Branch: `schematic-conversion`  
Status: engineering review note; **not a fabrication release**

## 1. Scope and decision

This revision starts the electrical-design closure after the ten-sheet KiCad conversion. It records calculations, design constraints and corrections that must be reflected in the next schematic/BOM revision. It does not claim that the instrument meets 100 ppm yet.

Priority order:
1. Close DC current input range accuracy, common-mode and protection.
2. Close DC voltage input impedance, divider ratio and protection loading.
3. Close reference/ADC drive and sampling configuration.
4. Replace logical relay interlock with a real fail-safe circuit and select relay MPNs.
5. Make symbol electrical pin types and footprints datasheet-accurate, then rerun ERC.

## 2. DCI: five ranges and bidirectional operation

### 2.1 Range arithmetic

The existing shunts are selected to produce 80 mV at each positive or negative full-scale current:

| Range | Shunt | Full-scale drop | Shunt dissipation at FS |
|---:|---:|---:|---:|
| 200 µA | 400 Ω | 80 mV | 16 µW |
| 2 mA | 40 Ω | 80 mV | 160 µW |
| 20 mA | 4 Ω | 80 mV | 1.6 mW |
| 200 mA | 0.4 Ω | 80 mV | 16 mW |
| 2 A | 0.04 Ω | 80 mV | 160 mW |

For INA190A1 (gain = 25 V/V), with REF = 2.5 V:
- (V_{OUT}=V_{REF}+25(V_{IN+}-V_{IN-}))
- At +FS: 2.5 V + 2.0 V = 4.5 V.
- At −FS: 2.5 V − 2.0 V = 0.5 V.
- At zero current: nominally 2.5 V.

This is compatible with a 5 V analog supply in principle, with 0.5 V nominal output headroom at both ends. Verify worst-case output swing, REF drive, input common-mode and ADC input range against the selected datasheet revision and actual load.

### 2.2 Critical limitation: floating is not isolated

INA190 supports bidirectional sensing by biasing REF to a midscale voltage, but its input common-mode operating range is approximately −0.2 V to +40 V relative to device ground. Thus:
- The sign of measured current is represented by the differential shunt voltage.
- The DCI terminals are not galvanically isolated from instrument ground.
- The DCI common-mode voltage must remain inside the INA190 range in all normal and fault conditions.
- Do not connect an arbitrary negative or high-side floating source without checking the common-mode envelope.
- If true isolated floating measurement is required, replace this architecture with an isolated measurement front end or isolated ADC/power domain.

TI INA190 product/datasheet references: https://www.ti.com/product/INA190 and https://www.ti.com/lit/ds/symlink/ina190.pdf

### 2.3 Accuracy implications

TI specifies INA190A1 gain error up to approximately ±0.2% (2000 ppm), input offset up to ±15 µV, and gain drift up to 7 ppm/°C (check the exact ordering code and temperature grade). At an 80 mV full-scale shunt drop:
- 15 µV input offset corresponds to 187.5 ppm of full scale before offset calibration.
- 0.2% gain error is 2000 ppm before gain calibration.
- 7 ppm/°C gain drift alone consumes 70 ppm for a 10°C change from calibration temperature.

Therefore the present DCI front end cannot be signed off at 100 ppm without a per-range calibration strategy and thermal characterization. A two-point (zero + positive/negative span) calibration per range is the minimum practical starting point; validate residual error at intermediate points and across temperature. Consider a lower-gain-error amplifier or a direct ADC shunt measurement if the 100 ppm target must be guaranteed without frequent calibration.

### 2.4 DCI circuit changes required

- Keep Kelvin sense paths separate from the 2 A current copper until the amplifier input pins.
- Route each shunt as a true four-terminal element; do not sense from relay/current-carrying copper.
- Specify 0.04 Ω shunt at minimum 0.5 W class as an initial thermal margin (160 mW calculated), then validate board temperature rise, TCR and pulse rating. This is a design target, not a final part selection.
- Specify shunt TCR, power coefficient, long-term stability and thermal EMF; use low-thermal-EMF copper-alloy/relay/contact strategy.
- Check INA190 input bias current and leakage effects on the 400 Ω range.
- Ensure relay contact resistance does not become part of the Kelvin sense path.
- Add a defined overcurrent/fault path and fuse coordination. Fuse resistance and fuse temperature coefficient must be included in burden-voltage analysis.
- Document the permitted DCI common-mode range on the front panel/manual until isolation is redesigned.

## 3. DCV: input impedance and divider audit

### 3.1 Intended 10 MΩ input

The current concept uses a 1 GΩ high-voltage divider in parallel with a nominal 10.0909 MΩ input branch, plus the 10 kΩ series protection string (10 × 1 kΩ). Recalculation gives:

`1 GΩ || 10.0909 MΩ = 9.99009099 MΩ`

If (and only if) the 10 kΩ string is in series with this complete parallel network at the input terminal, then:

`RIN = 9.99009099 MΩ + 0.010 MΩ = 10.00009099 MΩ`

That is approximately +9.1 ppm from the nominal 10 MΩ, so the existing nominal values appear deliberately chosen to compensate the 10 kΩ series string. **Do not change R411 to 101.01 kΩ** without first checking the exact schematic topology; doing so would make the total input resistance about 10.010 MΩ if the 10 kΩ string remains in series.

The remaining task is to verify that the 10 kΩ protection string is truly in series with the complete 1 GΩ || 10.0909 MΩ network, and then calculate the worst-case tolerance using the actual resistor tolerances, voltage coefficients, temperature coefficients, fuse/contact resistance and protection layout. Nominal arithmetic alone does not establish the 10 MΩ specification.

### 3.2 Divider taps

The 1 GΩ string and selected taps produce the following ideal ratios around VMID:
- 600 MΩ / 1 GΩ tap: lower fraction 0.4 (for the ±200 mV and ±2 V paths, depending on following gain).
- 920 MΩ / 1 GΩ tap: lower fraction 0.08.
- 984 MΩ / 1 GΩ tap: lower fraction 0.016.
- 992 MΩ / 1 GΩ tap: lower fraction 0.008.

For each range, verify the actual tap equation using the full loading network, relay leakage, ADA4530 input bias/leakage, PCB surface leakage, resistor voltage coefficient and protection network. Do not assume the ideal unloaded ratio survives the connected 10 MΩ loading branch.

### 3.3 High-impedance construction rules

- Select series resistor elements with individually adequate working-voltage and overload/pulse ratings; a string total voltage rating is not sufficient.
- Use matched low-TCR parts where ratios matter; characterize voltage coefficient at the actual element voltage.
- Keep the ADA4530 input node extremely short, guarded on both sides/layers where practical, and physically separated from relay coil, MCU, display and switching-regulator nets.
- Clean and qualify the high-impedance region; specify solder-mask, coating, board material, cleanliness and humidity controls.
- Do not place ordinary TVS/Schottky clamps directly on the electrometer input unless their leakage over temperature is proven acceptable.
- Evaluate relay open-contact leakage, insulation resistance and switching charge injection.

## 4. Reference and ADC closure

### 4.1 ADS1262 pin map and decoupling

The ADS1262 pin numbering used in the current schematic is consistent with TI's device pinout. In particular, REFOUT is pin 8, START is pin 9, BYPASS is pin 17, DGND pin 18 and DVDD pin 19. The 4.7 nF CAPP-CAPN capacitor and BYPASS capacitor must be placed close to the IC. TI's datasheet also shows 47 Ω source-series resistors on digital interface lines as an SI option; retain these as tuneable positions rather than treating 47 Ω as mandatory for every board.

TI datasheet: https://www.ti.com/lit/ds/symlink/ads1262.pdf

### 4.2 Sampling mode must be explicitly frozen

A measured DRDY falling-edge interval of 250 ms means a 4 Hz DRDY event rate at the pin. It does not by itself prove the ADC modulator/data-rate setting, conversion mode, digital filter latency, or whether START is held high, pulsed, or controlled by firmware. The next schematic revision must keep START under MCU control with a defined default state, and the firmware specification must record:
- ADS1262 clock source and frequency.
- ADC1 data-rate register setting and digital filter.
- Continuous-conversion versus pulse-conversion mode.
- START pin level/timing and command sequencing.
- DRDY edge-to-SPI-read timing and data-ready handling.
- Settling/discard count after range relay changes.

Do not infer ADC effective sample rate from the 250 ms observation alone.

## 5. Power tree review

The TPS7A4700 ANY-OUT programming is additive to its 1.4 V base output. Grounding pin 6 (3.2 V contribution) and pin 10 (0.4 V contribution) gives 1.4 + 3.2 + 0.4 = 5.0 V nominal. Confirm that the schematic uses these exact physical pins and that all other ANY-OUT pins are left open as required. TI datasheet: https://www.ti.com/lit/ds/symlink/tps7a47.pdf

For TPS54302, the 0.596 V typical FB reference is appropriate for calculating the nominal feedback divider, but resistor tolerance, FB input current, switching ripple and output loading still require validation. The EN pin must not be driven above its absolute maximum; use the intended enable threshold network or the documented always-on connection, not an unreviewed direct VIN tie.

## 6. Relay control: required fail-safe architecture

The current U607 symbol is a placeholder, not a completed safety interlock. Before assigning relay footprints:
- Define mutually exclusive states: POWER_UP, IDLE/ALL_OPEN, DCV, DCI, FAULT.
- Define a hardware one-hot condition for each relay bank; invalid multi-hot combinations must disable coil drive.
- Add a hardware master enable with a physical pull-down/pull-up state that leaves all coils de-energized during MCU reset, brownout and unpowered conditions.
- Gate the ULN2803A inputs or its supply/enable path with a real logic implementation; do not rely on firmware alone.
- Add a break-before-make sequencing interval: disable old bank, wait for relay release, update shift registers, latch new state, energize new bank, wait for contact settling, then enable ADC conversion.
- Add readback or a fault-detection strategy for relay state where practical.
- Revisit K612: its present NC=DCI / NO=DCV arrangement selects DCI when unpowered. If safe idle requires the ADC disconnected from both front ends, add a separate normally-open isolation relay or redesign K612 to provide a true all-open idle state.
- Select relays by contact form, coil voltage/current, operate/release time, contact resistance, insulation resistance, thermal EMF, life, footprint and exact pin numbering.

## 7. Symbol/ERC and footprint audit

The current custom library uses generic block symbols. The next revision must assign pin electrical types from the actual device pin functions:
- supply inputs: power input;
- supply outputs and regulator outputs: power output;
- analog/digital signal inputs: input;
- push-pull outputs: output;
- open-drain/open-collector outputs: open collector/open emitter as appropriate;
- passive resistor/capacitor/inductor/relay contacts: passive;
- NC pins: explicitly marked no-connect only when the datasheet confirms NC.
Do not silence ERC by setting every pin to passive or power. Preserve genuine power-conflict and unconnected-input diagnostics. For multi-function pins, use the electrical behavior in the selected operating mode.

Footprints must be selected from the exact ordered MPN/package, not only the family name. Priority items: ADS1262 TSSOP-28, STM32G474RET6 LQFP-64, TPS7A4700 RGW/VQFN, INA190 DDF package, high-voltage resistor chain, four-terminal shunts, relays, USB-C and the exact TFT connector/module.

## 8. Immediate revision-B checklist

| ID | Action | Release gate |
|---|---|---|
| DCI-01 | Confirm INA190A1 package/pinout and output headroom at 0.5–4.5 V | Schematic/BOM |
| DCI-02 | Document DCI common-mode limits; decide whether true isolation is required | System spec |
| DCI-03 | Add per-range zero/span calibration and temperature characterization | Firmware/test plan |
| DCI-04 | Freeze four-terminal shunt MPNs, TCR, power and thermal design | BOM/PCB |
| DCV-01 | Reconcile 10 kΩ protection string with 10 MΩ input impedance | Schematic/calculation |
| DCV-02 | Recalculate loaded divider ratios including 10 MΩ branch and relay leakage | Calculation |
| ADC-01 | Record ADS1262 START state, clock, data rate, filter and relay settling sequence | Firmware/test plan |
| PWR-01 | Verify TPS7A4700 ANY-OUT physical pins and layout | Schematic/PCB |
| REL-01 | Replace U607 placeholder with a real fail-safe one-hot interlock | Schematic |
| REL-02 | Decide K612 safe unpowered state / all-open requirement | Schematic |
| ERC-01 | Assign datasheet-accurate pin electrical types and footprints | ERC |
| PCB-01 | Complete creepage, clearance, guard, thermal and high-current routing rules | PCB/DRC |

## 9. Engineering release statement

This revision is a design-review baseline only. It does not certify 100 ppm accuracy, galvanic isolation, CAT/mains safety, ±200 V safety rating, 2 A continuous thermal capability, or manufacturing readiness. Those require exact component selection, calculations, calibration, prototype measurements and formal review.


## 10. Implemented in the KiCad branch after this review

The following limited Rev B edits have now been committed to `schematic-conversion`:
- The DCI sheet's embedded INA190 symbol and shared custom library symbol now use explicit pin electrical types: VS/GND power inputs, ENABLE/REF/IN+/IN− inputs, OUT output, and pin 6 no-connect.
- U501 instance footprint field is set to `Package_TO_SOT_SMD:SOT-23-8` for INA190A1IDDFR. Confirm package drawing and pin-1 orientation before PCB release.
- DCI sheet title block is updated to electrical review Rev B and the non-isolated input common-mode limitation is printed on the sheet.
- BOM U501 row now records the DDF SOT-23-8 footprint; 2 A shunt row records 160 mW full-scale dissipation and a provisional >=0.5 W rating target with TCR/thermal qualification.

**Validation status:** These file edits have been committed, but a new KiCad CLI ERC/netlist/PDF run has not yet been completed for this commit. Do not treat the prior Rev A CI ERC result as validation of these Rev B edits.