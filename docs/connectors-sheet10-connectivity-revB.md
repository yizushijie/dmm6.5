# CONNECTORS Sheet 10 — External Interface Connectivity Rev B

Date: 2026-12-24

## 1. Scope and release rule

This page defines external connector functions and provisional pin assignments. Connector footprints, pitch, voltage/current ratings and mechanical orientation must be selected from the actual enclosure and cable requirements before PCB release.

The instrument is designed for low-energy laboratory DC measurements only. The ±200V DC input is not a mains input and has no CAT safety rating. The DCI return is floating in the measurement topology but is not galvanically isolated from the instrument electronics.

## 2. DCV input connector J1001

Provisional 2-position, touch-safe screw terminal or shrouded connector with suitable voltage rating and spacing.

| Pin | Net | Function |
|---:|---|---|
| 1 | DCV_HI | Positive voltage input |
| 2 | DCV_LO | Voltage return |

- Label polarity clearly on silkscreen and enclosure.
- Connector and wiring insulation must be suitable for the maximum working voltage and foreseeable transient after the safety envelope is defined.
- Keep DCV_HI away from low-voltage user-accessible headers and the USB connector.
- The input protection and divider are defined in the DCV/protection sheets; connector choice alone does not establish safety.
- No connection to protective earth/chassis is assumed. Chassis bonding requires a separate system-level safety decision.

## 3. DCI input connector J1002

Provisional high-current 2-position screw terminal or shrouded connector.

| Pin | Net | Function |
|---:|---|---|
| 1 | DCI_HI | Current input |
| 2 | DCI_LO | Floating-return side of current path |

- Select a connector rated for at least the intended continuous 2A current with thermal margin, suitable wire gauge and fault-current capability.
- Use short, wide copper paths from connector to fuse/selected shunt; do not route current through signal-header contacts.
- Kelvin sense connections branch at the shunt terminals, not at the connector or high-current copper neck.
- Clearly mark current direction and maximum range.
- The DCI path is not galvanically isolated; do not imply the terminals may float at arbitrary common-mode voltage.

## 4. DC power input J1003

Provisional 2-position keyed connector, input +12V DC only.

| Pin | Net | Function |
|---:|---|---|
| 1 | +12V_IN | Positive DC supply |
| 2 | PGND | Supply return |

- Use a keyed/polarized connector and clear polarity marking.
- Input protection is F101/Q101/D101 on the POWER sheet.
- Do not feed +5V or +3.3V into this connector.
- Size connector, cable and upstream supply for the sum of analog, digital, relay and TFT backlight loads with startup margin.
- No USB VBUS-to-+12V or USB VBUS-to-instrument-rail connection is defined.

## 5. USB-C service/data connector J1004 (optional feature)

USB-C receptacle configured as a USB 2.0 device/UFP, if firmware USB functionality is enabled.

| Pin group | Net | Function |
|---|---|---|
| A4/A9/B4/B9 | USB_VBUS_SENSE | VBUS presence sensing only; not the instrument power input |
| A6/B6 | USB_DP | USB FS D+ |
| A7/B7 | USB_DM | USB FS D− |
| A5 | CC1 | 5.1kΩ Rd to DGND |
| B5 | CC2 | 5.1kΩ Rd to DGND |
| A1/A12/B1/B12 | DGND | USB ground |
| Shell | CHASSIS/SHIELD | Shield strategy TBD; do not blindly bond to AGND |

- Use a USB-C receptacle with correct USB2.0 D+/D− routing and CC1/CC2 Rd resistors (R1001/R1002=5.1kΩ, 1%).
- Add a low-capacitance USB ESD protection device close to the receptacle (U1001, exact MPN TBD).
- Route D+/D− as a matched differential pair with controlled impedance per stackup and keep stubs short.
- USB_VBUS_SENSE must be divided/limited to a safe MCU pin voltage; never connect 5V VBUS directly to a 3.3V MCU GPIO.
- For STM32G474RET6 LQFP64, USB_DM is PA11 pad45 and USB_DP is PA12 pad46. USB remains optional; verify USB device/OTG configuration and VBUS sensing requirements against the exact reference manual before layout.
- USB is data/service only in this design. It must not back-power the +12V instrument rail or analog rails.
- If USB functionality is not required, omit J1004 and associated circuitry rather than leaving a partially wired USB-C receptacle.

## 6. SWD programming/debug connector J1005

Use standard 10-pin, 1.27mm Cortex-M SWD header.

| Pin | Net | Function |
|---:|---|---|
| 1 | +3V3_D | VTref |
| 2 | SWDIO | PA13 |
| 3 | DGND | Ground |
| 4 | SWCLK | PA14 |
| 5 | DGND | Ground |
| 6 | SWO | Optional; only if PB3 is reassigned from relay shift clock |
| 7 | NC/KEY | Key position |
| 8 | NC | Reserved |
| 9 | DGND | Ground |
| 10 | NRST | MCU reset |

- Follow the standard Cortex 10-pin keyed orientation; pin 7 is the key/no-contact position.
- VTref is a sense/reference output from the target rail, not a supply input.
- Provide test pads for SWDIO, SWCLK, NRST, DGND and +3V3_D if the header is omitted.
- PB3 is currently allocated as RELAY_SHIFT_CLK; therefore SWO is not available unless the GPIO allocation is changed.

## 7. Display connector J801

See `docs/display-sheet08-connectivity-revC.md`. MCU-side mapping is PB12 pad34, PB13 pad35, PB14 pad36, PB15 pad37, PB10 pad30, PB11 pad33 and PC6 pad38. J801 remains a provisional module-specific 2×5 interface; exact module pinout and pitch are not frozen.

## 8. Optional UART/service test pads

Reserve non-populated test pads:
- TP1001=USART_TX service output (GPIO assignment TBD).
- TP1002=USART_RX service input (GPIO assignment TBD).
- TP1003=DGND.
- TP1004=+3V3_D.

Do not allocate UART pins until the complete STM32 pin/AF table is frozen. Test pads are not a user-accessible isolated interface.

## 9. Connector BOM additions

| Ref | Type | Qty | Function | Status |
|---|---|---:|---|---|
| J1001 | 2-position touch-safe terminal | 1 | DCV input | Voltage rating/pitch TBD |
| J1002 | 2-position high-current terminal | 1 | DCI input up to 2A | Current/wire rating TBD |
| J1003 | 2-position keyed connector | 1 | +12V DC input | Current/polarity key TBD |
| J1004 | USB-C USB2.0 receptacle | 1 | Optional service/data | Mechanical and USB pin mapping TBD |
| J1005 | Cortex-M 10-pin 1.27mm SWD | 1 | Programming/debug | Footprint/orientation TBD |
| U1001 | Low-capacitance USB ESD array | 1 | USB D+/D− protection | MPN TBD |
| R1001/R1002 | 5.1kΩ 1% | 2 | USB-C CC1/CC2 Rd | Populate only if USB-C device port implemented |

## 10. Release blockers

1. Freeze enclosure, connector access, pitch, cable and wire gauge.
2. Select voltage-rated DCV connector and define the actual working/transient safety envelope.
3. Select DCI connector and verify 2A continuous temperature rise and fault current.
4. Confirm +12V connector polarity/keying and supply current budget.
5. Confirm USB peripheral pins, VBUS sense topology, shield strategy and ESD device against the exact MCU/module datasheets.
6. Confirm SWD pin-1 orientation and whether SWO is required; PB3 currently conflicts with SWO.
7. Verify all connector pin numbers against symbol and footprint datasheets, add pin-1 markings and mechanical keepouts.
8. Complete KiCad symbol wiring, ERC, PCB DRC, netlist-to-layout checks and enclosure review.

This document is a connector planning specification, not a completed symbol-wired KiCad sheet, certified safety design, or released PCB.


## Rev B MCU pinout reconciliation (2026-12-24)

- J1005 SWDIO/SWCLK are PA13 pad49 / PA14 pad50 on STM32G474RET6 LQFP64.
- Optional USB2.0 data pins are PA11 pad45 (USB_DM) and PA12 pad46 (USB_DP). USB VBUS is sense-only; the divider/input protection and USB peripheral configuration remain to be finalized.
- TFT MCU-side pins and pads are recorded in `docs/display-sheet08-connectivity-revC.md`.
- EEPROM I2C uses PC8/PC9 I2C3; PB8 pad61 is PB8-BOOT0 and is not used for I2C pull-ups.


## Schematic conversion Rev A reconciliation

- J1003 return is `GND`; J1001 DCV low is also tied to `GND`; J1002 DCI low remains a separate `DCI_LO` terminal.
- J1005 Cortex SWD header is 1.27mm pitch and exists only on this connector page. J801 remains a provisional 2.54mm TFT header.
