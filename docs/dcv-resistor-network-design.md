# DCV Input Divider — Resistor String Design, Revision A

## 1. Design intent

The DCV input target is 10 MΩ for all five ranges. The proposed architecture combines:
- a fixed 1.000 GΩ precision divider string from DCV_HI to VMID_2V5, with selectable taps;
- a nominal 10.101 MΩ input resistor from DCV_HI to DCV_LO;
- DCV_LO referenced to AGND in this revision (therefore DCV is not galvanically isolated);
- ADA4530-1 high-impedance buffer at the selected divider tap.

The 10.101 MΩ input resistor is a parallel input path. The divider string itself contributes approximately 1 GΩ from the input to the low-impedance VMID source. The parallel equivalent is approximately 10.000 MΩ:

`RIN = 10.101 MΩ || 1.000 GΩ ≈ 10.000 MΩ`

Use the exact nominal resistor value only as a starting point. The final calibrated input impedance must account for resistor tolerance, reference output impedance, relay leakage and PCB surface leakage.

## 2. Fixed 1 GΩ ladder with selectable taps

Use a single series string from DCV_HI down to VMID_2V5. Total nominal resistance is 1.000 GΩ. The selected tap is measured by U401 ADA4530-1, whose input loading is intended to be negligible.

| Tap / range | Resistance from DCV_HI to tap (RT) | Resistance from tap to VMID (RB) | K = RB / 1 GΩ |
|---|---:|---:|---:|
| ±200 mV | 600 MΩ | 400 MΩ | 0.400 |
| ±2 V | 600 MΩ | 400 MΩ | 0.400 |
| ±20 V | 920 MΩ | 80 MΩ | 0.080 |
| ±100 V | 984 MΩ | 16 MΩ | 0.016 |
| ±200 V | 992 MΩ | 8 MΩ | 0.008 |

This can be implemented as a monotonic resistor string with tap points:
- DCV_HI to 600 MΩ node: 600 MΩ
- 600 MΩ node to 920 MΩ node: 320 MΩ
- 920 MΩ node to 984 MΩ node: 64 MΩ
- 984 MΩ node to 992 MΩ node: 8 MΩ
- 992 MΩ node to VMID_2V5: 8 MΩ

The ±200 mV and ±2 V ranges share the same divider tap and use different downstream gain settings.

## 3. Example series segmentation (not final MPN selection)

For voltage sharing and practical component availability, split high-value sections into multiple series resistors. Example starting partitions:

| Ladder section | Total | Example segmentation |
|---|---:|---|
| Top section | 600 MΩ | 6 × 100 MΩ |
| Next section | 320 MΩ | 4 × 80 MΩ |
| Next section | 64 MΩ | 4 × 16 MΩ |
| Next section | 8 MΩ | 1 × 8 MΩ |
| Bottom section | 8 MΩ | 1 × 8 MΩ |

The final resistor MPNs must be selected for resistance tolerance, TCR, voltage coefficient, maximum working voltage, pulse rating, humidity behavior and long-term stability. The segmentation above is a ratio topology example, not an approved procurement BOM.

## 4. Transfer function

With RT between DCV_HI and the tap and RB between the tap and VMID_2V5:

`Vtap = VMID_2V5 + K × (VIN - VMID_2V5)`

At VIN = 0 V and VMID = 2.5 V:
- K=0.4 -> Vtap=1.50 V
- K=0.08 -> Vtap=2.30 V
- K=0.016 -> Vtap=2.46 V
- K=0.008 -> Vtap=2.48 V

For full-scale input, the nominal tap ranges are:

| Range | Negative full scale | Zero | Positive full scale |
|---|---:|---:|---:|
| ±200 mV | 1.42 V | 1.50 V | 1.58 V |
| ±2 V | 0.70 V | 1.50 V | 2.30 V |
| ±20 V | 0.70 V | 2.30 V | 3.90 V |
| ±100 V | 0.86 V | 2.46 V | 4.06 V |
| ±200 V | 0.88 V | 2.48 V | 4.08 V |

The downstream AD8628 stage is intended to map each selected range to approximately 0.5 V to 4.5 V, centered at 2.5 V. Confirm exact amplifier headroom, output loading and resistor ratios with the final circuit.

## 5. Input impedance calculation

The nominal input resistor is selected as 10.101 MΩ across DCV_HI/DCV_LO. The divider string presents approximately 1 GΩ from DCV_HI to the buffered VMID node. Their parallel combination is approximately 10.000 MΩ.

The 10.101 MΩ resistor dissipates approximately:
- 0.40 µW at 2 V input;
- 39.6 µW at 20 V input;
- 0.99 mW at 100 V input;
- 3.96 mW at 200 V input.

Use an adequately voltage-rated series chain if the single resistor's working-voltage rating is insufficient. The effective input impedance must be measured on the assembled instrument for every range.

## 6. High-impedance PCB requirements

- Put U401 adjacent to the divider tap selector.
- Surround the sensitive tap and U401 input trace with the ADA4530-1 driven guard.
- Keep solder mask openings, contamination, flux residue, fingerprints and silkscreen away from the high-impedance node.
- Use a clean, controlled assembly process and specify post-wash inspection.
- Keep relay coil currents, TFT backlight currents, switch-node copper and digital clocks away from the guarded region.
- Select relays for very low off-state leakage and stable thermal EMF; characterize the actual device.
- Use a humidity/temperature test to quantify leakage drift.
- Do not connect guard to AGND; guard is driven by the ADA4530-1 guard output.

## 7. High-voltage safety limitation

At ±200 V, the resistor string and all input components must be checked for continuous working voltage, transient voltage, power, creepage, clearance, pollution degree, enclosure and fuse coordination. This design is for protected low-energy laboratory DC only. It is not a mains measurement input and has no CAT rating.

## 8. Open issues before schematic freeze

1. Final 10.101 MΩ input resistor implementation and voltage rating.
2. Exact 1 GΩ string resistor MPNs and voltage coefficient characterization.
3. Relay tap selector pole count, leakage and break-before-make behavior.
4. Whether VMID buffer can source/sink divider current and remain stable with the total distributed load.
5. Exact DCV protection arrangement and its leakage contribution.
6. End-to-end input impedance measurement procedure and acceptance limit.
