# KiCad schematic conversion — Revision A

Date: 2026-12-24  
Branch: `schematic-conversion`  
Project: `Precision_DMM_6_5`

## 1. Conversion result

The previous text-only sheet drafts have been replaced on this branch with ten hierarchical KiCad schematic pages containing placed symbol instances, pin numbers, pin names, wire stubs, global net labels and explicit no-connect markers.

A project-local symbol library is provided at `symbols/DMM_Custom.kicad_sym`, registered by `sym-lib-table`. The symbols are custom KiCad symbols whose pin numbers/names follow the current page specifications. The current ten pages contain 199 symbol instances, 667 wire stubs, 678 global labels and 91 explicit no-connect markers. They are intentionally simple block-style symbols rather than imported vendor artwork; this keeps pin identity and global-net connectivity explicit while the design is being reconciled.

| Sheet | Page | Main populated symbols |
|---|---:|---|
| 01 POWER | 2 | TPS54302, TPS7A4700, TPS62162, TPS62163, input protection, inductors, feedback and bypass passives |
| 02 REFERENCE | 3 | ADR4525BRZ, two OPA388 buffers, reference capacitors and monitor resistor |
| 03 ADC | 4 | ADS1262, PGA/reference bypass, SPI series resistors and reset/CS/START resistors |
| 04 DCV INPUT | 5 | ADA4530-1, two AD8628, 1GΩ divider string, 10.0909MΩ branch, VZERO and gain networks |
| 05 DCI INPUT | 6 | INA190A1, five shunts, Kelvin sense labels and output filter |
| 06 RANGE SWITCH | 7 | Three 74HC595, three ULN2803A, K601–K617 relay placeholders, relay pull-up/bypass and interlock placeholder |
| 07 MCU | 8 | Full 64-pin STM32G474RET6 LQFP pin map, 24LC256, clock, reset, EEPROM pull-ups and bypass |
| 08 DISPLAY | 9 | ILI9341-compatible TFT module, AO3400A conditional backlight switch and bypass |
| 09 PROTECTION | 10 | DCV fuse/10-resistor string, DCI fuse, reserved low-leakage/ADC clamp positions |
| 10 CONNECTORS | 11 | DCV/DCI/+12V terminals, optional USB-C, SWD and TFT headers |

## 2. Important cross-sheet connections

- `+12V_IN` and `PGND_POWER`: J1003 → input protection/power tree.
- `+12V_PROT` is aliased to `+12V_AFE` for the ADA4530-1 front end.
- `+5V_A`, `+3V3_D`, `+5V_RELAY` are global supply labels.
- `REF_RAW` feeds two independent OPA388 buffers; U202 output is `VREF_BUF_RAW`, through R202 (0Ω tuning/isolation position) to `VREF_2V5`; `VMID_2V5` remains independent.
- ADS1262 AIN0/AIN1 use the external reference; AIN6/AIN7 are the measurement differential input. K612 routes the selected signal through R903 to AIN6; R904 feeds VMID_2V5 to AIN7. R903/R904 are DNP placeholders pending settling/noise review.
- MCU SPI1-side nets use `SPI1_SCK_MCU`, `SPI1_MOSI_MCU`, `SPI1_MISO_MCU` and `MCU_ADC_DRDY`, separated from ADC-side nets by the designated series-resistor positions. TFT SPI has optional DNP R803–R805 damping positions.
- EEPROM is on PC8/PC9 I2C3; PB8-BOOT0 is reserved.
- K601–K617 coil drivers and relay contact pins are represented by logical global nets across pages 04/05/06.
- DCI shunt high terminals have separate current and Kelvin-sense relay contacts; low side returns to DCI_LO/SHUNT_KELVIN_LO.

## 3. Known limitations — not a fabrication release

1. **KiCad CLI validation is pending.** The schematic files have been checked for balanced S-expressions, embedded symbol definitions and instance-pin-count consistency, but have not yet been opened/exported by KiCad CLI in this environment. The added GitHub Actions workflow will perform netlist/PDF export and generate an ERC report.
2. Custom symbol electrical pin types are currently mostly `unspecified`. The symbol pin numbers/names are present, but ERC electrical-type diagnostics are not yet authoritative. Replace/upgrade these with vendor symbols and accurate pin electrical types before final ERC sign-off.
3. Relay symbols K601–K617 are logical contact/coil placeholders. Physical pin numbering, coil voltage/current, contact ratings, DPST/DPDT topology, insulation and footprints remain TBD. In particular, verify K612's power-off NC/NO state against the intended default measurement mode.
4. U607 is a hardware one-hot/mode/power-good interlock placeholder, not a selected logic IC or completed discrete gate network. The interlock circuit must be designed before the relay page is considered complete.
5. Q101 reverse-polarity MOSFET gate network and D101 TVS selection are placeholders. Do not manufacture the power input stage until the protection topology and ratings are frozen.
6. USB-C symbol is a logical abstraction of duplicate receptacle contacts; verify exact connector pinout, CC, ESD, VBUS divider and shield connections.
7. TFT module and J801 are provisional. Confirm exact module pinout, supply, level shifting, backlight topology and connector footprint.
8. DCV high-voltage resistors and DCI Kelvin shunts intentionally have blank footprints until exact parts are selected. Do not assign generic 0603 footprints to these positions.
9. Ground labels AGND, AGND_REF, DGND, VSSA, PGND_DIG and PGND_RELAY still require a documented star/net-tie/continuous-plane policy. They must not remain unintentionally isolated in the final PCB.
10. DCI 2A path requires current-rated connector, fuse, relay contacts, four-terminal shunt, copper and thermal validation. ±200V DC is low-energy laboratory use only; no mains/CAT rating is claimed.
11. The 100ppm target has not been demonstrated. INA190A1 gain error, ADR4525 initial tolerance, divider ratio, shunt TCR, relay thermal EMF, ADC error and leakage require a complete accuracy budget and calibration plan.

## 4. Validation and release sequence

1. Run `kicad-cli sch export netlist` and `kicad-cli sch export pdf` on the hierarchical root schematic.
2. Review the generated ERC report. Fix syntax, missing symbols, dangling labels, pin conflicts and all unintended no-connects.
3. Compare exported netlist against the ten pin-level connectivity specifications.
4. Replace generic symbols with exact vendor library symbols or custom symbols with accurate electrical pin types and verified footprints.
5. Freeze relay, fuse, clamp, high-voltage resistor, shunt, USB-C and TFT part numbers.
6. Re-run ERC; only then start PCB placement/routing and DRC.
7. Do not publish fabrication outputs until schematic, BOM, footprints, PCB DRC, thermal checks and safety review agree.

## 5. Validation workflow

GitHub Actions workflow: `.github/workflows/kicad-validation.yml`. It installs KiCad 9, exports the hierarchical netlist and PDF, and stores the ERC report as a workflow artifact. The first run is the required parser/export validation gate.


## Latest net reconciliation

- `+12V_AFE` is the protected +12V output name across the power and analog sheets; the former `+12V_PROT` alias has been retired.
- All ground returns are represented by one electrical net `GND`; the PCB must preserve quiet analog routing and keep relay/switching currents out of the precision input/reference region.
- U103 power-good is unused and marked NC; R121 is removed. U104 PG drives `RELAY_POWER_GOOD` via R131 and its EN is tied to `+6V4_AUX`.
- VZERO relay taps K605–K608 are connected to the four divider outputs. DCI shunt current and Kelvin contacts share one branch-high net per range; the low sense return is `DCI_LO`.


## Latest CI artifacts

The validated CI run is [GitHub Actions run 51523107838](https://github.com/yizushijie/dmm6.5/actions/runs/51523107838). It contains `Precision_DMM_6_5.pdf`, `Precision_DMM_6_5.net`, and `erc.rpt` as downloadable artifacts. The project source remains on branch `schematic-conversion` and is proposed in PR #1; it has not been merged to main.
