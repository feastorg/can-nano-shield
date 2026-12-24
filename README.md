# can-nano-shield

A CAN bus shield for Nano-format boards: an MCP2515 controller on SPI, a TJA1051T/3 transceiver, a
common-mode choke, split termination and ESD protection. 50 × 18 mm, two layers. The Nano plugs
into the top.

**Board:** KiCad project in [`hardware/`](hardware/) · details in [`grain.yaml`](grain.yaml)

## Status

- Revision: r1, not yet ordered, built or tested. No figure here is a measurement.
- Known issues: [open issues](https://github.com/feastorg/can-nano-shield/issues).

> **Set JP6 before you plug in a 3.3 V Nano.** As made, the board drives SO, INT and CS at up to 5 V, which can
> damage a 3.3 V Nano. Cut JP6's 1-2 side first, then bridge 2-3. Never leave both sides closed: that shorts 5V to
> 3V3. Do not use a 5 V Nano with JP6 at 3V3: its outputs exceed the MCP2515's limit of VDD + 1.0 V.

## Pinout

CAN connector, J4 (JST S3B-XH-A-1; mates with an XHP-3 housing):

| Pin | Signal |
| --- | --- |
| 1 | CAN_H ("H" on the board) |
| 2 | GND |
| 3 | CAN_L ("L" on the board) |

Nano pins used:

| Nano pin | Signal | To free the pin |
| --- | --- | --- |
| D2 | MCP2515 INT, active low | cut JP4 |
| D3 | MCP2515 CS, 10k pull-up | cut JP3 |
| D11, D12, D13 | SPI: MOSI, MISO, SCK | shared bus |
| RST | MCP2515 RESET, active low | cut JP5, then drive J3 pin 3 or pull it up to the logic supply (10k) |

RESET has no pull-up of its own and needs 0.85 VDD to read high, so never leave it open after cutting JP5.

The board also uses the Nano's GND, 5V and 3V3 pins. The rest pass through J1 and J2 unconnected, I2C (A4, A5)
included.

Breakout, J3: 1 INT, 2 CS, 3 RST, 4 SLT. SLT is the transceiver's silent mode: R2 holds it low for
normal operation, and driving it high makes the node listen only. J3 carries no power.

## Setting the jumpers

All are solder jumpers.

- **Logic level, JP6.** As made, pads 1-2 are joined ("5V"): for a 5 V Nano, such as the Arduino Nano,
  Nano Every, [nano-4809](https://github.com/feastorg/nano-4809) or
  [nano-328p](https://github.com/feastorg/nano-328p). Power the nano-328p from VIN: on USB its 5V can sit near
  4.2 V, by its own README, and the TJA1051 needs 4.5 V. For a 3.3 V Nano, cut 1-2 first, then bridge 2-3
  ("3V3"). JP6 feeds the MCP2515, the transceiver's VIO and the CS pull-up, up to about 11 mA from the
  Nano's 3V3 pin. The transceiver's VCC stays on 5V, so a 3.3 V Nano must still supply 5 V on its 5V pin.
- **Arduino's 3.3 V Nanos give no 5 V as delivered, or only on USB:**
  - Nano 33 IoT, Nano 33 BLE and Nano RP2040 Connect: the pin is open until you bridge the VUSB solder jumper, SJ1. It
    then carries USB's 5 V, so there is none when the Nano runs from VIN.
  - Nano ESP32: the pin is VBUS, live only on USB.
  - From Arduino's data sheets ABX00027, ABX00030, ABX00053 and ABX00083, read 2026-12-23. Measure 5 V on the pin
    before you look for a fault on the bus.
- **Termination, JP7 and JP8.** As made, both are closed and the board terminates the bus: 2 × 62 Ω with
  4.7 nF to GND at the middle, the split termination of NXP's AH1014 (62 Ω on pages 74-75 and in §8.5). Keep
  them closed on the two boards at the ends of the bus, and cut both on every board between.
- **Choke bypass, JP1 and JP2.** Open. Bridge both only if T1 is not fitted.

The firmware's MCP2515 driver must be set for a 16 MHz crystal.

## Ratings

| Item | Limit | Source |
| --- | --- | --- |
| 5V pin | 4.5 to 5.5 V | TJA1051 VCC, NXP datasheet, Table 7 |
| CAN bit rate | 1 Mbit/s, CAN 2.0B | MCP2515, Microchip DS20001801K |
| SPI clock | 10 MHz | MCP2515, Microchip DS20001801K |
| CAN_H, CAN_L to GND | ±58 V at the transceiver, absolute maximum | TJA1051, NXP datasheet, limiting values |
| Bus current from 5V | 70 mA while sending, 110 mA with the bus shorted | TJA1051 ICC, NXP datasheet, Table 7 |

- **USB power can be too low.** A Nano on USB feeds its 5V pin through a diode, and the transceiver turns off
  below 3.5 to 4.5 V. Check for 4.5 V or more on the 5V pin with the bus running, or power the Nano from VIN.
- D1 (TI ESD2CAN24-Q1) works to ±24 V and breaks down from 25.5 V, so keep a fault on the bus lines within
  ±24 V. The transceiver's 58 V does not apply to the whole board.
- **The bus is not isolated.** J4 pin 2 is the Nano's ground, and with USB connected it is the laptop's too. Between
  boards on separate supplies, or with a laptop on an earthed charger, current can flow along the bus ground: run the
  laptop from its battery or use a USB isolator.
- **After a CAN line has touched a supply, check Rt1 and Rt2.** With JP7 and JP8 closed, up to 100 mA (the
  transceiver's limit, TJA1051 datasheet, Table 7) then flows through both, about 0.6 W in each. They are 0.125 W
  parts. With the power off and nothing on J4, CAN_H to CAN_L must read about 124 Ω: replace both if it does not.

## Bill of materials

The schematic is the BOM: each fitted part carries `Manufacturer`, `MPN` and `LCSC`, a JLC part number when
JLC places it or `hand` when it is soldered by hand. `just bom` writes `build/bom.csv`.

- JLC places 14 parts, all on the bottom, so the order is a one-sided assembly: C1 to C6, C8, D1, R2, Rt1,
  Rt2, U1, U2 and Y1.
- By hand on the bottom: J3.
- By hand on the top: T1, R1, C7, C9, J1, J2 and J4. Solder the small parts before J1 and J2. J1 and J2's
  sockets stand 8.51 mm tall (Samtec SSQ), above J4's 6.1 mm (JST XH), so J4 fits under the Nano's end.
- Snap the JLC panel's rails off and sand the edge before soldering the hand parts.

## Before ordering

The pre-fab checklist and how to order from JLC are in bread-infra's
[jlc-ordering.md](https://github.com/feastorg/bread-infra/blob/main/docs/jlc-ordering.md#pre-fab-checklist).

State on 2026-12-24, for the board of 5dfb0a6 (the commit after it changes only this README):

- [x] **Build and order sheet:** the Docs Pipeline on main is green for that commit, and its order sheet says "Ready
  to order".
- [ ] **BOM:** `validate_board.py --prefab` passes: 22 fitted parts, each with an MPN and a source, and a placement
  row for every part JLC places. Open: JLC's stock on the day, and that the eight parts soldered by hand can be bought.
- [x] **DRC and ERC** (KiCad 10.0.8): 0 errors, 0 unconnected, 0 parity issues; 38 DRC and 7 ERC warnings, for
  library copies and silkscreen.
- [x] **Case and outline:** no case is made for this shield, and `--format enforce` has nothing to check.
- [ ] **Footprints:** the pads of every part JLC places agree with JLC's own footprint for it. Open:
  the lands of T1, J1, J2, J3 and J4 have not been compared with their makers' drawings.
- [x] **Silkscreen:** the Nano's pin names, J3's and J4's labels and JP6's sides match the nets.
- [x] **Open issues:** none.
- [ ] **Renders:** not signed off yet.

- [ ] Pre-fab checklist passed on commit <sha>, <YYYY-MM-DD>

## Development

`just check` runs ERC and DRC (with schematic parity) on the board and fails on any error. On every pull
request the Docs Pipeline runs bread-infra's manifest and board validators, KiBot's ERC, DRC and fabrication
outputs, and the `ok` gate over them.

J1 and J2 use [KiCad-Master-Lib](https://github.com/feastorg/KiCad-Master-Lib): add its library tables, or
ERC and DRC show library warnings.

## Files of the old board

These describe the board before r1, whose crystal was on the wrong pads. Do not order from them:

- `hardware/outputs/` and `hardware/outputs.zip` (Gerbers and drill files)
- `hardware/can-nano-shield.csv` and `hardware/can-nano-shield_procurement.ods` (parts lists)
- `hardware/can-nano-shield-backups/`
- `docs/details.md`, `docs/components-list.md`, and `board*.png` and `schem.png` in `docs/assets/images/`

## References

- Datasheets: [`docs/assets/datasheets/`](docs/assets/datasheets/) (MCP2515, TJA1051, and NXP's application
  hints AH1014 for the termination, the bus capacitors and the choke)

## License

GPL-3.0, see [LICENSE](LICENSE).
