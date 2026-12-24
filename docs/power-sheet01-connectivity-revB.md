# Sheet 01 — POWER Connectivity Specification, Revision B

Date: 2026-12-24  
Status: pin-level design specification; the KiCad page is still a functional draft and is not yet a symbol-and-wire schematic.

## 1. Rev B power architecture

The previous plan used TPS7A20 LDOs for both +3V3_D and +5V_RELAY from a nominal +5.5V auxiliary rail. That is revised: at the estimated 250mA digital load, a 5.5V-to-3.3V linear regulator would dissipate approximately 0.55W, creating an avoidable thermal burden in a small SOT-23 package. The new architecture uses dedicated buck regulators for digital and relay rails.

| Rail | Source | Regulator | Nominal load budget | Purpose |
|---|---|---|---:|---|
| +12V_IN | J1003 | — | Board input | Single positive input |
| +12V_PROT | F101/Q101/D101 | — | Depends on load | Reverse-polarity and transient-protected input |
| +12V_AFE | +12V_PROT | — | ADA4530-1 and analog circuitry requiring 12V | Direct protected input; no negative rail |
| +6V4_AUX | U101 TPS54302 | 1A design budget | Feeds LDO and point-of-load bucks |
| +5V_A | U102 TPS7A4700 | 300mA initial budget | Analog/ADC/op-amp supply | Low-noise post-regulated rail |
| +3V3_D | U103 TPS62162 | 500mA initial budget, 1A device | STM32, EEPROM, digital logic | Switching digital rail |
| +5V_RELAY | U104 TPS62163 | 300mA initial budget, 1A device | Relay coils/driver rail | Switching relay rail |

The +12V_AFE net is derived from +12V_PROT, not from the +6V4_AUX rail. Confirm the external +12V adapter tolerance and surge envelope against every connected device's absolute maximum ratings before release.

## 2. U101 — TPS54302DDCR, +12V to +6V4_AUX

Package: SOT-23-THN, 6-pin (DDC).  
Nominal switching frequency: 400kHz.  
The device is a synchronous buck with integrated MOSFETs and 3A nominal capability.

| Pin | Name | Connection |
|---:|---|---|
| 1 | GND | PGND_POWER ground return; Kelvin reference for FB divider |
| 2 | SW | L101 10uH to +6V4_AUX; keep switch node compact |
| 3 | VIN | +12V_PROT; C102/C103 local input capacitors to PGND_POWER |
| 4 | FB | R101/R102 divider midpoint |
| 5 | EN | Leave floating for always-enabled operation (internal pull-up); if shutdown control is added, use open-drain/open-collector and respect EN voltage limits |
| 6 | BOOT | C101 100nF between BOOT pin 6 and SW pin 2 |

Feedback calculation using nominal VFB=0.596V:
- R101 (top, +6V4_AUX to FB) = 100kΩ, 1%.
- R102 (bottom, FB to PGND_POWER) = 10.2kΩ, 1%.
- VOUT = 0.596 × (1 + 100k/10.2k) = 6.439V nominal.

The current TI DDC package pinout is GND=1, SW=2, VIN=3, FB=4, EN=5, BOOT=6. EN is internally biased to enable when left floating; never tie it directly to +12V because the recommended EN operating maximum is 5.5V. These are starting values; validate actual feedback reference, resistor tolerance, output tolerance, inductor ripple/current rating, loop stability, and transient response against the current TPS54302 datasheet. Select L101 saturation current with margin above peak inductor current. Initial capacitor population: C102/C103=10uF each at VIN; C104/C105=22uF each at output; exact dielectric, voltage derating, ESR and layout require verification.

## 3. U102 — TPS7A4700RGWT, low-noise +5V_A

Package: VQFN-20 (RGW), not a generic 20-pin symbol without exposed pad. The exact pin map is:

| Pin | Name | Connection |
|---:|---|---|
| 1,20 | OUT | +5V_A |
| 2,17,18,19 | NC | No connect |
| 3 | SENSE | Kelvin sense to +5V_A at output capacitor/load point |
| 4 | 6P4V2 | Float |
| 5 | 6P4V1 | Float |
| 6 | 3P2V | AGND |
| 7 | GND | AGND |
| 8 | 1P6V | Float |
| 9 | 0P8V | Float |
| 10 | 0P4V | AGND |
| 11 | 0P2V | Float |
| 12 | 0P1V | Float |
| 13 | EN | +6V4_AUX (always enabled after input rail present) |
| 14 | NR | C112=1uF to AGND |
| 15,16 | IN | +6V4_AUX |
| Exposed pad | Thermal pad | AGND copper plane, via array |

ANY-OUT equation: VOUT=1.4V + sum of grounded programming pins. For 5.0V, ground pin 6 (3.2V) and pin 10 (0.4V), giving 1.4+3.2+0.4=5.0V. Leave all other programming pins floating. Do not connect inactive programming pins to +6V4_AUX.

Place C110=10uF minimum close to pins 15/16 and C111=47uF close to pins 1/20; datasheet requires at least 1uF input and 10uF output and recommends 10uF input / 47uF output. Use suitable ceramic voltage derating. The device has a 1A capability; initial board budget is 300mA. At 300mA and 6.439V-to-5.0V, nominal dissipation is about 0.432W. Using 32.5°C/W gives an idealized junction rise of about 14°C, but actual thermal performance depends on PCB copper, vias, airflow and ambient temperature; verify on the final layout.

Important: TPS7A4700 is a post-regulator, not a precision reference. Its rail accuracy is not 100ppm; ADR4525 remains the measurement reference.

## 4. U103 — TPS62162DSGR, +3V3_D buck

Package: 8-pin WSON-8 (DSG), exposed thermal pad. Fixed 3.3V output variant.

| Pin | Name | Connection |
|---:|---|---|
| 1 | PGND | PGND_DIG power return |
| 2 | VIN | +6V4_AUX; C121=10uF close to pin |
| 3 | EN | +6V4_AUX through enable; may be controlled by system power sequencing if required |
| 4 | AGND | DGND quiet return; connect to exposed pad per datasheet layout |
| 5 | FB | AGND for fixed-output variant (verify exact Rev E recommendation) |
| 6 | VOS | +3V3_D sense at output capacitor/load |
| 7 | SW | L121=2.2uH to +3V3_D |
| 8 | PG | Optional open-drain power-good; if used pull up to +3V3_D with R121=100k; otherwise mark NC |

C122/C123=22uF total initial output capacitance; confirm effective capacitance after DC-bias derating. Use compact hot loop, keep SW copper small, place input/output capacitors adjacent to pins, and solder exposed pad to ground copper. 1A is the device capability, not the guaranteed board load; verify thermal performance.

## 5. U104 — TPS62163DSGR, +5V_RELAY buck

Package: 8-pin WSON-8 (DSG), fixed 5.0V output version.

| Pin | Name | Connection |
|---:|---|---|
| 1 | PGND | PGND_RELAY |
| 2 | VIN | +6V4_AUX; C131=10uF close to pin |
| 3 | EN | RELAY_POWER_GOOD gating / +6V4_AUX default enable as sequencing is finalized |
| 4 | AGND | DGND / quiet return at regulator; exposed pad to ground plane |
| 5 | FB | AGND for fixed-output variant |
| 6 | VOS | +5V_RELAY sense at output capacitor/load |
| 7 | SW | L131=2.2uH to +5V_RELAY |
| 8 | PG | Optional open-drain power-good; pull up to +3V3_D via R131=100k only if firmware monitoring is implemented; otherwise NC |

C132/C133=22uF total initial output capacitance; final inductor and capacitor choices must follow TPS6216x datasheet stability/current-ripple recommendations. Route relay coil currents and return directly to the relay power region; do not route them through AGND_REF or the electrometer guard region. Include bulk C604 near the relay bank after exact coil current and simultaneous-on policy are known.

## 6. Input protection and grounding

- J1003.1=+12V_IN; J1003.2=PGND.
- F101 in series with the positive input; Q101 reverse-polarity protection; D101 TVS from protected input to power return. Select exact ratings only after adapter tolerance, surge and fault-current envelope are specified.
- +12V_PROT feeds U101 VIN and +12V_AFE. Add local decoupling for the ADA4530-1 supply on the analog sheet.
- AGND, DGND and PGND_RELAY are functional return labels, not permission to split the ground plane into isolated islands. Use a continuous reference plane with controlled return-current paths and placement separation.
- Switching nodes U101/U103/U104 and their hot loops must be kept away from ADR4525, VMID, ADA4530 input/guard and high-value divider nodes.
- Do not connect USB VBUS to any power rail; USB is optional and VBUS is sense-only.

## 7. Rev B BOM deltas

| Ref | Previous | Rev B |
|---|---|---|
| U101 | TPS54302DDCR | Current baseline; +6.439V nominal from 100kΩ/10.2kΩ feedback |
| U102 | TPS7A4700RGWT | Current baseline; +5V_A via ANY-OUT pin 6+10 grounded |
| U103 | TPS62162DSGR | Current baseline; fixed +3.3V buck |
| U104 | TPS62163DSGR | Current baseline; fixed +5.0V buck |
| L121/C121/C122/C123 | Not assigned | Add digital buck power-stage passives |
| L131/C131/C132/C133 | Not assigned | Add relay buck power-stage passives |

## 8. Release blockers

1. Verify TPS54302DDCR pin map, feedback/UVLO resistor network and compensation-free topology in current datasheet; do not infer pins from a different package.
2. Complete U101 inductor saturation/ripple and capacitor derating calculation for the actual load profile.
3. Verify TPS62162/TPS62163 fixed-output FB pin handling, recommended inductor and effective output capacitance against the selected datasheet revision.
4. Confirm exact load budgets for +5V_A, +3V3_D and +5V_RELAY; relay current budget must use actual coil resistance and simultaneous-on worst case.
5. Confirm +12V adapter min/max, polarity, transient and short-circuit limits. +12V_AFE is direct protected input.
6. Validate conducted/radiated switching noise and ADC/reference noise with hardware measurements.
7. Assign verified KiCad symbols/footprints and then draw the actual pin-level schematic. This document does not mean the KiCad POWER page is complete.

## 9. Manufacturer references

- TI TPS54302: https://www.ti.com/product/TPS54302
- TI TPS7A4700: https://www.ti.com/product/TPS7A47
- TI TPS62162: https://www.ti.com/product/TPS62162
- TI TPS62163: https://www.ti.com/lit/ds/symlink/tps62162.pdf (TPS6216x family datasheet; confirm ordering suffix/package availability)


## Rev B electrical-value reconciliation (2026-12-24)

- U101 output is +6.439V nominal, not +6.2V; this follows VFB=0.596V, R101=100kΩ and R102=10.2kΩ.
- U102 is TPS7A4700RGWT; U103/U104 are TPS62162DSGR/TPS62163DSGR. Earlier TPS7A20 LDO placeholders are retired.
- At a 300mA +5V_A load, U102 nominal dissipation from 6.439V is approximately 0.432W, not 0.36W. The thermal rise estimate is board-dependent and requires validation.


## Schematic conversion Rev A reconciliation

- Protected input rail is named `+12V_AFE` throughout the schematic (the earlier `+12V_PROT` alias is retired); it feeds U101 VIN and the ADA4530-1 analog supply.
- All supply returns use the common `GND` net. PCB placement and copper routing must keep switching/relay return currents away from the precision reference and high-impedance input region.
- U103 PG is left NC because no MCU status input is allocated; its optional pull-up R121 is removed. U104 PG is pulled up by R131 and drives `RELAY_POWER_GOOD`; U104 EN is tied to `+6V4_AUX`.
