# DCI Input and Shunt Network — Revision A

## 1. Architecture

U501 is INA190A1 in the DDF 8-pin package, nominal gain 25 V/V. It measures the Kelvin voltage across the selected current shunt. REF is driven from VMID_2V5 so positive and negative current map around 2.5 V.

`VOUT = VMID_2V5 + 25 × (VIN+ - VIN−)`

With 80 mV full-scale shunt voltage:
- positive full scale: 2.5 V + 2.0 V = 4.5 V
- zero current: 2.5 V
- negative full scale: 2.5 V - 2.0 V = 0.5 V

This is a signal-level floating-return arrangement only. It is not galvanically isolated. INA190 common-mode range is −0.2 V to +40 V relative to its GND pin; the DCI terminals must remain within this range in every operating and fault condition. If the intended DCI terminals can float outside this range, use an isolated current-sense architecture instead.

## 2. INA190A1IDDFR pin schedule

| Pin | Signal | Connection |
|---:|---|---|
| 1 | VS | +5V_A |
| 2 | ENABLE | CURRENT_AMP_EN; 100 kΩ pull-down to AGND for default-off |
| 3 | REF | VMID_2V5 |
| 4 | GND | AGND |
| 5 | OUT | CURRENT_AMP_OUT, then 100 Ω series resistor to ADC mux |
| 6 | NC | No connect |
| 7 | IN+ | SHUNT_KELVIN_HI |
| 8 | IN− | SHUNT_KELVIN_LO |

Place a 100 nF bypass capacitor directly between VS and GND. Add local bulk capacitance as required by rail impedance. Keep the Kelvin input traces short, symmetric and away from the load-current copper. Do not route load current through the amplifier input pads.

## 3. Shunt values for 80 mV full scale

`RSHUNT = 80 mV / IFS`

`PSHUNT = IFS² × RSHUNT = IFS × 80 mV`

| Range | Shunt | Full-scale drop | Full-scale power |
|---|---:|---:|---:|
| ±200 µA | 400 Ω | 80 mV | 16 µW |
| ±2 mA | 40 Ω | 80 mV | 160 µW |
| ±20 mA | 4 Ω | 80 mV | 1.6 mW |
| ±200 mA | 0.4 Ω | 80 mV | 16 mW |
| ±2 A | 0.04 Ω | 80 mV | 160 mW |

The 2 A shunt should be a four-terminal low-TCR part with substantial thermal margin. A 1–2 W package is an initial selection target, not a completed thermal qualification. Calculate temperature rise on the actual PCB and enclosure.

## 4. Burden voltage and input path

The nominal shunt burden is 80 mV at full scale for every range. Add the burden from:
- relay contact resistance;
- connector contact resistance;
- PCB copper and vias;
- fuse and protection elements;
- current path wiring.

The 2 A range is especially sensitive to contact and copper resistance. Kelvin sense points must be located directly at the shunt terminals, not beyond relay or connector drops unless those drops are intentionally included in the burden specification.

## 5. Range selection and safe switching

Each range selects one shunt using a dedicated low-thermal-EMF relay path. The range network must not parallel two shunts. The current path must be opened before changing shunt; do not switch while load current is flowing.

Recommended sequence:
1. Require current to be zero or safely interrupt the input path.
2. Stop ADC conversions and open the ADC mux.
3. Open the current path relay.
4. Change shunt selection.
5. Allow relay contact and amplifier settling.
6. Reconnect the current path.
7. Wait for ADC filter settling and discard initial samples.
8. Resume measurement.

Hardware must prevent two shunt branches from being selected at once.

## 6. Accuracy implications

INA190A1 has a specified gain error and offset; the shunt tolerance/TCR, relay thermal EMF, Kelvin layout, ADC reference, ADC linearity and calibration residual all contribute. The device's gain error alone is larger than 100 ppm, so a 100 ppm overall DCI accuracy claim cannot be made from nominal component values. Per-range calibration is mandatory, and the temperature-dependent residual must be measured.

## 7. Open issues

1. Confirm whether DCI common-mode is guaranteed to stay within −0.2 V to +40 V relative to AGND.
2. If not, redesign with galvanic isolation; the present circuit does not provide isolation.
3. Select exact four-terminal shunt MPNs, tolerances, TCR and power ratings.
4. Select relay contact material and verify thermal EMF, low-level contact reliability and current rating.
5. Determine maximum burden voltage including all path components.
6. Verify current-source compliance and overload protection.
7. Define calibration and acceptance limits for each range.
