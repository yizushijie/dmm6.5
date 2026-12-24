# Pin-Level Net Assignment — Revision A

This document converts the current architecture into a reviewable pin/net schedule. It is not a substitute for the manufacturer symbol library, schematic connectivity, ERC, or PCB review. Any item marked TBD must remain unresolved rather than being guessed.

## 1. ADS1262IPWR (U301), TSSOP-28

Verified package pinout against TI ADS1262 datasheet SBAS661C, Figure 6-1 / Table 6-1.

| Pin | Signal | Net / connection | Notes |
|---:|---|---|---|
| 1 | AIN8 | REFOUT_2V5_ADC | Tie to REFOUT in Rev B to avoid a floating unused analog input; confirm REFOUT loading/noise |
| 2 | AIN9 | REFOUT_2V5_ADC | Tie to REFOUT in Rev B to avoid a floating unused analog input; confirm REFOUT loading/noise |
| 3 | AINCOM | REFOUT_2V5_ADC | Tie to REFOUT in Rev B as unused analog/common input bias; not the measurement return |
| 4 | CAPP | CAPP_CAPN | 4.7 nF C0G to pin 5 |
| 5 | CAPN | CAPP_CAPN | 4.7 nF C0G to pin 4 |
| 6 | AVDD | +5V_A | Local 100 nF + bulk bypass |
| 7 | AVSS | AGND | Analog ground |
| 8 | REFOUT | REFOUT_2V5_ADC | Enable internal reference (INTREF=1), fit 1 µF to AVSS, and use REFOUT to bias unused AIN8/AIN9/AINCOM; ADC1 conversion reference remains external AIN0/AIN1 |
| 9 | START | ADC_START | MCU PB1; define reset/default state with pull resistor |
| 10 | CS | ADC_CS_N | MCU PA4 |
| 11 | SCLK | ADC_SCLK | MCU PA5 |
| 12 | DIN | ADC_MOSI | MCU PA7 |
| 13 | DOUT/DRDY | ADC_MISO | MCU PA6 |
| 14 | DRDY | ADC_DRDY_N | MCU PB0 interrupt input |
| 15 | XTAL1/CLKIN | DGND | Only when using internal oscillator; verify clock-mode register setup |
| 16 | XTAL2 | NC | Internal oscillator mode |
| 17 | BYPASS | ADC_BYPASS | 1 µF local capacitor to DGND |
| 18 | DGND | DGND | Digital ground |
| 19 | DVDD | +3V3_D | Local 100 nF + bulk bypass |
| 20 | RESET/PWDN | ADC_RESET_N | MCU PA8; add defined reset pull state |
| 21 | AIN0 | VREF_2V5 | External ADC1 reference positive |
| 22 | AIN1 | AGND_REF | External ADC1 reference negative |
| 23 | AIN2 | NC / reserved | Keep unused; review analog input handling against datasheet |
| 24 | AIN3 | NC / reserved | Keep unused; review analog input handling against datasheet |
| 25 | AIN4 | NC / reserved | Keep unused; review analog input handling against datasheet |
| 26 | AIN5 | NC / reserved | Keep unused; review analog input handling against datasheet |
| 27 | AIN6 | ADC_IN_P | Selected measurement signal via DCV/DCI mux |
| 28 | AIN7 | ADC_IN_N | VMID_2V5 measurement return via defined input network |

### ADC external-reference configuration

- Select external reference REFP1/REFN1 on AIN0/AIN1 using the ADS1262 REFMUX register.
- Rev B enables the internal reference buffer (INTREF=1) to provide REFOUT bias for unused AIN8/AIN9/AINCOM; ADC1 conversions still select the external AIN0/AIN1 reference pair. See the Rev B correction at the end of this document.
- REFOUT (pin 8) is an output for the internal reference, not an external reference input.
- Place 100 nF directly across the selected external reference pins (AIN0/AIN1), with a short loop.
- The reference source should be buffered or otherwise meet the datasheet source-impedance and dynamic-current requirements.
- CAPP-CAPN is 4.7 nF C0G; BYPASS is 1 µF to DGND.
- In internal-oscillator mode, XTAL1/CLKIN is tied to DGND and XTAL2 is left unconnected. If a crystal/external clock is selected instead, revise both pins and firmware clock configuration together.

## 2. U401 ADA4530-1ARZ — high-impedance buffer

| Pin | Signal | Net |
|---:|---|---|
| 1 | +IN | DCV_DIV_OUT |
| 2 | GRD | GUARD |
| 3 | IC | V− or NC, per datasheet; do not leave ambiguous |
| 4 | V− | AGND |
| 5 | V+ | +12V_AFE |
| 6 | OUT | DCV_BUF |
| 7 | GRD | GUARD |
| 8 | −IN | DCV_BUF (feedback) |

Guard pins are driven guard outputs, not AGND. Guard copper surrounds the high-impedance input node and is not connected to the signal ground plane. The IC pin must be connected to V− or left unconnected per ADI datasheet. Confirm the selected supply and input common-mode range across every range.

## 3. U402 AD8628ARZ — DCV gain/offset stage

The intended four-resistor differential/level-shift topology is:

- R1: VZERO -> U402 −IN
- Rf: U402 OUT -> U402 −IN
- R3: DCV_BUF -> U402 +IN
- R4: VMID_2V5 -> U402 +IN
- Ratio condition: Rf/R1 = R4/R3 = G
- Ideal transfer: VOUT = VMID_2V5 + G × (DCV_BUF − VZERO)

This topology must be checked for loading and resistor-network source impedance. Use matched ratio networks or calibrated precision resistors; do not assume independent 0.1% resistors meet a 100 ppm ratio target.

## 4. U501 INA190A1IDDFR — DCI shunt amplifier

| Pin | Signal | Net |
|---:|---|---|
| 1 | VS | +5V_A |
| 2 | ENABLE | CURRENT_AMP_EN, with hardware default-off pull-down |
| 3 | REF | VMID_2V5 |
| 4 | GND | AGND / DCI analog return reference |
| 5 | OUT | CURRENT_AMP_OUT |
| 6 | NC | No connect |
| 7 | IN+ | SHUNT_KELVIN_HI |
| 8 | IN− | SHUNT_KELVIN_LO |

Shunt high-current terminals and Kelvin sense traces are separate. Verify input common-mode range, current direction, device gain accuracy, output swing, and DCI return isolation requirements.

### DCI page Rev B additions (2026-12-24)

- U501 INA190A1IDDFR pin 1=+5V_A, pin 2=CURRENT_AMP_EN (R501=100k pull-down), pin 3=VMID_2V5, pin 4=AGND, pin 5=CURRENT_AMP_OUT, pin 6=NC, pin 7=SHUNT_KELVIN_HI, pin 8=SHUNT_KELVIN_LO.
- C501=100nF directly across U501 VS/GND; C502=1uF local bulk; R502=100Ω series output resistor; C503=1nF C0G DNP option from CURRENT_OUT_FILT to VMID_2V5.
- K613–K617 select one shunt branch only: 400Ω, 40Ω, 4Ω, 0.4Ω and 0.04Ω respectively. Positive current is DCI_HI to DCI_LO; Kelvin sense is taken directly at the selected shunt terminals.
- DCI floating-return arrangement is not galvanically isolated. U501 input common-mode must remain −0.2V to +40V relative to AGND. See docs/dci-sheet05-connectivity-revB.md.

## 5. MCU signal assignment (STM32G474RET6, U701)

These are the current logical GPIO assignments. Confirm each physical pin and alternate-function mapping against the exact LQFP64 datasheet/package before symbol release.

| MCU pin | Function / net |
|---|---|
| PA4 | ADC_CS_N |
| PA5 | ADC_SCLK |
| PA6 | ADC_MISO |
| PA7 | ADC_MOSI |
| PB0 | ADC_DRDY_N |
| PB1 | ADC_START |
| PA8 | ADC_RESET_N |
| PC0 / PC1 / PC2 | RANGE_A0 / RANGE_A1 / RANGE_A2 |
| PC3 | RELAY_MASTER_EN |
| PC7 / PC8 | MODE_V / MODE_I |
| PC9 | CURRENT_AMP_EN |
| PB2 / PB3 | RELAY_SET_CMD / RELAY_RESET_CMD |
| PB8 / PB9 | I2C_SCL / I2C_SDA |
| PA13 / PA14 | SWDIO / SWCLK |
| PB12 | TFT_CS_N |
| PB13 / PB14 / PB15 | TFT_SCLK / TFT_MISO / TFT_MOSI |
| PB10 / PB11 | TFT_DC / TFT_RESET_N |
| PC6 | TFT_BL_EN |

Do not use PB3 for an unrelated function if SWO debug output is required. Ensure relay outputs are hardware pulled to their inactive state during reset and boot.

## 6. DCV / DCI shared ADC path

- DCV_OUT -> K_ADC_V -> ADC_IN_P.
- CURRENT_AMP_OUT -> K_ADC_I -> ADC_IN_P.
- K_ADC_V and K_ADC_I are a single mutually-exclusive, break-before-make function.
- ADC_IN_N is referenced to VMID_2V5 through the intended input network.
- Firmware mode bits are not the sole interlock. Hardware must prevent both paths from closing simultaneously.

## 7. Open items before freezing this pin schedule

1. Verify all U301 unused analog input treatment and exact selected input mux register settings against the complete datasheet and noise/EMI requirements.
2. Verify all U301 power, ground, bypass and reference decoupling placements.
3. Verify U401 +12V_AFE regulator/protection and absolute maximum input/output limits under faults.
4. Recalculate DCV input impedance including every parallel path, protection leakage and relay off-state leakage.
5. Complete all DCV divider, VZERO and gain relay pole-by-pole truth tables.
6. Verify the exact INA190 package suffix/pin-1 orientation and shunt common-mode.
7. Verify STM32G474RET6 LQFP64 pin map and boot/debug interactions.
8. Create KiCad symbol instances and wires from this approved net schedule, then run ERC and inspect the exported netlist.


## ADS1262 Rev B correction (2026-12-23)

The unused-input handling was revised after checking TI SBAS661C §12 layout example: unused analog inputs are tied to REFOUT for lowest leakage current. Rev B therefore enables the internal reference buffer (INTREF=1), places 1µF from REFOUT to AVSS, and biases AIN8/AIN9/AINCOM from REFOUT while ADC1 conversions continue to select external REFP1/REFN1 at AIN0/AIN1. This must be validated for REFOUT loading/noise on the assembled board. See `docs/adc-sheet03-connectivity-revB.md`.


## DCV page Rev B pin corrections (2026-12-23)

### U401 ADA4530-1ARZ
| Pin | Signal | Net |
|---:|---|---|
| 1 | +IN | DCV_DIV_OUT |
| 2 | GRD | GUARD |
| 3 | IC | AGND (tied to pin 4 / V−) |
| 4 | V− | AGND |
| 5 | V+ | +12V_AFE |
| 6 | OUT | DCV_BUF |
| 7 | GRD | GUARD |
| 8 | −IN | DCV_BUF (feedback) |

ADI ADA4530-1 Rev D specifies pin 3 IC must be tied to V− or left unconnected. Its input common-mode range is V− to V+−1.5V; at +12V_AFE the specified range is approximately 0–10.5V, covering the intended 0.70–4.08V tap nodes. Pins 2/7 are driven guard outputs, not ground.

### U402/U403 AD8628ARZ SOIC-8
| Pin | Signal | Net |
|---:|---|---|
| 1 | NC | NC |
| 2 | −IN | U402 SUM_N / U403 VZERO_BUF feedback |
| 3 | +IN | U402 SUM_P / U403 VZERO_SEL |
| 4 | V− | AGND |
| 5 | NC | NC |
| 6 | OUT | U402 DCV_OUT / U403 VZERO_BUF |
| 7 | V+ | +5V_A |
| 8 | NC | NC |

See docs/dcv-sheet04-connectivity-revB.md for complete passive and relay wiring.


## RANGE_SWITCH Rev C additions (2026-12-24)

Direct range GPIO and latching SET/RESET assumptions are superseded. PB2=RELAY_DATA, PB3=RELAY_SHIFT_CLK, PB4=RELAY_LATCH_CLK, PC3=RELAY_MASTER_EN. U601-U603 are cascaded 74HC595D; U604-U606 are preliminary ULN2803A sink drivers. Coil supply is +5V_RELAY, return PGND_RELAY, COM clamp pins +5V_RELAY. /OE is pulled high by 10k and must be hardware-gated by power-good and invalid/multi-hot detection. Rev C baseline uses normally-open, single-coil, non-latching relays. See docs/range-switch-sheet06-connectivity-revC.md. PB3 conflicts with SWO; move it if SWO is required.


## MCU sheet Rev B additions (2026-12-24)

See docs/mcu-sheet07-connectivity-revB.md for U701/U702 pin-level connectivity. The previous RANGE_A0/A1/A2 and RELAY_SET_CMD/RELAY_RESET_CMD allocation is superseded by PB2=RELAY_DATA, PB3=RELAY_SHIFT_CLK, PB4=RELAY_LATCH_CLK, PC3=RELAY_MASTER_EN. PB8/PB9 connect the 24LC256-I/SN EEPROM I2C bus. Earlier physical pad-number claims are not released; verify the STM32G474RET6 LQFP64 package and AF matrix before wiring.


## DISPLAY sheet Rev B additions (2026-12-24)

See `docs/display-sheet08-connectivity-revB.md` for the provisional U801/J801 display interface, backlight switch conditions, decoupling, SPI damping options and firmware scheduling. Logical MCU nets remain PB12=TFT_CS_N, PB13=TFT_SCLK, PB14=TFT_MISO (optional), PB15=TFT_MOSI, PB10=TFT_DC, PB11=TFT_RESET_N and PC6=TFT_BL_EN. Exact TFT module pinout, supply voltage, backlight topology/current, connector pitch and STM32 physical pad/AF mapping are not frozen. Do not connect a bare LED string directly to a GPIO; Q801 low-side switching is conditional on the selected module's documented backlight circuit.


## PROTECTION sheet Rev A additions (2026-12-24)

See `docs/protection-sheet09-connectivity-revA.md` for the provisional DCV/DCI protection zones and release blockers. DCV series resistance, clamp leakage, ADC injection current and DCI fuse burden must be included in the complete error and input-impedance budgets. Fuses and clamp parts are not selected; no safety category or mains capability is claimed.


## CONNECTORS sheet Rev A additions (2026-12-24)

See docs/connectors-sheet10-connectivity-revA.md for proposed DCV/DCI/+12V, optional USB-C service and SWD connector assignments. Connector footprints and ratings remain provisional. USB VBUS is sense-only and must not back-power instrument rails; SWD pin 6 SWO conflicts with current PB3 relay clock assignment.
