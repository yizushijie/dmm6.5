# 100 ppm Accuracy Budget and Calibration Plan

## Status

100 ppm (0.01%) is a design target, not a demonstrated specification. The current component architecture and initial tolerance figures do not prove this target. The instrument must be calibrated and verified across range, temperature, warm-up and input polarity.

## Error contributors to quantify

| Contributor | Initial allocation | Verification required |
|---|---:|---|
| DCV divider ratio | 20 ppm | Ratio calibration, TCR tracking, voltage coefficient, humidity |
| U401 input buffer | 10 ppm | Offset, bias/leakage, drift, settling |
| U402 gain/offset stage | 15 ppm | Gain resistor ratio, offset, drift, common-mode behavior |
| Relay thermal EMF/contact effects | 10 ppm | Polarity reversal and repeated switching tests |
| Protection and PCB leakage | 10 ppm | Guarding, cleanliness, humidity and voltage tests |
| Temperature drift | 15 ppm | Thermal chamber or controlled temperature sweep |
| Calibration residual | 10 ppm | Traceable multi-point calibration |
| Engineering margin | 10 ppm | Reserved |
| **Total allocation** | **100 ppm** | Not yet validated |

This is an allocation table, not a statistically valid uncertainty combination. Determine whether the product specification is a worst-case limit or a confidence-level uncertainty. For RSS analysis, use independent standard uncertainties and state coverage factor; for guaranteed maximum error, use conservative worst-case bounds.

## Reference limitation

ADR4525B initial accuracy is not sufficient by itself to claim 100 ppm absolute accuracy without calibration. The reference's temperature coefficient, long-term drift, load regulation, noise, thermal gradients and buffer error must be included. Do not confuse reference initial tolerance with system post-calibration accuracy.

## Recommended calibration flow

1. Warm up the instrument for a specified and repeatable interval.
2. Calibrate each DCV range at zero, negative full-scale, negative half-scale, positive half-scale and positive full-scale using a traceable source.
3. Calibrate each DCI range using a traceable current source or a voltage source plus calibrated series standard, while accounting for burden voltage.
4. Store per-range offset and gain coefficients with version, CRC and calibration metadata in EEPROM.
5. Verify intermediate points not used for fitting to expose nonlinearity.
6. Repeat at the minimum, nominal and maximum specified operating temperatures.
7. Perform polarity reversal and relay cycling checks to expose thermal EMF and contact repeatability.
8. Re-run after enclosure assembly; airflow and thermal gradients change the result.

## Firmware correction model

For each range, begin with a two-point affine correction:

`Corrected = (Raw - OffsetCode) * GainFactor`

Use multi-point correction only if measured residuals show repeatable nonlinearity and the additional model is justified. Preserve raw ADC codes and calibration metadata for diagnostics.

## Acceptance criteria to define

- Accuracy limit per range and temperature.
- Warm-up time.
- Integration time / sample rate.
- Noise and peak-to-peak stability.
- Input impedance tolerance.
- DCI burden voltage maximum.
- Overload recovery and zero return.
- Calibration uncertainty and traceability.

Do not publish a 100 ppm specification until the full verification report passes.
