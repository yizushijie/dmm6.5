# Hardware Release Checklist

## Schematic and electrical checks

- [ ] Ten schematic pages contain real component symbols, pin numbers, wires, labels and power symbols.
- [ ] ADS1262 exact package pinout and pin electrical types verified against current datasheet.
- [ ] DCV and DCI share ADC_IN_P only through a mutually exclusive selector.
- [ ] ADC_IN_N is consistently defined as VMID_2V5 for measurement path.
- [ ] VREF_2V5 and VMID_2V5 are distinct buffered nets.
- [ ] All power pins, exposed pads and NC pins handled per datasheet.
- [ ] Relay matrix truth table covers all five DCV and five DCI ranges.
- [ ] Hardware interlock prevents simultaneous DCV/DCI mux closure.
- [ ] DCI shunt Kelvin connections and current paths are unambiguous.
- [ ] USB-C CC resistors and VBUS handling verified.
- [ ] ERC run and all warnings reviewed.

## PCB checks

- [ ] High-impedance input node has guard ring and clean keepout.
- [ ] No solder mask contamination, flux residue or silkscreen under critical high-Z nodes.
- [ ] Reference and ADC placed away from relay coils, TFT backlight and switching regulator.
- [ ] AGND/DGND strategy uses controlled return paths and continuous reference plane where appropriate.
- [ ] Kelvin shunt routing is symmetric and separate from load-current copper.
- [ ] Creepage/clearance and resistor voltage sharing reviewed for 200 V DC.
- [ ] Connector, fuse and protection ratings verified.
- [ ] DRC run and all violations reviewed.

## Bench validation

- [ ] Power-up sequencing and rail transient test.
- [ ] Reference noise, drift and warm-up test.
- [ ] ADC noise, linearity and DRDY/SPI timing test.
- [ ] DCV input impedance measurement for every range.
- [ ] DCV gain, offset, linearity and polarity test for every range.
- [ ] DCI burden voltage, shunt heating and gain test for every range.
- [ ] Relay thermal EMF, contact repeatability and switching endurance test.
- [ ] Overload recovery and protection behavior test.
- [ ] Temperature characterization and multi-point calibration.
- [ ] Final uncertainty budget supports published specification.

## Safety

The ±200 V input is limited to protected, low-energy laboratory DC measurement. This design is not rated for mains, CAT II/III/IV or other hazardous installation measurement. A qualified safety review is required before any hazardous-voltage use.
